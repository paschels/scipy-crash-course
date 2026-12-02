# Performance in Python: a thousand springs, fast
**Pascal Helson** - [pascal.helson@u-bordeaux.fr](mailto:pascal.helson@u-bordeaux.fr)  
Lecture notes from the scientific Python crash course, advanced part, based on
[From Python to Numpy](https://www.labri.fr/perso/nrougier/from-python-to-numpy)
by Nicolas P. Rougier and on the
[Scientific Python Lectures](https://lectures.scientific-python.org/advanced/interfacing_with_c/interfacing_with_c.html).  
This work is licensed under [Creative Commons Attribution 4.0 International
License](http://creativecommons.org/licenses/by/4.0/).


Objectives
-------------------------------------------------------------------------------

Python is easy to write, but its loops are slow. This lesson shows how to make
numerical code **much** faster, and how to choose the right tool:

* **measure** before optimizing, and check that the fast code is still right;
* **vectorize** with numpy: replace loops by operations on whole arrays;
* **compile** loops that can't be vectorized, with [Numba] and [Cython];
* **compare** the approaches, and choose according to your needs.

**The story continues.** In the previous lesson, we measured one spring of
*the spring lab*. The lab now designs a production of springs, whose
stiffness varies from 10 to 30 N/m, and wants to simulate **a thousand of
them**: where is each mass after 2 seconds? How long does each one take to
come to rest? Our first, straightforward code takes about a second. We'll
make it 50 times faster.

**Contents** (3.5 hours, including a break)

* [Before you start](#before-you-start) (10 min)
* [1. Measure first](#1-measure-first) (25 min)
* [2. Vectorization with numpy](#2-vectorization-with-numpy) (60 min)
* [3. When vectorization is not enough: Numba](#3-when-vectorization-is-not-enough-numba) (40 min)
* [4. Cython](#4-cython) (30 min)
* [5. Which tool when?](#5-which-tool-when) (25 min)

The timings given in this lesson were measured on one laptop: yours will be
different, but the ratios between methods should be similar.

> **Copying the examples**: the code blocks can be pasted in IPython, Spyder
> or a notebook (recommended: `%timeit` only works there). Results are shown
> as comments.



Before you start
-------------------------------------------------------------------------------

Install Numba and Cython in the course environment, and create a folder for
the lesson:

``` bash
(base) $ conda activate sci
(sci) $ conda install numba cython
(sci) $ cd Documents/python-course
(sci) $ mkdir performance
(sci) $ cd performance
(sci) $ jupyter lab
```

In this lesson, we write functions in `.py` files and modify them while
testing them in the notebook. By default, Python imports a module only once:
changes to the file would be ignored until the kernel is restarted. Run this
in the **first cell** of your notebook, so that modules are reloaded
automatically when their file changes:

``` python
%load_ext autoreload
%autoreload 2
```

> **Cython needs a C compiler.** On Linux, it is usually already there
> (`gcc`). On macOS, install the command line tools with
> `xcode-select --install`. On Windows, it requires the *Microsoft C++ Build
> Tools*, whose installation usually needs administrator rights: on a
> managed PC, ask your IT department, or follow part 4 as a demonstration.
> Numba needs no compiler: it works everywhere.



1. Measure first
-------------------------------------------------------------------------------

Here is the straightforward simulation: for each spring, a loop over time
steps (the same equation as in the previous lesson, solved with a simple
step-by-step method). Save it in a file `springs.py`:

``` python
"""Simulate many damped springs: several implementations."""

import numpy as np


def simulate_python(k, m=0.2, c=0.1, x0=0.05, dt=1e-3, n_steps=2000):
    """Final position of each spring (pure Python, two nested loops)."""
    final = []
    for stiffness in k:
        x, v = x0, 0.0
        for _ in range(n_steps):
            a = -(c * v + stiffness * x) / m
            v = v + a * dt
            x = x + v * dt
        final.append(x)
    return final
```

How long does it take? The simplest tool is a stopwatch, `time.perf_counter`:

``` python
import time

import numpy as np

from springs import simulate_python

k = np.linspace(10, 30, 1000)              # 1000 springs
start = time.perf_counter()
final = simulate_python(k)
print(time.perf_counter() - start, "s")
# 0.64 s   (approximately)
```

In IPython or a notebook, `%timeit` runs the code several times and gives a
more reliable measure:

``` python
%timeit simulate_python(k)
# 640 ms ± 10 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

Before optimizing, two rules:

1. **Find where the time goes.** In a real program, the slow part is rarely
   where you think. `%prun my_function()` (the *profiler*) lists the time
   spent in each function. Optimize only what matters.
2. **Keep the slow version.** It is your reference: every faster version must
   give the same results. We'll check it with `np.allclose`, which compares
   arrays of floats with a tolerance.

### Exercises

**1.1** With `%timeit`, measure `sum(range(1_000_000))` and
`np.arange(1_000_000).sum()`. Which one is faster, and by how much?

<details><summary>Answer</summary>

``` python
%timeit sum(range(1_000_000))
%timeit np.arange(1_000_000).sum()
```

The numpy version is typically 10 to 30 times faster: the sum is computed by
compiled code, without a Python loop. This is the whole idea of the next part.
</details>



2. Vectorization with numpy
-------------------------------------------------------------------------------

### The idea, on a random walk

Let's start with the first example of *From Python to Numpy*: a random walk,
where at each step we go up or down by 1, randomly.

``` python
import random


def random_walk(n):
    position = 0
    walk = [position]
    for i in range(n):
        step = 1 if random.random() > 0.5 else -1
        position += step
        walk.append(position)
    return walk
```

The loop does two things: draw the steps, then add them up. numpy can do both
on whole arrays: draw all the steps at once, and compute all the partial sums
with `np.cumsum` (*cumulative sum*):

``` python
def random_walk_numpy(n, rng):
    steps = rng.choice([-1, 1], size=n)
    return np.concatenate([[0], np.cumsum(steps)])

rng = np.random.default_rng(0)
%timeit random_walk(10_000)
# 620 µs   (approximately)
%timeit random_walk_numpy(10_000, rng)
# 66 µs    (approximately)
```

About 10 times faster, and shorter. This is **vectorization**: thinking in
terms of operations on whole arrays rather than on elements. It often means
rethinking the problem: here, "a walk is the cumulative sum of its steps".

### Vectorizing the springs

In our simulation, the time loop can't be removed: each step needs the
previous one. But the springs are **independent**: at each time step, we can
update all of them at once. The loop over springs disappears; `x`, `v` and
`k` become arrays. Add to `springs.py`:

``` python
def simulate_numpy(k, m=0.2, c=0.1, x0=0.05, dt=1e-3, n_steps=2000):
    """Final position of each spring (numpy: all the springs at once)."""
    x = np.full(len(k), x0)
    v = np.zeros(len(k))
    for _ in range(n_steps):
        a = -(c * v + k * x) / m
        v = v + a * dt
        x = x + v * dt
    return x
```

The body of the loop is **exactly the same formula**: it now applies to
arrays. Check, then measure:

``` python
from springs import simulate_python, simulate_numpy

np.allclose(simulate_python(k), simulate_numpy(k))
# True
%timeit simulate_numpy(k)
# 13 ms   (approximately)
```

From 640 ms to 13 ms: **50 times faster**, with the same results. We still
have a Python loop (2000 steps), but each step now processes 1000 springs in
compiled code.

### Memory: views, copies and temporary arrays

Vectorization has a cost: memory. Two things to know.

**Slices are views.** A slice does not copy the data: modifying it modifies
the original array. *Fancy indexing* (with a list of indices or a mask), on
the contrary, makes a copy:

``` python
a = np.arange(10)
view = a[2:5]
view[0] = 100
a
# array([  0,   1, 100,   3,   4,   5,   6,   7,   8,   9])

copy = a[[2, 3, 4]]
np.shares_memory(a, view), np.shares_memory(a, copy)
# (True, False)
```

Views are fast (nothing is copied) but can surprise you; use `.copy()` when
you need independent data.

**Temporary arrays.** `-(c * v + k * x) / m` creates 4 intermediate arrays of
1000 elements. It is negligible here, but with huge arrays, the memory used by
temporaries can become the limit. Broadcasting can also create huge arrays
without warning, as in the next exercise.

### Exercises

**2.1** The **moving average** of a signal (mean over a sliding window of `w`
points) can be written with a loop. Write a vectorized version using
`np.cumsum`: the sum of `x[i:i+w]` is `cs[i+w] - cs[i]`, where `cs` is the
cumulative sum of `x` with a 0 inserted at the beginning. Check it against
`np.convolve(x, np.ones(w) / w, mode="valid")`.

<details><summary>Answer</summary>

``` python
def moving_average(x, w):
    cs = np.cumsum(np.insert(x, 0, 0))
    return (cs[w:] - cs[:-w]) / w

x = rng.normal(size=10)
np.allclose(moving_average(x, 3), np.convolve(x, np.ones(3) / 3, mode="valid"))
# True
```

The same trick as the random walk: a cumulative sum replaces a loop of sums.
</details>

**2.2** Compute the matrix of the distances between all pairs of 1000 random
points in 2D, **without loop**, with broadcasting. How much memory does the
result take? Compare with `scipy.spatial.distance.cdist`.

<details><summary>Answer</summary>

``` python
P = rng.random((1000, 2))
diff = P[:, np.newaxis, :] - P[np.newaxis, :, :]     # shape (1000, 1000, 2)
D = np.sqrt((diff ** 2).sum(axis=2))                 # shape (1000, 1000)
D.nbytes / 1e6, "MB"
# (8.0, 'MB')

from scipy.spatial.distance import cdist
np.allclose(D, cdist(P, P))
# True
```

`np.newaxis` adds a dimension of size 1, and broadcasting does the rest. The
intermediate array `diff` takes 16 MB: with 100 000 points, the result alone
would need 80 GB! Vectorization trades memory for speed. And before writing
your own, check if SciPy already has it (`cdist`), it's usually faster.
</details>

**2.3** *(From Python to Numpy.)* The **Mandelbrot set**: for each point
`c` of the complex plane, iterate `z = z² + c` from `z = 0`, and count the
iterations before `|z| > 2` (at most `maxiter`). Here is the pure Python
version. Write a vectorized version, where all the points are iterated at
once, and compare the speeds.

``` python
def mandelbrot_python(xmin, xmax, ymin, ymax, xn, yn, maxiter):
    counts = []
    for j in range(yn):
        row = []
        for i in range(xn):
            c = complex(xmin + (xmax - xmin) * i / xn,
                        ymin + (ymax - ymin) * j / yn)
            z = 0
            n = 0
            while abs(z) <= 2 and n < maxiter:
                z = z * z + c
                n += 1
            row.append(n)
        counts.append(row)
    return counts

args = (-2.25, 0.75, -1.25, 1.25, 300, 250, 100)
```

<details><summary>Answer</summary>

``` python
def mandelbrot_numpy(xmin, xmax, ymin, ymax, xn, yn, maxiter):
    x = np.linspace(xmin, xmax, xn, endpoint=False)
    y = np.linspace(ymin, ymax, yn, endpoint=False)
    C = x[np.newaxis, :] + 1j * y[:, np.newaxis]      # all the points
    Z = np.zeros_like(C)
    N = np.zeros(C.shape, dtype=int)
    for n in range(maxiter):
        inside = np.abs(Z) <= 2                       # points still iterating
        Z[inside] = Z[inside] ** 2 + C[inside]
        N[inside] += 1
    return N

import matplotlib.pyplot as plt

(np.array(mandelbrot_python(*args)) == mandelbrot_numpy(*args)).all()
# True
%timeit mandelbrot_python(*args)
# 150 ms   (approximately)
%timeit mandelbrot_numpy(*args)
# 48 ms    (approximately)
plt.imshow(mandelbrot_numpy(*args))
```

Only 3 times faster: the masks `inside` force numpy to scan all the points at
each iteration, even those that left long ago, and to copy them (fancy
indexing). The loop over iterations can't be vectorized: each point needs a
different number of iterations. *From Python to Numpy* calls this *temporal
vectorization*, and shows smarter (and more complex) versions. Keep this
example in mind for the next part.
</details>



3. When vectorization is not enough: Numba
-------------------------------------------------------------------------------

The lab now asks: **how long does each spring take to come to rest**, i.e.
until its energy falls below 0.01 % of its initial energy (amplitude below
1 %)? Each spring needs a **different** number of steps: we loop until it
stops. In pure Python, it's natural. Save in `settle.py`:

``` python
"""Time for each spring to come to rest: Python and numpy versions."""

import numpy as np


def settle_python(k, m=0.2, c=0.1, x0=0.05, dt=1e-3, threshold=0.01,
                  max_steps=100_000):
    """Time (s) for each spring to come to rest (pure Python)."""
    times = []
    for stiffness in k:
        x, v, step = x0, 0.0, 0
        energy0 = 0.5 * stiffness * x0**2
        while (0.5 * stiffness * x**2 + 0.5 * m * v**2 > threshold**2 * energy0
               and step < max_steps):
            a = -(c * v + stiffness * x) / m
            v = v + a * dt
            x = x + v * dt
            step += 1
        times.append(step * dt)
    return times


def settle_numpy(k, m=0.2, c=0.1, x0=0.05, dt=1e-3, threshold=0.01,
                 max_steps=100_000):
    """Time (s) for each spring to come to rest (numpy, with masks)."""
    x = np.full(len(k), x0)
    v = np.zeros(len(k))
    energy0 = 0.5 * k * x0**2
    times = np.full(len(k), np.nan)            # NaN: not at rest yet
    step = 0
    while np.isnan(times).any() and step < max_steps:
        a = -(c * v + k * x) / m
        v = v + a * dt
        x = x + v * dt
        step += 1
        at_rest = np.isnan(times) & (0.5 * k * x**2 + 0.5 * m * v**2
                                     <= threshold**2 * energy0)
        times[at_rest] = step * dt
    return times
```

The numpy version is less natural: all the springs keep being computed until
the **last** one stops, and a mask records when each one stopped. Compare, on
100 springs:

``` python
from settle import settle_python, settle_numpy

k100 = np.linspace(10, 30, 100)
np.allclose(settle_python(k100), settle_numpy(k100))
# True
settle_numpy(k100)[:3]
# array([18.434, 18.358, 18.465])
%timeit settle_python(k100)
# 960 ms   (approximately)
%timeit settle_numpy(k100)
# 140 ms   (approximately)
```

(The springs come to rest after about 18.4 s: the theory gives
`ln(100) / γ`, with `γ = c / 2m` = 0.25 s⁻¹. Always check with an exact
result when you have one!)

Only 7 times faster, with code that is harder to read. This is where
**compiling** the Python loops pays off.

### Numba: compile a function with one line

[Numba] compiles a Python function into machine code the first time it is
called (*just-in-time* compilation). You keep writing plain loops, and add the
decorator `@njit`. Save in `settle_numba.py`:

``` python
"""Numba version of the settling time."""

import numpy as np
from numba import njit


@njit
def settle_numba(k, m=0.2, c=0.1, x0=0.05, dt=1e-3, threshold=0.01,
                 max_steps=100_000):
    """Time (s) for each spring to come to rest (compiled with Numba)."""
    times = np.empty(len(k))
    for i in range(len(k)):
        x, v, step = x0, 0.0, 0
        energy0 = 0.5 * k[i] * x0**2
        while (0.5 * k[i] * x**2 + 0.5 * m * v**2 > threshold**2 * energy0
               and step < max_steps):
            a = -(c * v + k[i] * x) / m
            v = v + a * dt
            x = x + v * dt
            step += 1
        times[i] = step * dt
    return times
```

The body is the pure Python version, with one change: the result is stored in
a numpy array rather than a list.

``` python
from settle_numba import settle_numba

start = time.perf_counter()
settle_numba(k100)                         # first call: compilation
print(time.perf_counter() - start, "s")
# 0.5 s   (approximately)

np.allclose(settle_python(k100), settle_numba(k100))
# True
%timeit settle_numba(k100)
# 17 ms   (approximately)
```

**55 times faster** than Python, 8 times faster than numpy, and the code is
the simplest of the three. The first call is slow (compilation); the next
ones are fast.

### What Numba likes, and what it doesn't

Numba understands **numbers, numpy arrays, loops and most numpy functions**.
It does not understand pandas, most other libraries, or arbitrary Python
objects. Give it something it doesn't know, and you get a long error. As
always, look for the useful line:

``` python
import pandas as pd
from numba import njit

@njit
def total(values):
    s = 0.0
    for value in values:
        s += value
    return s

total(np.arange(5.0))
# 10.0
total(pd.DataFrame({"a": [1.0, 2.0]}))
# TypingError: Failed in nopython mode pipeline (step: nopython frontend)
# non-precise type pyobject
# ...
# - argument 0: Cannot determine Numba type of <class 'pandas.DataFrame'>
```

`Cannot determine Numba type`: Numba doesn't know DataFrames. Pass
`df["a"].to_numpy()` instead. Typical use: keep pandas, files and plots in
normal Python, and put the heavy numerical loop in a small `@njit` function.

> **Several cores.** `@njit(parallel=True)` and `numba.prange` instead of
> `range` spread independent iterations (here, the springs) over the cores of
> your processor. Try it on your laptop!

### Exercises

**3.1** Our first simulation (`simulate_python`, final positions after
2000 steps) can also be compiled. Write `simulate_numba` and compare it with
`simulate_numpy`. Surprised?

<details><summary>Answer</summary>

``` python
@njit
def simulate_numba(k, m=0.2, c=0.1, x0=0.05, dt=1e-3, n_steps=2000):
    final = np.empty(len(k))
    for i in range(len(k)):
        x, v = x0, 0.0
        for _ in range(n_steps):
            a = -(c * v + k[i] * x) / m
            v = v + a * dt
            x = x + v * dt
        final[i] = x
    return final

simulate_numba(k)                          # compile
%timeit simulate_numba(k)
# 20 ms   (approximately; simulate_numpy: 13 ms)
```

Here Numba is **not** faster than numpy! When numpy can do the work with a few
large array operations, it is already running compiled, optimized code. Numba
shines when the work does not fit in array operations: early stops (part 3),
different numbers of iterations, complex conditions. Measure, don't guess.
</details>

**3.2** Compile the pure Python version of the Mandelbrot set (exercise 2.3)
with Numba. What do you need to change? Compare the speed with the numpy
version.

<details><summary>Answer</summary>

Store the result in an array instead of nested lists, and start from the
complex number `0j` (Numba needs `z` to keep the same type):

``` python
@njit
def mandelbrot_numba(xmin, xmax, ymin, ymax, xn, yn, maxiter):
    counts = np.zeros((yn, xn), dtype=np.int64)
    for j in range(yn):
        for i in range(xn):
            c = complex(xmin + (xmax - xmin) * i / xn,
                        ymin + (ymax - ymin) * j / yn)
            z = 0j
            n = 0
            while abs(z) <= 2 and n < maxiter:
                z = z * z + c
                n += 1
            counts[j, i] = n
    return counts

%timeit mandelbrot_numba(*args)
# 14 ms   (approximately; numpy: 48 ms, Python: 150 ms)
```

Each point stops as soon as it escapes: no wasted work, unlike the masks of
the numpy version.
</details>



4. Cython
-------------------------------------------------------------------------------

[Cython] takes another road: it translates Python code, enriched with **type
declarations**, into C, which is then compiled. It is older than Numba, used
inside numpy, SciPy, pandas or scikit-learn, and can also call existing C
libraries.

In a notebook, load the extension once, then compile a cell with `%%cython`:

``` python
%load_ext Cython
```

``` python
%%cython
import numpy as np


def settle_cython(double[:] k, double m=0.2, double c=0.1, double x0=0.05,
                  double dt=1e-3, double threshold=0.01, long max_steps=100_000):
    """Time for each spring to come to rest (compiled with Cython)."""
    cdef Py_ssize_t i
    cdef long step
    cdef double x, v, a, energy0
    times = np.empty(k.shape[0])
    cdef double[:] t = times
    for i in range(k.shape[0]):
        x = x0
        v = 0.0
        step = 0
        energy0 = 0.5 * k[i] * x0 * x0
        while (0.5 * k[i] * x * x + 0.5 * m * v * v > threshold * threshold * energy0
               and step < max_steps):
            a = -(c * v + k[i] * x) / m
            v = v + a * dt
            x = x + v * dt
            step += 1
        t[i] = step * dt
    return times
```

The differences with Python are the **types**:

* `double[:] k` declares that `k` is a one-dimensional array of floats (a
  *memoryview*), which C code can read directly;
* `cdef double x, v, a` declares C variables: no Python objects, no
  overhead;
* `Py_ssize_t` and `long` are integer types for indices and counters.

``` python
np.allclose(settle_python(k100), settle_cython(k100))
# True
%timeit settle_cython(k100)
# 20 ms   (approximately)
```

As fast as Numba. Two things to know:

* **Types are strict**: `settle_cython(np.array([10, 20]))` fails with
  `ValueError: Buffer dtype mismatch, expected 'double' but got 'long'`: the
  array contains integers. Convert with `.astype(float)`.
* **`%%cython -a`** shows the code coloured in yellow where Python objects are
  still used: the more yellow, the slower. Try it!

**Outside notebooks**, Cython code lives in a `.pyx` file, compiled once into
a module. Save the code above (without `%%cython`) as `settle_cython.pyx`,
then:

``` bash
(sci) $ cythonize -i settle_cython.pyx
```

This creates a compiled file (`.so` on Linux and macOS, `.pyd` on Windows),
which can be imported like any module: `from settle_cython import
settle_cython`. It must be compiled again on each type of computer.

### Exercise

**4.1** Remove all the type declarations (the `cdef` lines, and the types of
the arguments: `def settle_cython(k, m=0.2, ...)`), compile and time again.
(Since `t` no longer exists, write `times[i] = step * dt` in the loop.) What
do you conclude?

<details><summary>Answer</summary>

``` python
%timeit settle_cython(k100)
# 1.2 s   (approximately: even slower than pure Python!)
```

Without types, Cython compiles the code, but every variable remains a Python
object, and each `k[i]` creates a numpy number: the code is as slow as pure
Python, or even slower. **The speed of Cython comes from the types**, not from
compilation itself. This is the main difference with Numba, which infers the
types automatically when the function is first called.
</details>



5. Which tool when?
-------------------------------------------------------------------------------

Our results, on the same laptop:

Task | Pure Python | numpy | Numba | Cython
-----|-------------|-------|-------|-------
Final positions, 1000 springs | 640 ms | **13 ms** | 20 ms | —
Settling time, 100 springs | 960 ms | 140 ms | **17 ms** | 20 ms
Mandelbrot set | 150 ms | 48 ms | **14 ms** | —

A decision guide, from the simplest to the most demanding:

1. **Is it really slow?** If the program runs in a few seconds, once, don't
   optimize: your time is worth more than the computer's. Measure first.
2. **Does a library already do it?** SciPy, numpy, pandas or a specialized
   package (`cdist`, `np.convolve`, `solve_ivp`...) are written in compiled
   code and tested by thousands of users.
3. **Can it be vectorized?** If the computation is a few operations on whole
   arrays, numpy is fast, simple and needs nothing else.
4. **Loops that can't be vectorized** (iterations depending on the previous
   one, early stops, complex conditions)? **Numba**: one decorator, plain
   Python inside, no compiler needed.
5. **Cython** when you need to distribute compiled code in a package, call
   existing C or C++ libraries, or control everything precisely. More work,
   and a compiler.

And beyond: several cores (`numba.prange`, `multiprocessing`,
`concurrent.futures`), or graphics cards (CuPy, JAX, PyTorch) for very
large array computations.

### Exercise

**5.1** For each situation, which approach would you try first?

1. A script reading 200 CSV files and computing their means takes 3 seconds.
2. A simulation of 10⁶ particles, where each step updates all the positions
   with the same formula.
3. An agent-based model where each agent follows rules with many `if`, and
   agents stop at different times.
4. Computing the pairwise distances of 10⁵ points.
5. A colleague's C library for reading your instrument's binary files.

<details><summary>Answer</summary>

1. **Nothing**: 3 seconds is fine. (If it ever matters, measure: reading the
   files probably dominates, not the computation.)
2. **numpy**: the same formula for all particles at each step is the ideal
   case for vectorization.
3. **Numba**: loops with conditions and early stops, hard to vectorize.
4. **A library**: `scipy.spatial` (`cKDTree` if you only need close
   neighbours). With 10⁵ points, the full matrix would take 80 GB.
5. **Cython** (or `ctypes`), made to call existing C code.
</details>

**Next lessons**: the spring lab's code is growing. Before analysing a whole
production, let's organise it, keep track of its versions and share it with
**Git**.



Resources
-------------------------------------------------------------------------------

* [**From Python to Numpy**](https://www.labri.fr/perso/nrougier/from-python-to-numpy)
  by Nicolas P. Rougier: vectorization explained in depth (uniform, temporal
  and spatial vectorization, problem vectorization), with many examples.
* [**100 numpy exercises**](https://github.com/rougier/numpy-100), to
  practice vectorized thinking.
* [**Numba: a 5 minute guide**](https://numba.readthedocs.io/en/stable/user/5minguide.html),
  the official introduction.
* [**Cython tutorial**](https://cython.readthedocs.io/en/latest/src/tutorial/cython_tutorial.html)
  and [**Interfacing with C**](https://lectures.scientific-python.org/advanced/interfacing_with_c/interfacing_with_c.html)
  in the Scientific Python Lectures (Cython, ctypes...).
* [**Optimizing code**](https://lectures.scientific-python.org/advanced/optimizing/index.html)
  in the Scientific Python Lectures: profiling and good practices.


<!----------------------------- External links ------------------------------->
[Numba]:  https://numba.pydata.org
[Cython]: https://cython.org
<!---------------------------------------------------------------------------->

<br/><br/>
---

Copyright © 2026 [Pascal Helson](https://sites.google.com/view/page-pers-phelson) •
Released under a [CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.

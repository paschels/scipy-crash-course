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
* [1. Measure first](#1-measure-first) (30 min)
* [2. Vectorization with numpy](#2-vectorization-with-numpy) (55 min)
* [3. When vectorization is not enough: Numba](#3-when-vectorization-is-not-enough-numba) (40 min)
* [4. Cython](#4-cython) (20 min)
* [5. Many independent tasks: several processes](#5-many-independent-tasks-several-processes) (15 min)
* [6. Which tool when?](#6-which-tool-when) (20 min)

Exercises marked ⋆ are for the fastest, or for later.

The timings given in this lesson were measured on one laptop: yours will be
different, but the ratios between methods should be similar.

> **Copying the examples**: the code blocks can be pasted in IPython, Spyder
> or a notebook (recommended: `%timeit` only works there). Results are shown
> as comments; values are displayed with `print(...)` and figures with
> `plt.show()`, so every cell shows all its results in Jupyter.



Before you start
-------------------------------------------------------------------------------

Numba and Cython were installed at the beginning of the previous lesson
(*Update your environment*); if not, install them now, from a terminal. Then
create a folder for the lesson:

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

### The problem

The lab designs springs with a stiffness k between 10 and 30 N/m. For each
design, it wants to know where a 0.2 kg mass, released from 5 cm, is after
2 seconds, and later how long it takes to come to rest. In the previous
lesson, `solve_ivp` solved the equation of **one** spring. Here, we write the
simulation ourselves, with the simplest method, to see how the way we write
it changes its speed.

**The method.** Time is cut into small steps `dt` (1 ms). At each step:

1. compute the acceleration from the forces: `a = −(c v + k x) / m`
   (Newton's law, previous lesson);
2. update the velocity: `v ← v + a dt` (the acceleration is the rate of
   change of the velocity);
3. update the position: `x ← x + v dt` (the velocity is the rate of change of
   the position).

Repeated 2000 times, this gives the position after 2 s. (This is the
*semi-implicit Euler* method: simple, and stable for oscillators if `dt` is
small compared with the period.)

Here is the straightforward version: for each spring, a loop over time steps.
Save it in a file `springs.py`:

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

### Where does the time go? The profiler

In a real program, the slow part is rarely where you think. The **profiler**
measures the time spent in each function. Let's write a small "report" that
simulates the springs, then computes statistics:

``` python
def statistics(final):
    return np.mean(final), np.std(final)

def design_report(k):
    final = simulate_python(k)
    return statistics(final)

%prun -s cumulative design_report(np.linspace(10, 30, 300))
#    ncalls  tottime  percall  cumtime  percall filename:lineno(function)
#         1    0.000    0.000    0.225    0.225 <string>:1(<module>)
#         1    0.000    0.000    0.224    0.224 ...:5(design_report)
#         1    0.224    0.224    0.224    0.224 springs.py:6(simulate_python)
#         1    0.000    0.000    0.000    0.000 ...:3(statistics)
```

`cumtime` is the total time spent in a function, including the functions it
calls; `tottime`, the time in its own code only. Here, everything is in
`simulate_python`: optimizing `statistics` would be useless. (Outside
IPython: `python -m cProfile -s cumtime script.py`.)

### Memory

Speed is not the only resource: memory can be the limit too. Each array knows
its size in bytes:

``` python
a = np.zeros(1_000_000)
print(a.nbytes, a.dtype)
# 8000000 float64
print(a.astype(np.float32).nbytes)
# 4000000
```

A float64 takes 8 bytes: a million of them, 8 MB. When memory is tight (large
images, long recordings), `float32` halves it, at the cost of precision (7
significant digits instead of 16): fine for measurements, risky for long
computations accumulating errors.

### Two rules

1. **Measure before optimizing**, and optimize only what matters.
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

**1.2** A colleague's script takes 2 minutes. The profiler shows: 110 s in
`read_csv`, 8 s in `fit_curve`, 2 s in `plot`. Where would you start? What
is the best speed-up you can get by optimizing `fit_curve`?

<details><summary>Answer</summary>

Reading the files: 110 s of 120. Even an infinitely fast `fit_curve` would
save 8 s only (7 %). For reading, faster formats (binary `.npy`, Parquet with
pandas...) or reading only the needed columns usually help much more than
optimizing the computation. This limit, *the speed-up is bounded by the part
you don't optimize*, is known as Amdahl's law.
</details>



2. Vectorization with numpy
-------------------------------------------------------------------------------

### Why is numpy fast?

A Python list of numbers is a list of **pointers** to Python objects
scattered in memory; for each `+`, Python checks the types of the two objects,
looks for the right addition, and creates a new object for the result. A
numpy array is a **single block of memory** containing raw numbers of the same
type: one operation on the whole array is a loop in compiled C code, without
any check, which the processor can even run on several numbers at once.
Hence the rule: **let numpy do the loops**.

> **Coming from MATLAB?** MATLAB users already know vectorization: the same
> habits apply. One difference: MATLAB compiles loops on the fly, so a loop
> is not so slow there; in Python, an explicit loop over elements is 10 to
> 100 times slower than a numpy operation.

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

print(np.allclose(simulate_python(k), simulate_numpy(k)))
# True
%timeit simulate_numpy(k)
# 13 ms   (approximately)
```

From 640 ms to 13 ms: **50 times faster**, with the same results. We still
have a Python loop (2000 steps), but each step now processes 1000 springs in
compiled code.

### Broadcasting: arrays of different shapes

numpy can combine arrays of different shapes, following simple rules: shapes
are compared from the **last** dimension; two dimensions are compatible if
they are equal or if one of them is 1, which is then repeated. For instance,
to simulate 1000 springs **and** 5 masses at once, a column of masses (shape
`(5, 1)`) and a row of stiffnesses (shape `(1000,)`) give a table `(5, 1000)`
of frequencies, without any loop:

``` python
masses = np.array([0.1, 0.2, 0.3, 0.4, 0.5])[:, np.newaxis]   # shape (5, 1)
frequencies = np.sqrt(k / masses) / (2 * np.pi)              # shape (5, 1000)
print(frequencies.shape)
# (5, 1000)
print(frequencies[1, 0])             # mass 0.2 kg, k = 10 N/m
# 1.125...
```

`np.newaxis` adds a dimension of size 1. When shapes are not compatible, numpy
raises `ValueError: operands could not be broadcast together with shapes...`:
print the shapes!

### Memory: views, copies and temporary arrays

Vectorization has a cost: memory. Two things to know.

**Slices are views.** A slice does not copy the data: modifying it modifies
the original array. *Fancy indexing* (with a list of indices or a mask), on
the contrary, makes a copy:

``` python
a = np.arange(10)
view = a[2:5]
view[0] = 100
print(a)
# [  0   1 100   3   4   5   6   7   8   9]

copy = a[[2, 3, 4]]
print(np.shares_memory(a, view), np.shares_memory(a, copy))
# True False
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
print(np.allclose(moving_average(x, 3), np.convolve(x, np.ones(3) / 3, mode="valid")))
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
print(D.nbytes / 1e6, "MB")
# 8.0 MB

from scipy.spatial.distance import cdist
print(np.allclose(D, cdist(P, P)))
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

print((np.array(mandelbrot_python(*args)) == mandelbrot_numpy(*args)).all())
# True
%timeit mandelbrot_python(*args)
# 150 ms   (approximately)
%timeit mandelbrot_numpy(*args)
# 48 ms    (approximately)
plt.imshow(mandelbrot_numpy(*args))
plt.show()
```

Only 3 times faster: the masks `inside` force numpy to scan all the points at
each iteration, even those that left long ago, and to copy them (fancy
indexing). The loop over iterations can't be vectorized: each point needs a
different number of iterations. *From Python to Numpy* calls this *temporal
vectorization*, and shows smarter (and more complex) versions. Keep this
example in mind for the next part.
</details>



**2.4** ⋆ *Radioactive decay, by Monte Carlo.* A sample of 100 000 nuclei of
fluorine-18 (half-life 109.8 min) is followed minute by minute for 300
minutes: at each step, each remaining nucleus decays with the probability
`p = 1 − exp(−ln 2 × dt / T½)`. Write a vectorized simulation, where an
array of booleans says which nuclei are still alive, and compare the final
number with the exact value `N0 × 0.5^(300/109.8)`. Then think again: do you
need to simulate each nucleus?

<details><summary>Answer</summary>

``` python
def decay_numpy(n0, half_life, dt, n_steps, rng):
    p = 1 - np.exp(-np.log(2) * dt / half_life)
    remaining = np.empty(n_steps + 1, dtype=np.int64)
    remaining[0] = n0
    alive = np.ones(n0, dtype=bool)
    for i in range(n_steps):
        alive[alive] = rng.random(alive.sum()) >= p     # survivors of this step
        remaining[i + 1] = alive.sum()
    return remaining

rng = np.random.default_rng(0)
print(decay_numpy(100_000, 109.8, 1.0, 300, rng)[-1], 100_000 * 0.5 ** (300 / 109.8))
# 14988 15049.2...
%timeit decay_numpy(100_000, 109.8, 1.0, 300, rng)
# 225 ms   (approximately)
```

But the nuclei are identical and independent: the number of decays in a step
follows a **binomial** law, that numpy draws directly:

``` python
def decay_binomial(n0, half_life, dt, n_steps, rng):
    p = 1 - np.exp(-np.log(2) * dt / half_life)
    remaining = np.empty(n_steps + 1, dtype=np.int64)
    remaining[0] = n0
    for i in range(n_steps):
        remaining[i + 1] = remaining[i] - rng.binomial(remaining[i], p)
    return remaining

%timeit decay_binomial(100_000, 109.8, 1.0, 300, rng)
# 0.3 ms   (approximately)
```

**700 times faster**, with exactly the same statistics. *From Python to Numpy*
calls this *problem vectorization*: the biggest speed-ups come from
rethinking the problem, not from optimizing the code.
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
print(np.allclose(settle_python(k100), settle_numpy(k100)))
# True
print(settle_numpy(k100)[:3])
# [18.434 18.358 18.465]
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

**How does it work?** At the first call, Numba looks at the **types** of the
arguments (here, an array of floats), deduces the type of every variable, and
translates the function into machine code, as a C compiler would. The next
calls with the same types reuse this code. This is why Numba only accepts
code whose types it can deduce: numbers, numpy arrays, and a subset of Python
and numpy.

``` python
from settle_numba import settle_numba

start = time.perf_counter()
settle_numba(k100)                         # first call: compilation
print(time.perf_counter() - start, "s")
# 0.5 s   (approximately)

print(np.allclose(settle_python(k100), settle_numba(k100)))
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

print(total(np.arange(5.0)))
# 10.0
print(total(pd.DataFrame({"a": [1.0, 2.0]})))
# TypingError: Failed in nopython mode pipeline (step: nopython frontend)
# non-precise type pyobject
# ...
# - argument 0: Cannot determine Numba type of <class 'pandas.DataFrame'>
```

`Cannot determine Numba type`: Numba doesn't know DataFrames. Pass
`df["a"].to_numpy()` instead. Typical use: keep pandas, files and plots in
normal Python, and put the heavy numerical loop in a small `@njit` function.

### Two useful options

**`cache=True`** saves the compiled code on disk, next to your module: the
next time you start Python, the compilation is skipped. (It only works for
functions defined in a `.py` file, not in a notebook cell.)

**`parallel=True`** with `prange` instead of `range` spreads the iterations of
a loop over the **cores** of your processor. The springs are independent: each
core can handle a share of them.

``` python
from numba import njit, prange


@njit(parallel=True, cache=True)
def settle_parallel(k, m=0.2, c=0.1, x0=0.05, dt=1e-3, threshold=0.01,
                    max_steps=100_000):
    times = np.empty(len(k))
    for i in prange(len(k)):               # iterations shared between cores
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

print(np.allclose(settle_parallel(k100), settle_numba(k100)))
# True
```

With 4 cores, it can be up to 4 times faster. Only parallelize iterations
that are **independent**: if two iterations write to the same variable, the
result becomes unpredictable (a *race condition*). Each iteration here writes
only its own `times[i]`.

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
print(np.allclose(settle_python(k100), settle_cython(k100)))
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



5. Many independent tasks: several processes
-------------------------------------------------------------------------------

Often, the slow part is not one loop, but many **independent tasks**: analyse
200 files, run a simulation for 50 parameter sets... Each task can run on its
own core, in a separate Python **process**, with the standard module
`concurrent.futures`. Save this script as `parallel_settle.py` (with the
`settle.py` module of part 3 in the same folder) and run it from a terminal:

``` python
"""Compute the settling times of many springs on several processes."""

import time
from concurrent.futures import ProcessPoolExecutor

import numpy as np

from settle import settle_python


def main():
    k = np.linspace(10, 30, 40)
    chunks = np.array_split(k, 4)                  # 4 independent tasks

    start = time.perf_counter()
    serial = [settle_python(chunk) for chunk in chunks]
    print(f"serial:   {time.perf_counter() - start:.2f} s")

    start = time.perf_counter()
    with ProcessPoolExecutor() as executor:        # one process per core
        parallel = list(executor.map(settle_python, chunks))
    print(f"parallel: {time.perf_counter() - start:.2f} s")

    print("same results:", np.allclose(np.concatenate(serial), np.concatenate(parallel)))


if __name__ == "__main__":
    main()
```

``` bash
(sci) $ python parallel_settle.py
serial:   0.57 s
parallel: 0.61 s
same results: True
```

These timings come from a machine with a **single** core: no gain, and even a
small loss (starting the processes). With 4 cores, the parallel version would
take about a quarter of the serial time: try it on your laptop.
`executor.map(function, tasks)` calls the function on each task, in parallel,
and returns the results in the same order. Two rules:

* the line `if __name__ == "__main__":` is **mandatory** (on Windows and
  macOS, each process re-imports the script, which would otherwise start new
  processes endlessly);
* the function must be defined in a module (here `settle.py`), not in a
  notebook cell: run such scripts from the terminal.

Starting processes takes time: it is worth it for tasks of at least a fraction
of a second each.

### Exercise

**5.1** The case study of the last lesson will analyse one recording per
spring. Sketch how you would analyse 1000 recording files in parallel with
`ProcessPoolExecutor`.

<details><summary>Answer</summary>

``` python
from concurrent.futures import ProcessPoolExecutor
from pathlib import Path

from springlab import analyse_one_file      # a function: file name -> results


def main():
    files = sorted(Path("recordings").glob("*.csv"))
    with ProcessPoolExecutor() as executor:
        results = list(executor.map(analyse_one_file, files))


if __name__ == "__main__":
    main()
```

One task per file, in a module, called from a script with the `__main__`
guard. Measure first, though: if each file takes 1 ms, the cost of the
processes is larger than the gain.
</details>



6. Which tool when?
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
6. **Many independent tasks** (files, parameter sets)? Several **processes**
   with `concurrent.futures`, whatever the method used inside each task.

And beyond: several cores (`numba.prange`, `multiprocessing`,
`concurrent.futures`), or graphics cards (CuPy, JAX, PyTorch) for very
large array computations.

### Exercise

**6.1** For each situation, which approach would you try first?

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

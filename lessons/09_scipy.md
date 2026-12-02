# Scientific computing with SciPy: the story of a spring
**Pascal Helson** - [pascal.helson@u-bordeaux.fr](mailto:pascal.helson@u-bordeaux.fr)  
Lecture notes from the scientific Python crash course, advanced part.  
This work is licensed under [Creative Commons Attribution 4.0 International
License](http://creativecommons.org/licenses/by/4.0/).


Objectives
-------------------------------------------------------------------------------

[SciPy] is a collection of tools that every scientist needs sooner or later:
linear algebra, image and signal processing, Fourier transforms,
interpolation, optimization, integration, differential equations... Instead
of visiting them one by one, we'll follow **one experiment** from the raw data
to a physical model, and use each module when we need it.

**The story.** You join *the spring lab*. A small mass hangs on a spring; it is
pulled down, released, and filmed by a camera while it oscillates. Your job:
find the **stiffness** k and the **damping** c of the spring, and build a model
that reproduces the measurements. The same story continues in the next
lessons: simulating thousands of springs quickly (performance), sharing the
code (Git), and checking a whole production (case study).

**Contents** (3.5 hours, including a break)

* [Before you start](#before-you-start) (10 min)
* [Act 1. Calibration: linear algebra](#act-1-calibration-linear-algebra) (25 min)
* [Act 2. Where is the mass? Image processing](#act-2-where-is-the-mass-image-processing) (25 min)
* [Act 3. Irregular times: interpolation](#act-3-irregular-times-interpolation) (20 min)
* [Act 4. How fast does it oscillate? FFT and signal processing](#act-4-how-fast-does-it-oscillate-fft-and-signal-processing) (35 min)
* [Act 5. Measuring the damping: optimization](#act-5-measuring-the-damping-optimization) (35 min)
* [Act 6. A model: differential equations and integration](#act-6-a-model-differential-equations-and-integration) (35 min)
* [Epilogue](#epilogue)

Each act ends with exercises; their answers are hidden in *Answer* blocks.

> **Copying the examples**: the code blocks can be pasted directly in
> IPython, Spyder or a notebook (recommended for this lesson). The results
> are shown as comments (lines starting with `#`). A notebook cell only
> displays the value of its last line: use `print(...)` to see the others.



Before you start
-------------------------------------------------------------------------------

SciPy is installed in the `sci` environment. Create a folder for the lesson
and start JupyterLab (or Spyder) from it:

``` bash
(base) $ conda activate sci
(sci) $ cd Documents/python-course
(sci) $ mkdir spring-lab
(sci) $ cd spring-lab
(sci) $ jupyter lab
```

Save this script as `generate_lab.py` and run it (`%run generate_lab.py` in a
notebook). It creates the data of the experiment. The true values of the
spring are hidden inside: try not to look at them before the end!

``` python
"""Generate the fake data of the spring experiment."""

import numpy as np

rng = np.random.default_rng(seed=2026)
g, k, m, c = 9.81, 20.0, 0.2, 0.1          # true values, unknown to the students

# 1. Calibration: masses (kg) hung on the spring, measured extensions (m)
masses = np.array([0.05, 0.10, 0.15, 0.20, 0.25, 0.30])
extensions = masses * g / k + 0.002 + rng.normal(0, 0.001, masses.size)
np.savetxt("calibration.csv", np.column_stack([masses, extensions]),
           delimiter=",", header="mass_kg,extension_m", comments="", fmt="%.4f")

# 2. One camera frame: a bright spot (the mass) on a noisy background
y, x = np.mgrid[0:120, 0:160]
frame = 200 * np.exp(-((x - 97.3)**2 + (y - 41.8)**2) / (2 * 3**2))
frame = frame + rng.normal(20, 15, frame.shape)
np.save("frame.npy", frame)

# 3. The oscillation, tracked by the camera at irregular times
t = np.concatenate([[0], np.cumsum(rng.uniform(0.02, 0.05, 700))])
gamma = c / (2 * m)
wd = np.sqrt(k / m - gamma**2)
position = 5.0 * np.exp(-gamma * t) * np.cos(wd * t)          # cm
position = position + rng.normal(0, 0.3, t.size)
np.savetxt("oscillation.csv", np.column_stack([t, position]),
           delimiter=",", header="time_s,position_cm", comments="", fmt="%.4f")
print("Written calibration.csv, frame.npy and oscillation.csv")
```

SciPy is organised in **sub-modules**, imported separately. We'll use:

``` python
import matplotlib.pyplot as plt
import numpy as np
from scipy import fft, integrate, linalg, ndimage, optimize, signal
from scipy.interpolate import CubicSpline
```



Act 1. Calibration: linear algebra
-------------------------------------------------------------------------------

Before the experiment, the spring was **calibrated**: known masses were hung
on it and its extension measured. Hooke's law says that the extension is
proportional to the weight, `extension = (g / k) × mass`, plus an offset
(the zero of the ruler is never perfect):

> extension = a × mass + b,  with  a = g / k

Six measurements, two unknowns (`a` and `b`): the system has more equations
than unknowns, and no exact solution because of the measurement errors. We
look for the **least squares** solution, the one minimizing the errors. In
matrix form, `A @ [a, b] ≈ extensions`, where each row of `A` is
`[mass, 1]`:

``` python
masses, extensions = np.loadtxt("calibration.csv", delimiter=",",
                                skiprows=1, unpack=True)
A = np.column_stack([masses, np.ones_like(masses)])
A
# array([[0.05, 1.  ],
#        [0.1 , 1.  ],
#        [0.15, 1.  ],
#        [0.2 , 1.  ],
#        [0.25, 1.  ],
#        [0.3 , 1.  ]])

coefficients, residues, rank, singular_values = linalg.lstsq(A, extensions)
slope, offset = coefficients
k = 9.81 / slope
print(f"k = {k:.2f} N/m, offset = {offset * 1000:.1f} mm")
# k = 19.83 N/m, offset = 1.2 mm
```

`scipy.linalg` contains all the classic linear algebra: solving systems
(`solve`), least squares (`lstsq`), determinants (`det`), inverses (`inv`),
eigenvalues (`eig`, `eigh`), decompositions (`lu`, `qr`, `svd`...). The `@`
operator is the matrix product: `A @ coefficients` gives the fitted
extensions.

Always look at the data and the fit together:

``` python
fig, ax = plt.subplots()
ax.plot(masses, 100 * extensions, "o", label="measurements")
ax.plot(masses, 100 * (A @ coefficients), label="least squares fit")
ax.set_xlabel("Mass (kg)")
ax.set_ylabel("Extension (cm)")
ax.legend()
```

### Exercises

**1.1** `np.polyfit(masses, extensions, 1)` fits a straight line. Check that
it gives the same result as `linalg.lstsq`.

<details><summary>Answer</summary>

``` python
np.polyfit(masses, extensions, 1)
# array([0.49474286, 0.00115333])
```

Same slope and offset: `polyfit` builds the same matrix `A` and solves the same
least squares problem. `lstsq` is more general: the columns of `A` can be any
functions of the data, not only powers.
</details>

**1.2** With only two measurements, the system has exactly one solution. A
colleague measured the extension twice with the **same** mass (0.1 kg) by
mistake. What happens with `linalg.solve`? Why?

<details><summary>Answer</summary>

``` python
A2 = np.array([[0.1, 1.0],
               [0.1, 1.0]])
linalg.solve(A2, [0.050, 0.051])
# LinAlgError: A singular matrix detected: ...
```

The two equations have the same left-hand side: the matrix is **singular**
(its determinant `linalg.det(A2)` is 0), and the two unknowns cannot be
separated. The same mass twice gives no information about the slope. (The
exact wording of the message depends on the version of SciPy.)
</details>



Act 2. Where is the mass? Image processing
-------------------------------------------------------------------------------

The positions of the mass come from a camera. Let's see how one position is
extracted from one frame: a bright spot on a noisy background.

``` python
frame = np.load("frame.npy")
frame.shape
# (120, 160)
plt.imshow(frame, cmap="gray")
plt.colorbar()
```

The brightest pixel is a first guess, but noise can fool it. Smoothing the
image first with a Gaussian filter (`scipy.ndimage`) makes the spot stand out:

``` python
row, col = np.unravel_index(frame.argmax(), frame.shape)
row, col
# (41, 98)

smooth = ndimage.gaussian_filter(frame, sigma=3)
mask = smooth > smooth.max() / 2                 # the pixels of the spot
ndimage.center_of_mass(smooth * mask)
# (41.909..., 97.322...)
```

`np.unravel_index` converts the position of the maximum in the flattened
array into (row, column). The **center of mass** of the spot, weighted by the
intensity, is more precise than any single pixel: it gives a **sub-pixel**
position (the true position used to generate the frame is (41.8, 97.3)).

`scipy.ndimage` works on images (and arrays of any dimension): filters
(`gaussian_filter`, `median_filter`, `sobel`...), morphology (`binary_opening`,
`binary_fill_holes`...), labelling and measurements (`label`,
`center_of_mass`, `sum`...), geometric transformations (`rotate`, `zoom`,
`shift`...).

### Exercises

**2.1** Compare the frame and the smoothed frame side by side, with
`plt.subplots(1, 2)`. What does `sigma` control? Try `sigma=1` and
`sigma=10`.

<details><summary>Answer</summary>

``` python
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
axes[0].imshow(frame, cmap="gray")
axes[0].set_title("raw")
axes[1].imshow(ndimage.gaussian_filter(frame, sigma=3), cmap="gray")
axes[1].set_title("sigma = 3")
```

`sigma` is the width (in pixels) of the blur. Too small, the noise remains;
too large, the spot is spread out and its position becomes less precise. A
good rule: close to the size of the objects you are looking for.
</details>

**2.2** A reflection creates a second, fainter spot. Add it to the frame, then
use `ndimage.label` to find both spots and their centers.

<details><summary>Answer</summary>

``` python
y, x = np.mgrid[0:120, 0:160]
frame2 = frame + 120 * np.exp(-((x - 30)**2 + (y - 80)**2) / (2 * 3**2))
smooth = ndimage.gaussian_filter(frame2, 3)
labels, n = ndimage.label(smooth > 60)
n
# 2
ndimage.center_of_mass(smooth, labels, range(1, n + 1))
# [(41.87..., 97.35...), (79.98..., 30.01...)]
```

`label` numbers each group of connected pixels; `center_of_mass` with the
labels and their numbers computes one center per object. To track the mass,
we would then keep the brightest one.
</details>



Act 3. Irregular times: interpolation
-------------------------------------------------------------------------------

Applying the method of Act 2 to every frame gave the file `oscillation.csv`.
But the camera is cheap: frames are not regularly spaced in time.

``` python
t, x = np.loadtxt("oscillation.csv", delimiter=",", skiprows=1, unpack=True)
len(t), t[-1]
# (701, 24.28...)
np.diff(t).min(), np.diff(t).max()
# (0.02, 0.05)
```

Many tools (the Fourier transform, filters) need **regularly spaced**
samples. **Interpolation** estimates the values between the measurements. We
resample the signal at 50 Hz with a cubic spline, a smooth curve passing
through all the points:

``` python
fs = 50                                    # sampling frequency (Hz)
t_reg = np.arange(t[0], t[-1], 1 / fs)
x_reg = CubicSpline(t, x)(t_reg)

fig, ax = plt.subplots(figsize=(10, 4))
ax.plot(t, x, ".", label="measurements")
ax.plot(t_reg, x_reg, label="cubic spline, 50 Hz")
ax.set_xlim(0, 3)
ax.set_xlabel("Time (s)")
ax.set_ylabel("Position (cm)")
ax.legend()
```

`CubicSpline(t, x)` returns a **function**, which can be evaluated at any
time between `t[0]` and `t[-1]`. `scipy.interpolate` also offers linear,
nearest-neighbour or smoothing splines, and interpolation in 2D or more.

### Exercises

**3.1** `np.interp(t_reg, t, x)` does a linear interpolation. Compare it to
the cubic spline on the first second. Which one would you choose?

<details><summary>Answer</summary>

``` python
x_lin = np.interp(t_reg, t, x)
plt.plot(t_reg[:50], x_reg[:50], label="cubic")
plt.plot(t_reg[:50], x_lin[:50], label="linear")
plt.plot(t[t < 1], x[t < 1], "k.")
plt.legend()
```

With such dense data, both are close. Linear interpolation is robust and never
overshoots; the cubic spline is smooth, which is nicer for a smooth physical
signal, but it can oscillate between noisy points.
</details>

**3.2** What does the spline give **after** the last measurement, e.g. at
`t[-1] + 1` and `t[-1] + 5`?

<details><summary>Answer</summary>

``` python
spline = CubicSpline(t, x)
spline([t[-1] + 1, t[-1] + 5])
# array([  1086.9, 122442.7])   (approximately)
```

Absurd values: outside the measured range, the spline **extrapolates** its
last cubic polynomial, which explodes. Never use an interpolation outside the
range of the data.
</details>



Act 4. How fast does it oscillate? FFT and signal processing
-------------------------------------------------------------------------------

The **Fourier transform** decomposes a signal into a sum of sinusoids: the
spectrum shows how much of each frequency the signal contains. For a real
signal, `fft.rfft` computes it, and `fft.rfftfreq` gives the corresponding
frequencies:

``` python
spectrum = fft.rfft(x_reg)
freqs = fft.rfftfreq(x_reg.size, d=1 / fs)
power = np.abs(spectrum)
freqs[power.argmax()]
# 1.606...

plt.plot(freqs, power)
plt.xlim(0, 10)
plt.xlabel("Frequency (Hz)")
```

The spring oscillates at about **1.6 Hz**. The spectrum also shows the noise:
a floor spread over all frequencies. Since the signal is below 2 Hz, we can
remove the high frequencies with a **low-pass filter**. `scipy.signal`
designs it (here a Butterworth filter of order 4, cut at 5 Hz), and
`filtfilt` applies it forwards and backwards, which avoids any time shift:

``` python
b, a = signal.butter(4, 5, fs=fs)
x_filt = signal.filtfilt(b, a, x_reg)

plt.plot(t_reg, x_reg, label="interpolated")
plt.plot(t_reg, x_filt, label="filtered")
plt.xlim(0, 5)
plt.legend()
```

Now the maxima of the oscillation can be found reliably with `find_peaks`;
`distance` imposes at least half a second between two peaks:

``` python
peaks, _ = signal.find_peaks(x_filt, distance=fs // 2)
t_peaks, x_peaks = t_reg[peaks], x_filt[peaks]
t_peaks[:4], x_peaks[:4]
# (array([0.62, 1.26, 1.88, 2.52]), array([4.11, 3.55, 3.02, 2.71]))   (rounded)
```

The peaks decrease: the oscillation is **damped**. Next act: how fast?

### Exercises

**4.1** The frequency resolution of the FFT is `1 / duration`. What is it
here? A trick to refine the position of the peak is *zero padding*: compute
the FFT on 8 times more points (`fft.rfft(x_reg, n)` adds zeros). What
frequency do you get?

<details><summary>Answer</summary>

``` python
1 / (t_reg[-1] - t_reg[0])
# 0.0412...                           # Hz: the peak is known within ~0.04 Hz

n = 8 * x_reg.size
freqs8 = fft.rfftfreq(n, d=1 / fs)
power8 = np.abs(fft.rfft(x_reg, n))
freqs8[power8.argmax()]
# 1.591...
```

Zero padding interpolates the spectrum and locates the peak more precisely.
The fit of Act 5 will confirm 1.591 Hz. (Zero padding does not add
information: two close frequencies still cannot be separated.)
</details>

**4.2** Run `find_peaks` on the **unfiltered** signal `x_reg`, with the same
`distance`. How many peaks do you get, compared with the filtered signal?
Plot both.

<details><summary>Answer</summary>

``` python
peaks_raw, _ = signal.find_peaks(x_reg, distance=fs // 2)
len(peaks_raw), len(peaks)
plt.plot(t_reg, x_reg)
plt.plot(t_reg[peaks_raw], x_reg[peaks_raw], "x")
```

On the noisy signal, the noise creates spurious maxima, especially at the end,
when the oscillation becomes smaller than the noise. Filtering first makes the
detection much more reliable, but no filter can recover a signal buried in
the noise: only trust the peaks clearly above it.
</details>



Act 5. Measuring the damping: optimization
-------------------------------------------------------------------------------

For a damped spring, the amplitude decreases exponentially:
`A(t) = A0 × exp(-γ t)`, where the damping rate `γ = c / (2m)`. Let's
**fit** this model to the peaks, i.e. find the `A0` and `γ` that make the
model closest to the data. `optimize.curve_fit` does it (by least squares,
like Act 1, but for any function):

``` python
def envelope(t, A0, gamma):
    return A0 * np.exp(-gamma * t)

keep = x_peaks > 0.5                       # peaks clearly above the noise
params, covariance = optimize.curve_fit(envelope, t_peaks[keep], x_peaks[keep],
                                        p0=[5, 0.1])
A0, gamma = params
errors = np.sqrt(np.diag(covariance))      # standard uncertainties
params, errors
# (array([4.63, 0.222]), array([0.14, 0.009]))   (rounded)
```

`p0` is the starting point of the search. The **covariance** matrix gives the
uncertainties of the parameters: γ = 0.222 ± 0.009 s⁻¹.

When will the oscillation be below 1 % of its initial amplitude? This is a
**root-finding** problem: find `t` such that `envelope(t) - 0.01 A0 = 0`.
`optimize.brentq` finds the root in an interval where the function changes
sign:

``` python
optimize.brentq(lambda s: envelope(s, A0, gamma) - 0.01 * A0, 0, 100)
# 20.769...
np.log(100) / gamma                         # the exact answer, for checking
# 20.769...
```

(`lambda s: ...` defines a small anonymous function of `s`.)

We used only the peaks. Why not fit the **whole** signal, with all its 700
points? The model is now a damped cosine, with 4 parameters; the starting
values come from what we've already measured:

``` python
def damped(t, A, gamma, f, phi):
    return A * np.exp(-gamma * t) * np.cos(2 * np.pi * f * t + phi)

p, covariance = optimize.curve_fit(damped, t, x, p0=[5, gamma, 1.6, 0])
p, np.sqrt(np.diag(covariance))
# amplitude 4.97 ± 0.07 cm, gamma 0.247 ± 0.005 1/s,
# frequency 1.5910 ± 0.0008 Hz, phase ≈ 0
```

Using all the data gives a damping rate 2 times more precise, and a much more
precise frequency than the FFT. From the frequency and the damping, physics
gives the stiffness and the damping coefficient (m = 0.2 kg):
`k = m (ω_d² + γ²)` with `ω_d = 2π f`, and `c = 2 m γ`.

``` python
m = 0.2
gamma_fit, f_fit = p[1], p[2]
k_dynamic = m * ((2 * np.pi * f_fit)**2 + gamma_fit**2)
c = 2 * m * gamma_fit
k_dynamic, c
# (19.998..., 0.0989...)
```

The stiffness measured from the oscillation (20.0 N/m) agrees with the
calibration of Act 1 (19.8 N/m) within 1 %: two independent methods, one
consistent result.

### Exercises

**5.1** Fit the whole signal again, with a starting frequency of 10 Hz
instead of 1.6 Hz. What happens? What does it teach you about `p0`?

<details><summary>Answer</summary>

``` python
optimize.curve_fit(damped, t, x, p0=[5, 0.2, 10, 0])[0]
# array([-0.054,  0.032,  9.918, -0.989])   (rounded)
```

The fit "converges", without any error, to a meaningless result: a tiny
oscillation at 9.9 Hz. The optimizer found a **local** minimum near its
starting point. Fits of non-linear models need good starting values: here the
FFT gives the frequency, and the first peaks the amplitude and damping. Always
plot the fitted model over the data.
</details>

**5.2** `optimize.minimize_scalar` finds the minimum of a function of one
variable. Use it to find the time of the first minimum of the fitted model
`damped(t, *p)`, between 0 and 0.6 s.

<details><summary>Answer</summary>

``` python
result = optimize.minimize_scalar(lambda s: damped(s, *p), bounds=(0, 0.6),
                                  method="bounded")
result.x, result.fun
```

The first minimum is close to half a period, `1 / (2 f) ≈ 0.31 s`.
`optimize.minimize` does the same for functions of several variables.
</details>



Act 6. A model: differential equations and integration
-------------------------------------------------------------------------------

We now have k and c. Does Newton's law, with these values, reproduce the
experiment? For the mass, `m x'' = -k x - c x'`. A second order equation is
solved as a system of two first order equations, for the position `x` and the
velocity `v`:

> x' = v,  v' = -(k x + c v) / m

`integrate.solve_ivp` (*initial value problem*) solves it from the initial
state: x = 5 cm = 0.05 m, at rest.

``` python
def spring(t, state):
    x, v = state
    return [v, -(k * x + c * v) / m]

solution = integrate.solve_ivp(spring, (0, t_reg[-1]), [0.05, 0.0],
                               t_eval=t_reg, rtol=1e-8, atol=1e-10,
                               dense_output=True)
solution.message
# 'The solver successfully reached the end of the integration interval.'

x_model = 100 * solution.y[0]              # in cm
plt.plot(t_reg, x_filt, label="experiment")
plt.plot(t_reg, x_model, "--", label="model")
plt.xlabel("Time (s)")
plt.legend()
```

`solution.y` contains the position and the velocity at each time of `t_eval`.
The model (with k from the calibration) follows the experiment closely.

**Where did the energy go?** At the start, the spring stores the energy
`E = ½ k x²`. The damping dissipates the power `c v²`: the energy lost is
its **integral** over time. `integrate.quad` computes integrals of a
function; `dense_output=True` made `solution.sol(t)` a function giving the
state at any time:

``` python
x_sim, v_sim = solution.y
energy = 0.5 * k * x_sim**2 + 0.5 * m * v_sim**2
lost = energy[0] - energy[-1]
dissipated, error = integrate.quad(lambda s: c * solution.sol(s)[1]**2,
                                   0, t_reg[-1], limit=500)
lost, dissipated
# (0.024785..., 0.024785...)
```

The energy lost by the spring is exactly the energy dissipated by friction:
the model respects energy conservation. For sampled data (no function),
`integrate.trapezoid(c * v_sim**2, t_reg)` gives the same result.

### Exercises

**6.1** Remove the damping (c = 0): the energy should then be exactly
conserved. Solve the equation with the default tolerances of `solve_ivp`, then
with `rtol=1e-8, atol=1e-10`, and compute the relative variation of the energy
`(E.max() - E.min()) / E[0]` in both cases.

<details><summary>Answer</summary>

``` python
def frictionless(t, state):
    x, v = state
    return [v, -k * x / m]

for options in [{}, {"rtol": 1e-8, "atol": 1e-10}]:
    sol = integrate.solve_ivp(frictionless, (0, 24), [0.05, 0], **options)
    E = 0.5 * k * sol.y[0]**2 + 0.5 * m * sol.y[1]**2
    print(options, (E.max() - E.min()) / E[0])
# {} 0.0045...
# {'rtol': 1e-08, 'atol': 1e-10} 7.4e-07
```

With the default tolerances, the energy drifts by 0.5 % in 24 s: the solution
is only approximate. Checking a conserved quantity is a great test of a
numerical solution. (`**options` passes the dictionary as named arguments.)
</details>

**6.2** *Final challenge.* Instead of computing c from the fit of Act 5, find
the value of c for which the **model** best matches the filtered experiment:
write a function `error(c)` returning the mean squared difference between the
simulation and `x_filt`, and minimize it with `optimize.minimize_scalar`
between 0.01 and 0.5.

<details><summary>Answer</summary>

``` python
def simulate(c):
    def spring(t, state):
        x, v = state
        return [v, -(k * x + c * v) / m]
    sol = integrate.solve_ivp(spring, (0, t_reg[-1]), [0.05, 0],
                              t_eval=t_reg, rtol=1e-8)
    return 100 * sol.y[0]

def error(c):
    return np.mean((simulate(c) - x_filt) ** 2)

result = optimize.minimize_scalar(error, bounds=(0.01, 0.5), method="bounded")
result.x
# 0.1013...
```

c ≈ 0.10 kg/s, consistent with Act 5. This approach, fitting the parameters of
a **simulation** to data, works for any model, even without an analytical
solution. Each evaluation of `error` runs a full simulation: when such loops
become slow, it's time for the next lesson.
</details>



Epilogue
-------------------------------------------------------------------------------

The secret values of the spring were k = 20 N/m and c = 0.1 kg/s. Along the
way, we used most of SciPy:

Module | What for | In this story
-------|----------|--------------
`scipy.linalg` | linear algebra | least squares calibration
`scipy.ndimage` | images | locating the mass in a frame
`scipy.interpolate` | interpolation | resampling irregular times
`scipy.fft` | Fourier transforms | frequency of the oscillation
`scipy.signal` | signal processing | filtering, finding peaks
`scipy.optimize` | fits, roots, minima | damping, frequency, best model
`scipy.integrate` | integrals, ODEs | model of the spring, energy

Other modules worth knowing: `scipy.stats` (distributions and statistical
tests), `scipy.spatial` (distances, nearest neighbours, Voronoi...),
`scipy.sparse` (huge matrices with mostly zeros), `scipy.special` (special
functions).

**Next lesson**: the lab now wants to design a whole production of springs,
and to simulate thousands of them. Our loops will need to become much faster.



Resources
-------------------------------------------------------------------------------

* [**SciPy User Guide**](https://docs.scipy.org/doc/scipy/tutorial/index.html):
  one tutorial per sub-module.
* [**Scientific Python Lectures: SciPy**](https://lectures.scientific-python.org/intro/scipy/index.html),
  a tour of the main modules, with exercises.
* [**Image processing with SciPy**](https://lectures.scientific-python.org/advanced/image_processing/index.html)
  and [**Mathematical optimization**](https://lectures.scientific-python.org/advanced/mathematical_optimization/index.html)
  in the Scientific Python Lectures, to go further.
* [**SciPy 1.0: fundamental algorithms for scientific computing in Python**](https://www.nature.com/articles/s41592-019-0686-2),
  P. Virtanen et al., Nature Methods, 2020.


<!----------------------------- External links ------------------------------->
[SciPy]: https://scipy.org
<!---------------------------------------------------------------------------->

<br/><br/>
---

Copyright © 2026 [Pascal Helson](https://sites.google.com/view/page-pers-phelson) •
Released under a [CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.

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
of visiting them one by one, we'll follow **one experiment**, from the raw
data to a physical model, and use each module when we need it. Along the way,
we'll practise what matters in any data analysis: looking at the data,
choosing a model, fitting it, estimating **uncertainties**, and checking the
result.

**The story.** You join *the spring lab*. The lab characterizes springs: a
small mass hangs on a spring, it is pulled down, released, and filmed by a
camera while it oscillates. Your job: find the **stiffness** and the
**damping** of the spring, and build a model that reproduces the
measurements. The story continues in the next lessons: simulating thousands
of springs quickly (performance), sharing the code (Git), and checking a
whole production (case study).

**Contents** (3.5 to 4 hours, including a break; parts and exercises marked ⋆
are for the fastest, or for later)

* [0. Update your environment](#0-update-your-environment) (15 min)
* [1. The problem](#1-the-problem) (15 min)
* [Act 1. Calibration: from data to a law](#act-1-calibration-from-data-to-a-law) (35 min)
* [Act 2. Where is the mass? Image processing](#act-2-where-is-the-mass-image-processing) (20 min)
* [Act 3. Irregular times: interpolation](#act-3-irregular-times-interpolation) (15 min)
* [Act 4. How fast does it oscillate? Fourier transform and filters](#act-4-how-fast-does-it-oscillate-fourier-transform-and-filters) (30 min)
* [Act 5. Stiffness and damping: fitting a model](#act-5-stiffness-and-damping-fitting-a-model) (35 min)
* [Act 6. Differential equations](#act-6-differential-equations) (40 min)
* [Act 7. Integrals, and equations from data](#act-7-integrals-and-equations-from-data) (20 min)
* [Epilogue](#epilogue)

> **Copying the examples**: the code blocks can be pasted directly in
> IPython, Spyder or a notebook (recommended for this lesson). The results
> are shown as comments (lines starting with `#`). The examples are written
> for Jupyter: values are displayed with `print(...)` and figures with
> `plt.show()`, so every cell shows all its results.



0. Update your environment
-------------------------------------------------------------------------------

The advanced part uses more packages than the beginner part. Let's make sure
that they are all installed in the course environment `sci`. Everything is
done in a **terminal** (*Terminal* on Linux and macOS, *Miniforge Prompt* on
Windows), not in a notebook, and needs no administrator rights.

**First, do you have the `sci` environment?** List your environments:

``` bash
(base) $ conda env list
# conda environments:
#
# base                 * /home/ana/miniforge3
# sci                    /home/ana/miniforge3/envs/sci
```

**If `sci` is in the list**, activate it and install (or update) the
packages of the course. conda only installs what is missing:

``` bash
(base) $ conda activate sci
(sci) $ conda install numpy scipy matplotlib pandas ipython jupyterlab spyder ipykernel spyder-kernels numba cython pytest openpyxl scikit-learn scikit-image tifffile git
```

**If `sci` is not in the list** (e.g. you did not follow the beginner part,
or you use another computer), create it with all the packages at once:

``` bash
(base) $ conda create -n sci python=3.12 numpy scipy matplotlib pandas ipython jupyterlab spyder ipykernel spyder-kernels numba cython pytest openpyxl scikit-learn scikit-image tifffile git
(base) $ conda activate sci
```

> If conda proposes to install packages from a channel other than
> `conda-forge`, or if you already use Anaconda, check your channels first
> (`conda config --show channels`): see the installation guide of the course.

**Check the installation.** Save this script as `check_install.py` and run it
with `python check_install.py`:

``` python
"""Check that all the packages of the course are installed."""

import importlib
import sys

packages = ["numpy", "scipy", "matplotlib", "pandas", "IPython", "jupyterlab",
            "spyder", "numba", "Cython", "pytest", "openpyxl", "sklearn",
            "skimage", "tifffile"]

print("Python", sys.version.split()[0], "in", sys.executable)
missing = []
for name in packages:
    try:
        module = importlib.import_module(name)
        print(f"  {name:12s} {getattr(module, '__version__', '?')}")
    except ImportError:
        missing.append(name)
        print(f"  {name:12s} MISSING")
if missing:
    print("Missing packages:", ", ".join(missing))
else:
    print("Everything is installed!")
```

``` bash
(sci) $ python check_install.py
Python 3.12.7 in /home/ana/miniforge3/envs/sci/bin/python
  numpy        2.3.1
  scipy        1.16.0
  ...
Everything is installed!
```

(Your versions will differ.) The path printed on the first line must end
with `envs/sci/...`: otherwise, you are using another Python. If you work in
JupyterLab, start it **from this environment**, and check in a cell that
`import sys; sys.executable` gives the same path.

Finally, create a folder for the lesson and start JupyterLab from it:

``` bash
(sci) $ cd Documents/python-course
(sci) $ mkdir spring-lab
(sci) $ cd spring-lab
(sci) $ jupyter lab
```



1. The problem
-------------------------------------------------------------------------------

### What is a spring?

A spring is a piece of elastic material, here a coiled wire, that resists
deformation: stretch it, and it pulls back; release it, and it returns to
its rest length. For small deformations, the force it exerts is
**proportional** to its extension: this is **Hooke's law**,

> F = −k Δx

where Δx is the extension (in metres), F the force (in newtons) and k the
**stiffness** of the spring (in N/m): a stiff spring has a large k. The minus
sign says that the force opposes the extension.

### The two experiments of the lab

```
   ///////////                ///////////
       |                          |
       §                          §
       §   spring                 §  <- released from 5 cm below
       §                          §     its equilibrium, it oscillates
       |                          |
     [m]  mass m                [m] ~~~ x(t), filmed by a camera
   ----- ruler                       (damped: the oscillation fades)

  1. Calibration (static)      2. Oscillation (dynamic)
```

1. **Calibration (static).** Known masses are hung on the spring, one at a
   time, and the extension is measured with a ruler once the mass is at rest.
2. **Oscillation (dynamic).** A mass of 0.2 kg is pulled down by 5 cm and
   released. A camera films it, and the position of the mass is extracted
   from each image.

### What do we look for?

Two numbers that characterize the spring:

* its **stiffness** k (N/m): how hard it pulls back;
* its **damping** coefficient c (kg/s): how fast it loses energy (friction
  in the air and in the material), which makes the oscillation fade.

And a **model** able to predict the motion of the mass. The two experiments
give two independent measurements of k: if they agree, we can trust them.

### Symbols used in this lesson

Symbol | Meaning | Unit
-------|---------|-----
m | mass hung on the spring | kg
g | acceleration of gravity, 9.81 on Earth: a mass m weighs m g newtons | m/s²
k | stiffness of the spring | N/m
c | damping coefficient | kg/s
Δx | extension of the spring (calibration) | m
x(t) | position of the mass around its rest position (oscillation) | m or cm
v(t) | velocity of the mass, dx/dt | m/s
f | frequency of the oscillation: number of oscillations per second | Hz
γ | damping rate: how fast the amplitude decreases | 1/s

### The data

Save this script as `generate_lab.py` and run it (`%run generate_lab.py` in a
notebook). It creates the data of the two experiments: the calibration, one
camera image, the first 10 seconds of the **video** of the oscillation (300
images), and the positions extracted from the whole recording by the lab's
tracking software.
The true values of the spring are written inside: try not to look at them
before the end!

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
# 4. The video: the camera films the mass (frames at the same irregular times)
n_frames = 300                                     # the first 10 seconds
true_position = 5.0 * np.exp(-gamma * t[:n_frames]) * np.cos(wd * t[:n_frames])
row = 60 + true_position / 0.1                     # 1 pixel = 1 mm, rest at row 60
video = np.empty((n_frames, 120, 160), dtype=np.uint8)
for i in range(n_frames):
    image = 200 * np.exp(-((x - 80)**2 + (y - row[i])**2) / (2 * 3**2))
    image = image + rng.normal(20, 15, image.shape)
    video[i] = np.clip(image, 0, 255)              # 8-bit images, as a camera
np.save("video.npy", video)
np.savetxt("video_times.csv", t[:n_frames], fmt="%.4f", header="time_s", comments="")
print("Written calibration.csv, frame.npy, oscillation.csv, video.npy and video_times.csv")
```

SciPy is organised in **sub-modules**, imported separately. We'll use:

``` python
import matplotlib.pyplot as plt
import numpy as np
from scipy import fft, integrate, linalg, ndimage, optimize, signal
from scipy.interpolate import CubicSpline
```



Act 1. Calibration: from data to a law
-------------------------------------------------------------------------------

### Look at the data first

``` python
masses, extensions = np.loadtxt("calibration.csv", delimiter=",",
                                skiprows=1, unpack=True)
print(masses)
# [0.05 0.1  0.15 0.2  0.25 0.3 ]
print(extensions)
# [0.0257 0.0513 0.0737 0.1015 0.1253 0.1489]

plt.plot(masses, 100 * extensions, "o")
plt.xlabel("Mass (kg)")
plt.ylabel("Extension (cm)")
plt.show()
```

The points are almost aligned: doubling the mass doubles the extension. But
almost is not a proof. **Can we find the law from the data alone?**

### Letting the data speak

Let's fit polynomials of degree 1 (a line), 2 and 3 to the data, with
`np.polyfit`, and compare how far the points are from each curve (the *root
mean square* of the residuals):

``` python
for degree in [1, 2, 3]:
    coefficients = np.polyfit(masses, extensions, degree)
    fitted = np.polyval(coefficients, masses)
    rms = np.sqrt(np.mean((extensions - fitted) ** 2))
    print(degree, coefficients.round(4), f"rms = {1000 * rms:.2f} mm")
# 1 [0.4947 0.0012] rms = 0.99 mm
# 2 [-0.0314  0.5057  0.0004] rms = 0.97 mm
# 3 [-0.9778  0.4819  0.4283  0.0035] rms = 0.88 mm
```

A higher degree always fits a little better: it has more parameters to follow
the noise. But going from degree 1 to 2 gains almost nothing (0.99 → 0.97
mm), much less than the measurement noise (about 1 mm). Is the coefficient of
m² of the degree 2 fit really different from zero? `cov=True` also returns
the uncertainties of the coefficients:

``` python
coefficients, covariance = np.polyfit(masses, extensions, 2, cov=True)
print(coefficients[0], np.sqrt(covariance[0, 0]))
# -0.031... 0.089...
```

−0.03 ± 0.09: compatible with zero. **The data say: a straight line is
enough.** Choosing the simplest model that describes the data within their
uncertainties is a general principle (and a trap in machine learning: a model
that fits the noise predicts badly).

### What physics says

Now physics tells us **why**. At rest, the mass doesn't move: the forces
acting on it balance. Its weight `m g` pulls it down; the spring pulls it up
with the force `k Δx`. At equilibrium:

> m g = k Δx  ⟹  Δx = (g / k) × m

The extension is proportional to the mass, with a slope `g / k`. In practice,
the ruler's zero is never exactly at the rest length of the spring (and the
small hook that holds the masses also stretches it a little): the measured
extension has a constant **offset** b. Hence the model:

> extension = a × mass + b,  with  a = g / k

Two unknowns: the slope `a`, which gives the stiffness `k = g / a`, and the
offset `b`, which is a nuisance of the measurement, but must be included in
the model, otherwise it would bias the slope.

### Least squares with linear algebra

Six measurements, two unknowns: six equations
`a × mass_i + b = extension_i`, that can't all be exactly satisfied because
of the measurement errors. The **least squares** solution is the one
minimizing the sum of the squared errors. In matrix form, the system is
`A @ [a, b] ≈ extensions`, where each row of `A` is `[mass_i, 1]`:

``` python
A = np.column_stack([masses, np.ones_like(masses)])
print(A)
# [[0.05 1.  ]
#  [0.1  1.  ]
#  [0.15 1.  ]
#  [0.2  1.  ]
#  [0.25 1.  ]
#  [0.3  1.  ]]

coefficients, residues, rank, singular_values = linalg.lstsq(A, extensions)
a, b = coefficients
print(a, b)
# 0.4947... 0.00115...
```

`scipy.linalg` contains all the classic linear algebra: solving systems
(`solve`), least squares (`lstsq`), determinants (`det`), inverses (`inv`),
eigenvalues (`eig`, `eigh`), decompositions (`lu`, `qr`, `svd`...). The `@`
operator is the matrix product: `A @ coefficients` gives the fitted
extensions.

> **Coming from MATLAB?** `linalg.lstsq(A, y)` is MATLAB's `A \ y` for an
> over-determined system, and `@` is MATLAB's `*` (in numpy, `*` multiplies
> element by element, like MATLAB's `.*`).

### How precise is k?

A measurement without uncertainty is not a measurement. The residuals (the
differences between the data and the line) estimate the noise of the
measurements; the theory of least squares then gives the covariance matrix of
the parameters, `s² (AᵀA)⁻¹`, where `s²` is the variance of the residuals
(with `n − 2` degrees of freedom, since we fitted 2 parameters):

``` python
residuals = extensions - A @ coefficients
s2 = residuals @ residuals / (len(extensions) - 2)
covariance = s2 * linalg.inv(A.T @ A)
sigma_a, sigma_b = np.sqrt(np.diag(covariance))

k = 9.81 / a
sigma_k = k * sigma_a / a              # relative errors are the same for 1/a
print(f"k = {k:.2f} ± {sigma_k:.2f} N/m")
print(f"offset b = {1000 * b:.1f} ± {1000 * sigma_b:.1f} mm")
# k = 19.83 ± 0.23 N/m
# offset b = 1.2 ± 1.1 mm
```

The stiffness is known within about 1 %. The offset is small, a millimetre or
so: the ruler was well placed. Always look at the residuals too: they must be
randomly scattered around zero, without a trend (otherwise the model is
missing something).

``` python
plt.plot(masses, 1000 * residuals, "o")
plt.axhline(0, color="grey")
plt.xlabel("Mass (kg)")
plt.ylabel("Residual (mm)")
plt.show()
```

### Exercises

**1.1** `optimize.curve_fit` fits any function, and directly returns the
covariance matrix of the parameters. Fit `extension = a × mass + b` with it,
and check that you get the same values and uncertainties.

<details><summary>Answer</summary>

``` python
def line(mass, a, b):
    return a * mass + b

params, cov = optimize.curve_fit(line, masses, extensions)
print(params, np.sqrt(np.diag(cov)))
# [0.49474286 0.00115333] [0.00579862 0.00112912]
```

Same values, same uncertainties: for a linear model, `curve_fit` solves the
same least squares problem. We'll use it for non-linear models in Act 5.
</details>

**1.2** With only two measurements, the system has exactly one solution. A
colleague measured the extension twice with the **same** mass (0.1 kg) by
mistake. What happens with `linalg.solve`? Why?

<details><summary>Answer</summary>

``` python
A2 = np.array([[0.1, 1.0],
               [0.1, 1.0]])
print(linalg.solve(A2, [0.050, 0.051]))
# LinAlgError: A singular matrix detected: ...
```

The two equations have the same left-hand side: the matrix is **singular**
(its determinant `linalg.det(A2)` is 0), and the two unknowns can't be
separated. Two measurements with the same mass give no information on the
slope. Good experimental design (masses spread over the range) matters as
much as the analysis.
</details>

**1.3** What would be the stiffness if we had forgotten the offset, i.e.
fitted `extension = a × mass` (a line through the origin)? Is the difference
significant?

<details><summary>Answer</summary>

``` python
a0, *_ = linalg.lstsq(masses[:, np.newaxis], extensions)
print(9.81 / a0[0])
# 19.61...
```

`masses[:, np.newaxis]` makes a matrix of one column. k = 19.61 instead of
19.83 N/m: a difference close to the uncertainty (0.23). Even a 1 mm offset
shifts k noticeably; with a larger offset, forcing the line through zero
would strongly bias k. When unsure, include the offset: it costs one
parameter, and the data tell whether it is needed.
</details>

**1.4** ⋆ The masses are known within ±1 g. Does this uncertainty matter,
compared with the uncertainty from the residuals? (Hint: compare the
relative uncertainty on the masses with the one on `a`.)

<details><summary>Answer</summary>

An error of 1 g on masses between 50 and 300 g is a relative error of 0.3 to
2 %; the slope `a` is known within 0.0058 / 0.495 ≈ 1.2 %. Both are of the
same order: the uncertainty on the masses should be taken into account,
typically by repeating the analysis with masses randomly perturbed by ±1 g
(a *Monte Carlo* propagation of errors) and looking at the spread of k.
</details>



Act 2. Where is the mass? Image processing
-------------------------------------------------------------------------------

The positions of the oscillating mass come from a camera: each image shows a
bright spot (a reflective sticker on the mass). Let's see how a position is
extracted from one image.

``` python
frame = np.load("frame.npy")
print(frame.shape)
# (120, 160)
plt.imshow(frame, cmap="gray")
plt.colorbar()
plt.show()
```

For numpy, an image is a 2D array: `frame[row, column]` is the brightness of
one pixel. The brightest pixel is a first guess of the position, but noise
can fool it. Smoothing the image with a Gaussian filter (`scipy.ndimage`)
averages each pixel with its neighbours, and makes the spot stand out:

``` python
row, col = np.unravel_index(frame.argmax(), frame.shape)
print(row, col)
# 41 98

smooth = ndimage.gaussian_filter(frame, sigma=3)
mask = smooth > smooth.max() / 2                 # the pixels of the spot
center = ndimage.center_of_mass(smooth * mask)
print(center[0], center[1])   # row, column
# 41.909... 97.322...
```

`argmax` gives the position of the maximum in the flattened array, and
`np.unravel_index` converts it into (row, column). The **center of mass** of
the spot, weighted by the brightness, uses all the pixels of the spot: it
gives a position **between** pixels (*sub-pixel*). The true position, used to
create the image, is (41.8, 97.3).

To get a position in centimetres, the camera was calibrated by filming a
ruler: one pixel is 1 mm. Positions are measured relative to the rest position
of the mass, at row 60 (rows increase downwards, so a positive position is
below the rest position):

``` python
pixel_size = 0.1                       # cm per pixel
rest_row = 60
position_cm = (center[0] - rest_row) * pixel_size
print(position_cm)
# -1.80...
```

`scipy.ndimage` works on images (and arrays of any dimension): filters
(`gaussian_filter`, `median_filter`, `sobel`...), morphology
(`binary_opening`, `binary_fill_holes`...), labelling and measurements
(`label`, `center_of_mass`, `sum`...), geometric transformations (`rotate`,
`zoom`, `shift`...).

### The whole video

A video is just a **stack of images**: a 3D array, `video[i]` being the
image number `i`. The camera saves 8-bit images (integers from 0 to 255, type
`uint8`), with the time of each image in a separate file:

``` python
video = np.load("video.npy")
video_times = np.loadtxt("video_times.csv", skiprows=1)
print(video.shape, video.dtype)
# (300, 120, 160) uint8
print(video_times[:3])
# [0.     0.0243 0.0673]
```

300 images of 120 × 160 pixels. To **watch** it, matplotlib's `FuncAnimation`
calls a function that updates the image for each frame (as for the Game of
Life). In a notebook, `to_jshtml()` turns the animation into a small player
with play and pause buttons; we show one image out of two, to keep it light:

``` python
from IPython.display import HTML
from matplotlib.animation import FuncAnimation

fig, ax = plt.subplots(figsize=(4, 3), dpi=72)
image = ax.imshow(video[0], cmap="gray", vmin=0, vmax=255)

def update(i):
    image.set_data(video[i])
    ax.set_title(f"t = {video_times[i]:.2f} s")
    return [image]

animation = FuncAnimation(fig, update, frames=range(0, len(video), 2), interval=60)
plt.close(fig)                       # don't also show a still image
HTML(animation.to_jshtml())
```

The bright spot goes up and down, less and less: the damped oscillation, as
the camera saw it. (In Spyder or a script, replace the last two lines by
`plt.show()`, with the graphics backend set to *Automatic* in Spyder; to save
the video, `animation.save("video.gif", fps=15)`.)

### Tracking the mass in every frame

Now apply the method of the single frame to **every** frame: smooth, keep the
spot, compute its center of mass, convert into centimetres.

``` python
def locate(image, sigma=3):
    """Row and column of the center of the bright spot of an image."""
    smooth = ndimage.gaussian_filter(image.astype(float), sigma)
    return ndimage.center_of_mass(smooth * (smooth > smooth.max() / 2))

rows = np.array([locate(image)[0] for image in video])
tracked = (rows - rest_row) * pixel_size           # positions in cm
print(tracked[:4].round(2))
# [5.01 4.83 3.84 2.47]

plt.plot(video_times, tracked, ".-")
plt.xlabel("Time (s)")
plt.ylabel("Position (cm)")
plt.show()
```

`image.astype(float)` converts the 8-bit integers before computing (filters
on `uint8` would round their results). Tracking 300 frames takes a fraction of
a second. The curve is the oscillation of the mass, smooth and regular: the
video has become a **time series**, ready for the next acts.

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
plt.show()
```

`sigma` is the width (in pixels) of the blur. Too small, the noise remains;
too large, the spot spreads out and merges with its surroundings. A good rule:
close to the size of the objects you look for.
</details>

**2.2** Is the center of mass really better than the brightest pixel? Test
both methods on 100 images with a spot at a **known** random position, and
compare their mean errors.

<details><summary>Answer</summary>

``` python
rng = np.random.default_rng(1)
y, x = np.mgrid[0:120, 0:160]
errors_max, errors_com = [], []
for _ in range(100):
    cy, cx = rng.uniform(20, 100), rng.uniform(20, 140)
    image = 200 * np.exp(-((x - cx)**2 + (y - cy)**2) / (2 * 3**2))
    image = image + rng.normal(20, 15, image.shape)
    r, c = np.unravel_index(image.argmax(), image.shape)
    errors_max.append(np.hypot(r - cy, c - cx))
    smooth = ndimage.gaussian_filter(image, 3)
    r, c = ndimage.center_of_mass(smooth * (smooth > smooth.max() / 2))
    errors_com.append(np.hypot(r - cy, c - cx))
print(np.mean(errors_max), np.mean(errors_com))
# 0.825... 0.105...
```

The center of mass is 8 times more precise (0.1 pixel). This kind of test, on
synthetic data where the truth is known, is the best way to **validate** a
measurement method before trusting it on real data.
</details>

**2.3** ⋆ A reflection creates a second, fainter spot. Add it to the frame,
then use `ndimage.label` to find both spots and their centers.

<details><summary>Answer</summary>

``` python
y, x = np.mgrid[0:120, 0:160]
frame2 = frame + 120 * np.exp(-((x - 30)**2 + (y - 80)**2) / (2 * 3**2))
smooth = ndimage.gaussian_filter(frame2, 3)
labels, n = ndimage.label(smooth > 60)
print(n)
# 2
print(np.array(ndimage.center_of_mass(smooth, labels, range(1, n + 1))))
# [[41.87824094 97.35785578]
#  [79.980593   30.0156405 ]]
```

`label` numbers each group of connected pixels; `center_of_mass` with the
labels computes one center per object. To track the mass, we would keep the
brightest one.
</details>

**2.4** Track the mass in the video with the **brightest pixel** instead of
the center of mass. Compare the two curves on the first second. Which one is
smoother?

<details><summary>Answer</summary>

``` python
rows_max = np.array([np.unravel_index(image.argmax(), image.shape)[0]
                     for image in video])
tracked_max = (rows_max - rest_row) * pixel_size
plt.plot(video_times, tracked_max, ".", label="brightest pixel")
plt.plot(video_times, tracked, label="center of mass")
plt.xlim(0, 1)
plt.legend()
plt.show()
```

The brightest pixel jumps by whole pixels (1 mm) and is fooled by the noise:
its error is about 0.6 mm, against 0.07 mm for the center of mass. As in
exercise 2.2, the method of measurement matters.
</details>

**2.5** ⋆ *(After Act 5.)* The lab's tracking software, which produced
`oscillation.csv`, has a precision of about 3 mm. Fit the damped oscillation
of Act 5 to **your** tracked positions (10 s only), and compare the
stiffness and its uncertainty with those of Act 5.

<details><summary>Answer</summary>

``` python
p_video, cov_video = optimize.curve_fit(damped, video_times, tracked,
                                        p0=[5, 0.25, 1.6, 0])
errors_video = np.sqrt(np.diag(cov_video))
f_v, gamma_v = p_video[2], p_video[1]
k_video = m * ((2 * np.pi * f_v)**2 + gamma_v**2)
sigma_k_video = m * 2 * (2 * np.pi)**2 * f_v * errors_video[2]
print(k_video, sigma_k_video, 2 * m * gamma_v)
# 19.9997... 0.0006... 0.1000...
```

k = 19.9997 ± 0.0006 N/m and c = 0.1000 kg/s: 40 times more precise than with
`oscillation.csv`, with less than half the duration. A better processing of
the raw data (the video) improves every result downstream. Keep the raw data,
and question the processing done by others!
</details>



Act 3. Irregular times: interpolation
-------------------------------------------------------------------------------

We tracked 10 s of video. The lab's tracking software processed the whole
recording (24 s), with a simpler and less precise method (about 3 mm), and
produced the file `oscillation.csv`: the position of the mass (in cm, around
its rest position) at each time. As often, we continue with these
already-processed data (exercise 2.5 shows what our own tracking would
gain). Notice that the camera is cheap: images are not regularly spaced in
time.

``` python
t, x = np.loadtxt("oscillation.csv", delimiter=",", skiprows=1, unpack=True)
print(len(t), t[-1])
# 701 24.2751
print(np.diff(t).min(), np.diff(t).max())
# 0.020000000000000018 0.05000000000000071   (rounding errors: 0.02 and 0.05)
```

Many tools (the Fourier transform, filters) need **regularly spaced**
samples. **Interpolation** estimates the values between the measurements. We
resample the signal at 50 Hz (every 0.02 s) with a cubic spline, a smooth
curve passing through all the points:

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
plt.show()
```

`CubicSpline(t, x)` returns a **function**, which can be evaluated at any
time between `t[0]` and `t[-1]`. `scipy.interpolate` also offers linear,
nearest-neighbour or smoothing splines, and interpolation in 2D or more.

Why 50 Hz? The images arrive every 0.02 to 0.05 s: resampling much faster
would invent detail that was never measured. Choose a rate close to the real
one.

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
plt.show()
```

With such dense data, both are close. Linear interpolation is robust and
never overshoots; the cubic spline is smooth, which suits a smooth physical
signal, but can oscillate between noisy points.
</details>

**3.2** What does the spline give **after** the last measurement, e.g. at
`t[-1] + 1` and `t[-1] + 5`?

<details><summary>Answer</summary>

``` python
spline = CubicSpline(t, x)
print(spline([t[-1] + 1, t[-1] + 5]))
# [  1086.9... 122442.7...]   (approximately)
```

Absurd values: outside the measured range, the spline **extrapolates** its
last cubic polynomial, which explodes. Never use an interpolation outside the
range of the data.
</details>



Act 4. How fast does it oscillate? Fourier transform and filters
-------------------------------------------------------------------------------

### The idea of the Fourier transform

Any signal can be written as a sum of sinusoids of different frequencies.
The **Fourier transform** finds them: its *spectrum* shows how much of each
frequency the signal contains. Let's try it on a signal we built ourselves:
two sinusoids, at 1.5 Hz (amplitude 1) and 4 Hz (amplitude 0.5):

``` python
t_demo = np.arange(0, 20, 1 / fs)
demo = np.sin(2 * np.pi * 1.5 * t_demo) + 0.5 * np.sin(2 * np.pi * 4 * t_demo)
spectrum_demo = np.abs(fft.rfft(demo))
freqs_demo = fft.rfftfreq(demo.size, d=1 / fs)

fig, axes = plt.subplots(1, 2, figsize=(11, 3.5))
axes[0].plot(t_demo, demo)
axes[0].set_xlim(0, 3)
axes[0].set_xlabel("Time (s)")
axes[1].plot(freqs_demo, spectrum_demo)
axes[1].set_xlim(0, 10)
axes[1].set_xlabel("Frequency (Hz)")
plt.show()
```

The spectrum shows two peaks, at 1.5 and 4 Hz, the second one half as high:
the Fourier transform has "unmixed" the signal. A few facts to know:

* `fft.rfft` is the transform of a **real** signal (the most common case),
  and `fft.rfftfreq(n, d)` gives the frequency of each value, for `n` samples
  spaced by `d` seconds;
* the highest frequency that can be seen is half the sampling frequency (25
  Hz here, the *Nyquist frequency*);
* the frequency **resolution** is `1 / duration`: 0.05 Hz for 20 s.

### The spring's frequency

``` python
spectrum = fft.rfft(x_reg)
freqs = fft.rfftfreq(x_reg.size, d=1 / fs)
power = np.abs(spectrum)
print(freqs[power.argmax()])
# 1.606...

plt.plot(freqs, power)
plt.xlim(0, 10)
plt.xlabel("Frequency (Hz)")
plt.show()
```

The spring oscillates at about **1.6 Hz**. The spectrum also shows the
noise: a low floor spread over all frequencies.

### Filtering the noise

Since the signal is below 2 Hz, the high frequencies are only noise: a
**low-pass filter** removes them. `scipy.signal` designs it (here a
Butterworth filter of order 4, cut at 5 Hz), and `filtfilt` applies it
forwards and backwards, which avoids any time shift:

``` python
b, a = signal.butter(4, 5, fs=fs)
x_filt = signal.filtfilt(b, a, x_reg)

plt.plot(t_reg, x_reg, label="interpolated")
plt.plot(t_reg, x_filt, label="filtered")
plt.xlim(0, 5)
plt.legend()
plt.show()
```

(`b` and `a` are the coefficients of the filter, nothing to do with the line
of Act 1.) Now the maxima of the oscillation can be found reliably with
`find_peaks`; `distance` imposes at least half a second between two peaks:

``` python
peaks, _ = signal.find_peaks(x_filt, distance=fs // 2)
t_peaks, x_peaks = t_reg[peaks], x_filt[peaks]
print(t_peaks[:4].round(2), x_peaks[:4].round(2))
# [0.62 1.26 1.88 2.52] [4.11 3.55 3.02 2.71]
```

The peaks decrease: the oscillation is **damped**. Act 5 will measure how
fast.

> **Coming from MATLAB?** `fft`, `butter`, `filtfilt` and `findpeaks` have
> the same names and arguments in `scipy.fft` and `scipy.signal`, except
> `find_peaks`, with an underscore.

### Exercises

**4.1** The frequency resolution of the spectrum of `x_reg` is
`1 / duration`. What is it? A trick to locate the peak more precisely is
*zero padding*: compute the transform on 8 times more points
(`fft.rfft(x_reg, n)` adds zeros). What frequency do you get?

<details><summary>Answer</summary>

``` python
print(1 / (t_reg[-1] - t_reg[0]))
# 0.0412...                           # Hz: the peak is known within ~0.04 Hz

n = 8 * x_reg.size
freqs8 = fft.rfftfreq(n, d=1 / fs)
power8 = np.abs(fft.rfft(x_reg, n))
print(freqs8[power8.argmax()])
# 1.5908...
```

Zero padding interpolates the spectrum and locates the peak more precisely:
1.591 Hz, confirmed by the fit of Act 5. (It doesn't add information: two
close frequencies still can't be separated.)
</details>

**4.2** Run `find_peaks` on the **unfiltered** signal `x_reg`, with the same
`distance`. How many peaks do you get, compared with the filtered signal?
Plot both.

<details><summary>Answer</summary>

``` python
peaks_raw, _ = signal.find_peaks(x_reg, distance=fs // 2)
print(len(peaks_raw), len(peaks))
# 37 35
plt.plot(t_reg, x_reg)
plt.plot(t_reg[peaks_raw], x_reg[peaks_raw], "x")
plt.show()
```

On the noisy signal, the noise creates spurious maxima, especially at the end,
when the oscillation becomes smaller than the noise. Filtering first makes the
detection more reliable, but no filter can recover a signal buried in the
noise: only trust the peaks clearly above it.
</details>

**4.3** ⋆ Filter `x_reg` with a cut-off frequency of 1 Hz instead of 5 Hz.
What happens to the oscillation? Why must the cut-off be chosen with care?

<details><summary>Answer</summary>

``` python
b1, a1 = signal.butter(4, 1, fs=fs)
plt.plot(t_reg, signal.filtfilt(b1, a1, x_reg), label="cut at 1 Hz")
plt.plot(t_reg, x_filt, label="cut at 5 Hz")
plt.xlim(5, 10)
plt.legend()
plt.show()
```

The 1.6 Hz oscillation is now above the cut-off: it is strongly attenuated,
and the filtered signal no longer represents the motion. A filter must keep
the frequencies of the signal and remove those of the noise only: look at the
spectrum first.
</details>



Act 5. Stiffness and damping: fitting a model
-------------------------------------------------------------------------------

### The physics of the motion

When the mass moves, three forces act on it, measured around its equilibrium
position (where the weight and the spring at rest balance, Act 1): the
spring pulls it back, `−k x`; friction opposes its velocity, `−c v`; Newton's
second law says that the mass times its acceleration equals the sum of the
forces:

> m x'' = −k x − c x'

(`x'` is the velocity, `x''` the acceleration). The solution of this equation,
for a mass released at rest, is a **damped oscillation**:

> x(t) = A e^(−γ t) cos(2π f t + φ),  with  γ = c / (2m)  and  (2π f)² = k / m − γ²

The amplitude decreases exponentially at the rate γ, while the mass oscillates
at the frequency f. **What we look for:** measure γ and f on the data, then
deduce `c = 2 m γ` and `k = m ((2π f)² + γ²)`.

### First approach: the envelope of the peaks

The peaks found in Act 4 follow the envelope `A0 e^(−γ t)`. Let's **fit** this
model, i.e. find the `A0` and `γ` that bring it closest to the peaks.
`optimize.curve_fit` does it by least squares, like Act 1, but for any
function, even non-linear in its parameters:

``` python
def envelope(t, A0, gamma):
    return A0 * np.exp(-gamma * t)

keep = x_peaks > 0.5                       # peaks clearly above the noise
params, covariance = optimize.curve_fit(envelope, t_peaks[keep], x_peaks[keep],
                                        p0=[5, 0.1])
A0, gamma = params
errors = np.sqrt(np.diag(covariance))      # standard uncertainties
print(params.round(3), errors.round(3))
# [4.632 0.222] [0.139 0.009]
```

`p0` is the starting point of the search: for a non-linear model, the
optimizer improves the parameters step by step from there.

When will the oscillation be below 1 % of its initial amplitude? This is a
**root-finding** problem: find `t` such that `envelope(t) − 0.01 A0 = 0`.
`optimize.brentq` finds the root in an interval where the function changes
sign:

``` python
print(optimize.brentq(lambda s: envelope(s, A0, gamma) - 0.01 * A0, 0, 100))
# 20.769...
print(np.log(100) / gamma)                  # the exact answer, for checking
# 20.769...
```

(`lambda s: ...` defines a small anonymous function of `s`.)

### Better: fit the whole signal

We used only 18 peaks. Why not fit the **whole** signal, with its 700 points?
The model is the damped cosine, with 4 parameters. The starting values come
from what we've already measured (amplitude 5 cm, γ from the peaks, f from
the spectrum). We also give `curve_fit` the uncertainty of each measurement,
0.3 cm (the noise of the camera, estimated on images of the mass at rest):

``` python
def damped(t, A, gamma, f, phi):
    return A * np.exp(-gamma * t) * np.cos(2 * np.pi * f * t + phi)

sigma_x = np.full(t.size, 0.3)
p, covariance = optimize.curve_fit(damped, t, x, p0=[5, gamma, 1.6, 0],
                                   sigma=sigma_x, absolute_sigma=True)
errors = np.sqrt(np.diag(covariance))
for name, value, error in zip(["A", "gamma", "f", "phi"], p, errors):
    print(f"{name:6s} {value:.4f} ± {error:.4f}")
# A      4.9738 ± 0.0789
# gamma  0.2474 ± 0.0055
# f      1.5910 ± 0.0009
# phi    -0.0007 ± 0.0162
```

The frequency is now known within 0.06 %, and γ twice more precisely than
with the peaks.

### Is the model good? Residuals and χ²

A good fit leaves residuals that look like the noise: no structure, and an
amplitude equal to the measurement uncertainty. The **reduced χ²** sums the
squared residuals in units of their uncertainty, divided by the number of
degrees of freedom (points minus parameters): close to 1 for a good model.

``` python
residuals = x - damped(t, *p)
chi2_reduced = np.sum((residuals / sigma_x) ** 2) / (t.size - 4)
print(chi2_reduced)
# 0.88...

plt.plot(t, residuals, ".", markersize=2)
plt.axhline(0, color="grey")
plt.xlabel("Time (s)")
plt.ylabel("Residual (cm)")
plt.show()
```

χ² ≈ 0.9 and residuals without structure: the damped oscillation describes the
data within their noise. A χ² much larger than 1 would mean a bad model (or
underestimated uncertainties); much smaller, overestimated uncertainties.

### Back to physics: two measurements of k

``` python
m = 0.2
f_fit, gamma_fit = p[2], p[1]
k_dynamic = m * ((2 * np.pi * f_fit)**2 + gamma_fit**2)
sigma_k_dynamic = m * 2 * (2 * np.pi)**2 * f_fit * errors[2]   # from the error on f
c = 2 * m * gamma_fit
print(f"k = {k_dynamic:.2f} ± {sigma_k_dynamic:.2f} N/m,  c = {c:.4f} kg/s")
# k = 20.00 ± 0.02 N/m,  c = 0.0990 kg/s

print((k_dynamic - k) / np.hypot(sigma_k, sigma_k_dynamic))
# 0.726...
```

The stiffness from the oscillation (20.00 ± 0.02 N/m) and from the
calibration (19.83 ± 0.23 N/m) differ by 0.7 times their combined
uncertainty: they **agree**. Two independent methods, one consistent
result: we can trust k. The dynamic method is ten times more precise.

### Exercises

**5.1** Fit the whole signal again, with a starting frequency of 10 Hz
instead of 1.6 Hz. What happens? What does it teach you about `p0`?

<details><summary>Answer</summary>

``` python
print(optimize.curve_fit(damped, t, x, p0=[5, 0.2, 10, 0])[0].round(3))
# [-0.054  0.032  9.918 -0.989]
```

The fit "converges", without any error, to a meaningless result: a tiny
oscillation at 9.9 Hz. The optimizer found a **local** minimum near its
starting point. Non-linear fits need good starting values: here the FFT
gives the frequency, the first peaks the amplitude and damping. Always plot
the fitted model over the data, and look at the residuals.
</details>

**5.2** Fit the **wrong** model: an undamped oscillation
`A cos(2π f t + φ)`. Compute its reduced χ² and plot its residuals. What do
you conclude?

<details><summary>Answer</summary>

``` python
def undamped(t, A, f, phi):
    return A * np.cos(2 * np.pi * f * t + phi)

q, _ = optimize.curve_fit(undamped, t, x, p0=[2, 1.6, 0], sigma=sigma_x)
residuals_u = x - undamped(t, *q)
print(np.sum((residuals_u / sigma_x) ** 2) / (t.size - 3))
# 8.49...
plt.plot(t, residuals_u, ".", markersize=2)
plt.show()
```

The reduced χ² is 8.5, far above 1, and the residuals show a clear structure: a
decaying oscillation that the model can't follow. Residuals and χ² tell
**when** a model is wrong, and often **how**.
</details>

**5.3** `optimize.minimize_scalar` finds the minimum of a function of one
variable. Use it to find the time of the first minimum of the fitted model,
between 0 and 0.6 s, and compare with half a period `1 / (2f)`.

<details><summary>Answer</summary>

``` python
result = optimize.minimize_scalar(lambda s: damped(s, *p), bounds=(0, 0.6),
                                  method="bounded")
print(result.x, 1 / (2 * p[2]))
# 0.3118... 0.3142...
```

Slightly before half a period: the damping shifts the extrema a little.
`optimize.minimize` does the same for functions of several variables.
</details>



Act 6. Differential equations
-------------------------------------------------------------------------------

### What is a differential equation?

Newton's law, `m x'' = −k x − c x'`, is a **differential equation**: it
doesn't give the position directly, but a relation between the position and
its rate of change (its derivatives). Knowing the state of the system **now**
(position and velocity), it tells how this state changes in the next instant.
Starting from an **initial state**, we can thus follow the system step by
step: this is an *initial value problem*.

The damped oscillation of Act 5 is its exact solution. But most real models
(a non-linear spring, a forcing, several coupled masses, a chemical reaction,
a population...) have no exact solution: they are solved **numerically**.
Let's learn how, on our spring, where we can check the result.

The numerical methods work with equations of the **first order**: the rate of
change of a list of variables, `y' = F(t, y)`. A second order equation is
written as a system of two first order equations, for the position and the
velocity:

> x' = v,  v' = −(k x + c v) / m

The state is `y = [x, v]`, and `F` returns `[x', v'] = [v, −(k x + c v)/m]`.

### Solving it by hand: Euler's method

The simplest method cuts time into small steps `dt`, and assumes that the rate
of change is constant during a step: `y(t + dt) ≈ y(t) + F(t, y) dt`. Let's
compare two versions, over 24 s with `dt = 0.01` s:

``` python
def euler(dt=0.01, duration=24, semi_implicit=False):
    """Final position and energy of the spring, with Euler's method."""
    x, v = 0.05, 0.0
    for _ in range(int(duration / dt)):
        a = -(k * x + c * v) / m
        if semi_implicit:
            v = v + a * dt               # new velocity first...
            x = x + v * dt               # ...used for the position
        else:
            x, v = x + v * dt, v + a * dt  # both from the old state
    return x, 0.5 * k * x**2 + 0.5 * m * v**2

x_end, energy_end = euler(semi_implicit=False)
print(x_end, energy_end)
# 19.0... 3597...   (approximately)
x_end, energy_end = euler(semi_implicit=True)
print(x_end, energy_end)
# 0.000110... 1.639...e-07
```

The initial energy is 0.025 J. With the **explicit** Euler method, the mass
ends up 19 m away with 3600 J: the numerical solution **explodes**, although
the equation is perfectly sensible. The **semi-implicit** version (velocity
updated first) stays close to the true solution (about 0.13 mm after 24 s).
The lesson: the numerical method matters as much as the equation, and a
simulation can be completely wrong without any error message.

### solve_ivp: methods with error control

`integrate.solve_ivp` (*initial value problem*) uses much better methods
(by default, an adaptive Runge–Kutta method of order 5, `RK45`): it adapts
the size of each step to keep the estimated error below a tolerance (`rtol`,
relative, and `atol`, absolute). We give it the function `F`, the time
interval and the initial state:

``` python
def spring(t, state):
    x, v = state
    return [v, -(k * x + c * v) / m]

solution = integrate.solve_ivp(spring, (0, t_reg[-1]), [0.05, 0.0],
                               t_eval=t_reg, rtol=1e-8, atol=1e-10,
                               dense_output=True)
print(solution.message)
# The solver successfully reached the end of the integration interval.

x_model = 100 * solution.y[0]              # in cm
plt.plot(t_reg, x_filt, label="experiment")
plt.plot(t_reg, x_model, "--", label="model")
plt.xlabel("Time (s)")
plt.legend()
plt.show()
```

`solution.y` contains the position and the velocity at each time of
`t_eval` (one row per variable). The model, with k from the calibration and c
from the fit, follows the experiment closely.

### Events: when does something happen?

Often, the question is not "where is the mass at time t?", but "**when** does
something happen?". `solve_ivp` can detect **events**: a function of the state
that becomes zero. When does the energy fall below 0.01 % of its initial value
(amplitude below 1 %)? And when does the mass reach its lowest points
(velocity changing from negative to positive)?

``` python
energy0 = 0.5 * k * 0.05**2

def at_rest(t, state):
    x, v = state
    return 0.5 * k * x**2 + 0.5 * m * v**2 - 1e-4 * energy0

at_rest.terminal = True            # stop the integration at this event
at_rest.direction = -1             # only when the function decreases

def lowest_point(t, state):
    return state[1]                # the velocity crosses zero...

lowest_point.direction = 1         # ...from negative to positive

events = integrate.solve_ivp(spring, (0, 100), [0.05, 0.0],
                             events=[at_rest, lowest_point], rtol=1e-8, atol=1e-10)
print(events.t_events[0])          # time of rest
# [18.57...]
print(np.diff(events.t_events[1][:4]))    # time between successive lowest points
# [0.6312... 0.6312... 0.6312...]
```

The attributes `terminal` and `direction`, added to the functions, control the
events. The spring comes to rest after 18.6 s (stopping the integration, even
though we asked for 100 s), and the period is 0.631 s, i.e. 1/0.631 = 1.584 Hz
(slightly below the 1.591 Hz of the data, since k from the calibration is a
little smaller than the dynamic one).

### A driven spring: resonance

Let's now **force** the spring with a small periodic force `F0 cos(ω t)`
(e.g. a vibrating support). The equation becomes `m x'' = −k x − c x' + F0
cos(ω t)`, with no simple solution for the beginning of the motion. After a
while, the spring oscillates at the frequency of the force, with an amplitude
that depends on ω. Let's simulate it for 41 frequencies around the natural
frequency `ω0 = √(k/m)`, and measure the amplitude once the motion is
established (between 40 and 60 s):

``` python
F0 = 0.02                                  # N
omega0 = np.sqrt(k / m)

def driven(t, state, omega):
    x, v = state
    return [v, (F0 * np.cos(omega * t) - k * x - c * v) / m]

omegas = np.linspace(0.5 * omega0, 1.5 * omega0, 41)
amplitudes = []
for omega in omegas:
    sol = integrate.solve_ivp(driven, (0, 60), [0, 0], args=(omega,),
                              t_eval=np.linspace(40, 60, 2001), rtol=1e-8, atol=1e-10)
    amplitudes.append(np.abs(sol.y[0]).max())
amplitudes = np.array(amplitudes)

gamma_c = c / (2 * m)
theory = (F0 / m) / np.sqrt((omega0**2 - omegas**2)**2 + (2 * gamma_c * omegas)**2)
plt.plot(omegas / omega0, 1000 * amplitudes, "o", label="simulation")
plt.plot(omegas / omega0, 1000 * theory, label="theory")
plt.xlabel("Driving frequency / natural frequency")
plt.ylabel("Amplitude (mm)")
plt.legend()
plt.show()

print(1000 * amplitudes.max(), 1000 * F0 / k)     # amplitude at resonance vs static
# 20.29... 1.008...
```

`args=(omega,)` passes the extra parameter to the function. At **resonance**
(ω = ω0), the amplitude is 20 times larger than the static displacement F0/k:
a weak force at the right frequency has a strong effect (a classic danger for
bridges and machines, and the principle of many sensors). The simulation
matches the theoretical resonance curve within 0.004 %.

### ⋆ Several masses: coupled springs

Two identical masses hang one below the other, each held by a spring of
stiffness k (damping neglected). Each mass feels the springs above and below
it:

> m x1'' = −k x1 + k (x2 − x1),  m x2'' = −k (x2 − x1)

Four variables now (two positions, two velocities). Pull the lower mass down
by 5 cm, and release:

``` python
def coupled(t, state):
    x1, x2, v1, v2 = state
    return [v1, v2, (-2 * k * x1 + k * x2) / m, (k * x1 - k * x2) / m]

t_long = np.arange(0, 60, 1 / fs)
sol2 = integrate.solve_ivp(coupled, (0, 60), [0, 0.05, 0, 0], t_eval=t_long,
                           rtol=1e-8, atol=1e-10)
plt.plot(t_long, 100 * sol2.y[0], label="upper mass")
plt.plot(t_long, 100 * sol2.y[1], label="lower mass")
plt.xlim(0, 10)
plt.legend()
plt.show()
```

The motion looks irregular. Its spectrum reveals two frequencies, the **normal
modes** of the system:

``` python
power2 = np.abs(fft.rfft(sol2.y[0]))
freqs2 = fft.rfftfreq(t_long.size, 1 / fs)
peaks2, _ = signal.find_peaks(power2, height=power2.max() / 10)
print(freqs2[peaks2])
# [0.98333333 2.56666667]
```

Linear algebra predicts them: writing the equations as `M x'' = −K x`, with
the mass matrix `M` and the stiffness matrix `K`, the frequencies are given by
the **eigenvalues** of the problem `K u = ω² M u` (Act 1's `scipy.linalg`):

``` python
M = np.diag([m, m])
K = np.array([[2 * k, -k],
              [-k, k]])
omega2, modes = linalg.eigh(K, M)
print(np.sqrt(omega2) / (2 * np.pi))
# [0.97940481 2.56411507]
```

The simulation and the eigenvalues agree (within the resolution of the FFT).
The eigenvectors (`modes`) describe how the masses move in each mode: in phase
at the low frequency, in opposition at the high one. This is how vibrations of
molecules, buildings or crystals are analysed.

### ⋆ Stiff equations

Some systems mix very fast and very slow processes (chemical kinetics with
fast and slow reactions, circuits...). For these **stiff** equations, the
default method needs tiny steps and becomes very slow; implicit methods such
as `method="Radau"`, `"BDF"` or `"LSODA"` (which switches automatically) are
made for them. If `solve_ivp` takes forever, try one of them.

### Exercises

**6.1** Remove the damping (c = 0): the energy should then be exactly
conserved. Solve the equation with the default tolerances of `solve_ivp`,
then with `rtol=1e-8, atol=1e-10`, and compute the relative variation of the
energy `(E.max() - E.min()) / E[0]` in both cases.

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
is only approximate. Checking a conserved quantity is an excellent test of a
numerical solution. (`**options` passes a dictionary as named arguments.)
</details>

**6.2** With Euler's method, how small must `dt` be for the explicit version
to give a final position within 0.1 mm of the true one (0.13 mm)? Try
`dt = 0.001` and `0.0001`. What does it cost?

<details><summary>Answer</summary>

``` python
for dt in [0.01, 0.001, 0.0001]:
    print(dt, euler(dt=dt, semi_implicit=False)[0])
# 0.01 19.0...
# 0.001 0.00043...
# 0.0001 0.000148...
```

With `dt = 0.001`, the explosion disappears but the position is still 3 times
too large (0.43 mm instead of 0.13); only `dt = 0.0001` (240 000 steps) gets
within 0.02 mm. The explicit method needs a much smaller step to stay close to
the truth, i.e. 100 times more computations (and a Python loop: see the next lesson).
Good methods (semi-implicit for oscillators, or `solve_ivp` with error
control) are cheaper than brute force.
</details>

**6.3** Divide the damping by 4 (`c / 4`) and recompute the amplitude at
resonance. How does it change? The ratio "amplitude at resonance / static
displacement" is called the **quality factor** Q = m ω0 / c.

<details><summary>Answer</summary>

``` python
def driven_low(t, state, omega):
    x, v = state
    return [v, (F0 * np.cos(omega * t) - k * x - c / 4 * v) / m]

sol = integrate.solve_ivp(driven_low, (0, 200), [0, 0], args=(omega0,),
                          t_eval=np.linspace(150, 200, 5001), rtol=1e-8, atol=1e-10)
print(np.abs(sol.y[0]).max() / (F0 / k), m * omega0 / (c / 4))
```

Four times less damping, four times higher resonance (Q ≈ 80 instead of 20).
Note the longer simulation: with less damping, the motion takes longer to
settle (the transient decays as `e^(−γt)`).
</details>

**6.4** In the coupled system, release both masses in the shape of the first
mode: `x1 = 0.05 × modes[0, 0] / modes[1, 0]`, `x2 = 0.05`. What happens?

<details><summary>Answer</summary>

``` python
x1_0 = 0.05 * modes[0, 0] / modes[1, 0]
sol = integrate.solve_ivp(coupled, (0, 20), [x1_0, 0.05, 0, 0],
                          t_eval=np.arange(0, 20, 1 / fs), rtol=1e-8, atol=1e-10)
plt.plot(sol.t, sol.y[0], label="upper")
plt.plot(sol.t, sol.y[1], label="lower")
plt.legend()
plt.show()
```

Both masses oscillate in phase at a **single** frequency (0.98 Hz), with a
constant ratio of amplitudes: a normal mode is a motion where all the parts
move together, at one frequency. Any motion is a combination of the modes.
</details>

**6.5** ⋆ Real springs are not perfectly linear: for large extensions, the
restoring force becomes `−k x − β x³`. Simulate a release from 5 cm with
β = 0 and β = 10⁵ N/m³, and compare the periods, using an event to detect the
lowest points.

<details><summary>Answer</summary>

``` python
def nonlinear(t, state, beta):
    x, v = state
    return [v, -(c * v + k * x + beta * x**3) / m]

def lowest(t, state, beta):        # with args, events receive them too
    return state[1]

lowest.direction = 1

for beta in [0, 1e5]:
    sol = integrate.solve_ivp(nonlinear, (0, 10), [0.05, 0], args=(beta,),
                              events=lowest, rtol=1e-8, atol=1e-10)
    print(beta, np.diff(sol.t_events[0][:3]).mean().round(3))
```

The period depends on the amplitude for a non-linear spring (here, the `β x³`
term stiffens it a lot: the first periods are about 3 times shorter, 0.205 s,
then 0.212, 0.219, 0.226 s... growing as the oscillation fades), which has no
simple formula. A numerical solution doesn't care. Note that when
`args` is given, the event functions receive the extra arguments too.
</details>



Act 7. Integrals, and equations from data
-------------------------------------------------------------------------------

### Where did the energy go?

At the start, the spring stores the energy `E = ½ k x²`. The friction
dissipates the power `c v²`: the energy lost is the **integral** of this power
over time. `integrate.quad` computes integrals of a function;
`dense_output=True` (Act 6) made `solution.sol(t)` a function giving the
state at any time:

``` python
x_sim, v_sim = solution.y
energy = 0.5 * k * x_sim**2 + 0.5 * m * v_sim**2
lost = energy[0] - energy[-1]
dissipated, error = integrate.quad(lambda s: c * solution.sol(s)[1]**2,
                                   0, t_reg[-1], limit=500)
print(lost, dissipated)
# 0.0247... 0.0247...
```

The energy lost by the spring is exactly the energy dissipated by friction:
the simulation respects energy conservation, a good check of its correctness.
For sampled data (no function), `integrate.trapezoid(c * v_sim**2, t_reg)`
gives the same result.

### Can we find the equation from the data?

So far, physics gave us the equation, and the data its parameters. Can the
data tell us the equation itself? If `m x'' = −k x − c x'`, then the
acceleration is a **linear combination** of the position and the velocity.
Let's compute both derivatives from the measured signal, and look for the
best combination with least squares, as in Act 1:

``` python
b3, a3 = signal.butter(4, 3, fs=fs)                # derivatives amplify noise:
x_smooth = signal.filtfilt(b3, a3, x_reg) / 100    # filter more, and use metres
velocity = np.gradient(x_smooth, 1 / fs)
acceleration = np.gradient(velocity, 1 / fs)

inner = slice(50, -50)                             # avoid the edges of the filter
A_data = np.column_stack([x_smooth[inner], velocity[inner]])
coefficients, *_ = linalg.lstsq(A_data, acceleration[inner])
print(coefficients)
# [-98.85... -0.44...]
print(-coefficients[0] * m, -coefficients[1] * m)        # k and c
# 19.77... 0.088...
```

`np.gradient` computes derivatives by finite differences. The data alone give
`x'' ≈ −98.8 x − 0.44 x'`, i.e. k ≈ 19.8 N/m and c ≈ 0.09 kg/s: the equation
of Newton, with parameters close to those of Act 5. This idea, finding the
equation of a system from its data, is at the heart of modern data-driven
methods (e.g. *sparse identification of non-linear dynamics*). Its weak point
is visible here: derivatives amplify noise, which biases the estimates a
little.

### Exercises

**7.1** In the data-driven estimation, filter at 5 Hz instead of 3 Hz. How do
k and c change? Why?

<details><summary>Answer</summary>

With a cut-off at 5 Hz, k ≈ 21.3 N/m instead of 19.8: more noise remains, and
the second derivative amplifies it (the derivative of a noise at frequency f
is multiplied by 2πf, the second derivative by (2πf)²). Estimating derivatives
from noisy data is delicate: filtering, or fitting a smooth function first,
is essential.
</details>

**7.2** *Fitting a simulation.* Instead of computing c from the fit of Act 5,
find the value of c for which the **simulation** best matches the filtered
experiment: write a function `error(c)` returning the mean squared difference
between the simulation and `x_filt`, and minimize it with
`optimize.minimize_scalar` between 0.01 and 0.5.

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
print(result.x)
# 0.1013...
```

c ≈ 0.10 kg/s, consistent with Act 5. This approach, fitting the parameters of
a **simulation**, works for any model, even without an exact solution. But
each evaluation of `error` runs a full simulation: when such loops become
slow, it's time for the next lesson.
</details>



Epilogue
-------------------------------------------------------------------------------

The secret values of the spring were k = 20 N/m and c = 0.1 kg/s, and we found
k = 20.00 ± 0.02 N/m and c = 0.099 kg/s. Along the way, we used most of
SciPy:

Module | What for | In this story
-------|----------|--------------
`scipy.linalg` | linear algebra | least squares calibration, equation from data
`scipy.ndimage` | images | locating the mass in a frame
`scipy.interpolate` | interpolation | resampling irregular times
`scipy.fft` | Fourier transforms | frequency of the oscillation
`scipy.signal` | signal processing | filtering, finding peaks
`scipy.optimize` | fits, roots, minima | damping, frequency, best simulation
`scipy.integrate` | integrals, ODEs | model of the spring, events, resonance, coupled masses, energy

And a method that applies to any data: **look** at the data, choose the
simplest model that describes them, fit it, give **uncertainties**, check the
**residuals**, and confront independent measurements.

Other modules worth knowing: `scipy.stats` (distributions and statistical
tests), `scipy.spatial` (distances, nearest neighbours...), `scipy.sparse`
(huge matrices with mostly zeros), `scipy.special` (special functions),
`scipy.io` (MATLAB `.mat` files).

**Next lesson**: the lab now designs a whole production of springs, and wants
to simulate thousands of them. Our loops will need to become much faster.



Resources
-------------------------------------------------------------------------------

* [**SciPy User Guide**](https://docs.scipy.org/doc/scipy/tutorial/index.html):
  one tutorial per sub-module.
* [**Scientific Python Lectures: SciPy**](https://lectures.scientific-python.org/intro/scipy/index.html),
  a tour of the main modules, with exercises.
* [**NumPy for MATLAB users**](https://numpy.org/doc/stable/user/numpy-for-matlab-users.html).
* [**Mathematical optimization**](https://lectures.scientific-python.org/advanced/mathematical_optimization/index.html)
  in the Scientific Python Lectures.
* [**Data reduction and error analysis for the physical sciences**](https://www.mheducation.com/highered/product/data-reduction-error-analysis-physical-sciences-bevington-robinson/M9780072472271.html),
  P. Bevington and D. K. Robinson: the classic book on fits and
  uncertainties.
* [**SciPy 1.0: fundamental algorithms for scientific computing in Python**](https://www.nature.com/articles/s41592-019-0686-2),
  P. Virtanen et al., Nature Methods, 2020.


<!----------------------------- External links ------------------------------->
[SciPy]: https://scipy.org
<!---------------------------------------------------------------------------->

<br/><br/>
---

Copyright © 2026 [Pascal Helson](https://sites.google.com/view/page-pers-phelson) •
Released under a [CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.

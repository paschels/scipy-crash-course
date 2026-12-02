# Project: from MATLAB to Python, correcting the drift of a microscope
**Pascal Helson** - [pascal.helson@u-bordeaux.fr](mailto:pascal.helson@u-bordeaux.fr)  
A project of the scientific Python crash course, advanced part.  
This work is licensed under [Creative Commons Attribution 4.0 International
License](http://creativecommons.org/licenses/by/4.0/).


Objectives
-------------------------------------------------------------------------------

During a time-lapse acquisition, the stage of a microscope slowly drifts: the
sample moves in the images, and measurements made on the stack are blurred.
In this project, aimed in particular at MATLAB users, you will **measure and
correct this drift**, combining image processing and optimization:

* translating MATLAB habits into Python (see the table below);
* finding the shift between two images with the **Fourier transform**
  (phase correlation);
* refining it to a fraction of a pixel by **optimization**;
* correcting a whole stack, checking the result, and testing the code.

**Prerequisites**: the lesson on SciPy (9). **Duration**: about 2 h.


From MATLAB to Python
-------------------------------------------------------------------------------

Most MATLAB functions have a direct equivalent in numpy or SciPy. The most
useful ones for this project:

MATLAB | Python | Note
-------|--------|-----
`A(1, 1)`, `A(end, :)` | `A[0, 0]`, `A[-1, :]` | indices start at **0**
`A(2:5)` | `A[1:5]` | the end of a slice is **excluded**
`B = A` | `B = A.copy()` | `B = A` doesn't copy in Python
`A .* B`, `A * B` | `A * B`, `A @ B` | `*` is element-wise in numpy
`size(A)`, `numel(A)` | `A.shape`, `A.size` |
`zeros(m, n)`, `linspace` | `np.zeros((m, n))`, `np.linspace` | sizes as a tuple
`fft2`, `ifft2` | `scipy.fft.fft2`, `ifft2` |
`imgaussfilt(A, s)` | `ndimage.gaussian_filter(A, s)` |
`imtranslate(A, [dx dy])` | `ndimage.shift(A, (dy, dx))` | order: **(rows, columns)**
`[m, i] = max(A(:))`, `ind2sub` | `A.argmax()`, `np.unravel_index` |
`fminsearch(f, x0)` | `optimize.minimize(f, x0, method="Nelder-Mead")` | same algorithm
`imshow(A, [])` | `plt.imshow(A, cmap="gray")` |
`load`/`save` of `.mat` | `scipy.io.loadmat`, `savemat` | to exchange data

The [NumPy for MATLAB users](https://numpy.org/doc/stable/user/numpy-for-matlab-users.html)
page gives the complete correspondence.


Before you start
-------------------------------------------------------------------------------

Save this script as `generate_stack.py` and run it. It creates a stack of 30
images of fluorescent objects, with a slow drift and noise, and saves the
true drift (to check our result at the end, which is never possible with real
data!).

``` python
"""Generate a fake time-lapse microscopy stack with a slow stage drift."""

import numpy as np
from scipy import ndimage

rng = np.random.default_rng(seed=5)
size = 256
y, x = np.mgrid[0:size, 0:size]
sample = np.zeros((size, size))
for _ in range(60):                                   # bright objects of various sizes
    cy, cx = rng.uniform(20, size - 20, 2)
    r = rng.uniform(2, 8)
    sample += rng.uniform(0.5, 1) * np.exp(-((x - cx)**2 + (y - cy)**2) / (2 * r**2))

n_frames = 30
t = np.arange(n_frames)
drift = np.column_stack([0.35 * t + 2 * np.sin(t / 5),      # rows (pixels)
                         -0.5 * t + 0.02 * t**2])           # columns (pixels)
stack = np.empty((n_frames, size, size), dtype=np.float32)
for i, (dy, dx) in enumerate(drift):
    frame = ndimage.shift(sample, (dy, dx), order=3, mode="constant")
    stack[i] = frame + rng.normal(0, 0.05, frame.shape)
np.save("stack.npy", stack)
np.save("true_drift.npy", drift)                      # to check the result at the end
print("Written stack.npy:", stack.shape)
```

> **Copying the examples**: results are shown as comments. A notebook cell
> only displays the value of its last line.

``` python
import matplotlib.pyplot as plt
import numpy as np
from scipy import ndimage

stack = np.load("stack.npy").astype(float)
stack.shape
# (30, 256, 256)

fig, axes = plt.subplots(1, 2, figsize=(10, 5))
axes[0].imshow(stack[0], cmap="gray")
axes[0].set_title("frame 0")
axes[1].imshow(stack[-1], cmap="gray")
axes[1].set_title("frame 29")
```

The objects have visibly moved between the first and the last frame.


Step 1: the shift by phase correlation
-------------------------------------------------------------------------------

Create the module `registration.py`:

``` python
"""Measure and correct the drift of an image stack."""

import numpy as np
from scipy import fft, ndimage, optimize


def shift_by_correlation(reference, image):
    """Integer shift (rows, columns) to apply to `image` to align it on `reference`.

    Uses the phase correlation: the inverse Fourier transform of the
    normalised cross-power spectrum has a sharp peak at the shift.
    """
    F_ref = fft.fft2(reference)
    F_img = fft.fft2(image)
    cross = F_ref * np.conj(F_img)
    correlation = np.abs(fft.ifft2(cross / (np.abs(cross) + 1e-12)))
    peak = np.unravel_index(correlation.argmax(), correlation.shape)
    # shifts larger than half the image are negative shifts (periodicity)
    return np.array([p if p <= n // 2 else p - n for p, n in zip(peak, correlation.shape)],
                    dtype=float)


def mismatch(shift, reference, image, margin=30):
    """Mean squared difference between the reference and the shifted image."""
    moved = ndimage.shift(image, shift, order=1, mode="nearest")
    diff = (moved - reference)[margin:-margin, margin:-margin]   # ignore the borders
    return np.mean(diff ** 2)


def register(reference, image, smoothing=1.0):
    """Sub-pixel shift to apply to `image` to align it on `reference`.

    The integer shift given by the phase correlation is refined by minimizing
    the mismatch between the two images, smoothed to reduce the noise.
    """
    start = shift_by_correlation(reference, image)
    ref = ndimage.gaussian_filter(reference, smoothing)
    img = ndimage.gaussian_filter(image, smoothing)
    simplex = [start, start + [1, 0], start + [0, 1]]    # first steps of 1 pixel
    result = optimize.minimize(mismatch, start, args=(ref, img), method="Nelder-Mead",
                               options={"xatol": 0.005, "initial_simplex": simplex})
    return result.x


def correct_drift(stack):
    """Register every frame on the first one; return the shifts and the aligned stack."""
    shifts = np.array([register(stack[0], frame) for frame in stack])
    aligned = np.array([ndimage.shift(frame, s, order=1, mode="nearest")
                        for frame, s in zip(stack, shifts)])
    return shifts, aligned
```

The idea of `shift_by_correlation`: a shift in an image is a **phase change**
in its Fourier transform. Dividing the cross-power spectrum by its modulus
keeps only this phase; its inverse transform is then a sharp peak, located at
the shift. It is fast (a few FFTs), and robust to noise and to changes of
brightness, but gives only whole pixels.

``` python
from registration import shift_by_correlation

true = np.load("true_drift.npy")
shift_by_correlation(stack[0], stack[10])
# array([-5.,  3.])
-(true[10] - true[0])                     # the shift needed, for comparison
# array([-5.319,  3.   ])               (rounded)
```

The shift is given in the convention of `ndimage.shift`: what to apply to
frame 10 to put it back on frame 0. It is right within one pixel.


Step 2: sub-pixel precision by optimization
-------------------------------------------------------------------------------

To go further, `register` looks for the shift that makes the shifted image
as close as possible to the reference: it **minimizes** the mean squared
difference (`mismatch`) with `optimize.minimize`, starting from the integer
shift. Nelder–Mead is the algorithm of MATLAB's `fminsearch`; it needs no
derivative. Two details matter:

* the first steps of the search (`initial_simplex`) are of one pixel: by
  default, Nelder–Mead starts with tiny steps around the starting point,
  and may get stuck;
* both images are **smoothed** first (see exercise 1 for why).

``` python
from registration import register

register(stack[0], stack[10]).round(3)
# array([-5.333,  3.06 ])
```

Within 0.06 pixel of the true shift.


Step 3: correcting the stack
-------------------------------------------------------------------------------

`correct_drift` registers every frame on the first one, and shifts it back:

``` python
from registration import correct_drift

shifts, aligned = correct_drift(stack)     # about 1.5 s
np.abs(shifts + (true - true[0])).max()    # largest error, in pixels
# 0.06

fig, ax = plt.subplots()
ax.plot(-shifts[:, 1], -shifts[:, 0], "o-")
ax.set_xlabel("drift in x (pixels)")
ax.set_ylabel("drift in y (pixels)")
ax.set_title("Measured drift")
```

How do we check the correction on real data, without knowing the true drift?
The standard deviation over time of each pixel: a static scene gives only
noise; a drifting one, large variations at the edges of the objects.

``` python
inner = (slice(None), slice(30, -30), slice(30, -30))       # ignore the borders
stack[inner].std(axis=0).mean(), aligned[inner].std(axis=0).mean()
# (0.0775..., 0.0316...)

fig, axes = plt.subplots(1, 2, figsize=(10, 5))
axes[0].imshow(stack.std(axis=0), cmap="magma")
axes[0].set_title("std over time, before")
axes[1].imshow(aligned.std(axis=0), cmap="magma")
axes[1].set_title("after")
```

After correction, the variations drop to the level of the noise (0.05 × √2
for the difference of two noisy images, roughly): the objects no longer move.


Step 4: tests
-------------------------------------------------------------------------------

Create `test_registration.py`. The images are built by hand, with a known
shift:

``` python
"""Tests for registration.py."""

import numpy as np
import pytest
from scipy import ndimage

from registration import register, shift_by_correlation


def textured_image(seed=0, size=128):
    rng = np.random.default_rng(seed)
    return ndimage.gaussian_filter(rng.random((size, size)), 3)


def test_integer_shift_is_found_exactly():
    image = textured_image()
    moved = np.roll(image, (5, -7), axis=(0, 1))
    assert shift_by_correlation(image, moved).tolist() == [-5, 7]


def test_subpixel_shift():
    image = textured_image()
    moved = ndimage.shift(image, (2.4, -1.3), order=3, mode="nearest")
    assert register(image, moved) == pytest.approx([-2.4, 1.3], abs=0.05)
```

``` bash
(sci) $ pytest
...
test_registration.py ..                                                  [100%]
```

`np.roll` shifts an array by whole pixels, periodically: the phase
correlation must find it exactly.


Going further
-------------------------------------------------------------------------------

**1.** Register the stack **without** smoothing (`register(stack[0], frame,
smoothing=0)`). Compute the largest error. Why is it worse, although the
optimizer did its job?

<details><summary>Answer</summary>

``` python
no_smoothing = np.array([register(stack[0], frame, smoothing=0) for frame in stack])
np.abs(no_smoothing + (true - true[0])).max()
# 0.587   (about 10 times worse)
```

Shifting an image by a fraction of a pixel **interpolates** it, which averages
neighbouring pixels and thus **reduces its noise**. The mean squared
difference is then artificially smaller at half-pixel shifts: the optimizer
finds the true minimum of a **biased** criterion. Smoothing both images
first makes their noise similar whatever the shift. A lesson that goes beyond
images: check that what you minimize really measures what you want.
</details>

**2.** In `mismatch`, replace the linear interpolation (`order=1`) by a cubic
one (`order=3`). Compare the precision and the computation time.

<details><summary>Answer</summary>

The largest error drops from 0.06 to 0.03 pixel, but the correction takes
about 3 to 4 times longer (cubic interpolation is more expensive, and is
computed at every step of the optimization). A classic trade-off between
precision and speed: choose according to what your measurements need.
</details>

**3.** The phase correlation can itself give sub-pixel shifts, if the
correlation is computed on a finer grid. The function
`skimage.registration.phase_cross_correlation` of scikit-image does it, with
`upsample_factor=100`. Install scikit-image (`conda install scikit-image`)
and compare its results and its speed with `register`.

<details><summary>Answer</summary>

``` python
from skimage.registration import phase_cross_correlation

shift, error, phasediff = phase_cross_correlation(stack[0], stack[10],
                                                  upsample_factor=100)
shift
# array([-5.1,  2.7])
```

Much faster (about 10 ms instead of 50 ms per frame), but less precise here:
an error of about 0.3 pixel, against 0.06 for `register`, which uses all the
pixels of the smoothed images. Test before choosing: on your images, with
your noise, the best method may differ. Our version is also useful to
understand the principle and to customize the criterion (register only a
region, include a rotation...).
</details>

**4.** Your data are in a multi-page TIFF file, acquired with MATLAB or a
microscope software. How do you read it, and save the corrected stack?

<details><summary>Answer</summary>

``` python
import tifffile                      # conda install tifffile

stack = tifffile.imread("acquisition.tif").astype(float)   # shape (frames, rows, columns)
shifts, aligned = correct_drift(stack)
tifffile.imwrite("acquisition_corrected.tif", aligned.astype(np.float32))
```

For MATLAB `.mat` files, `scipy.io.loadmat("file.mat")` returns a dictionary
of arrays (and `scipy.io.savemat` writes one).
</details>


Resources
-------------------------------------------------------------------------------

* [**NumPy for MATLAB users**](https://numpy.org/doc/stable/user/numpy-for-matlab-users.html):
  the complete correspondence table.
* [**Image processing with SciPy**](https://lectures.scientific-python.org/advanced/image_processing/index.html)
  in the Scientific Python Lectures.
* [**scikit-image**](https://scikit-image.org/docs/stable/auto_examples/index.html):
  gallery of examples, including registration.
* [**Mathematical optimization**](https://lectures.scientific-python.org/advanced/mathematical_optimization/index.html)
  in the Scientific Python Lectures: choosing an algorithm.

<br/><br/>
---

Copyright © 2026 [Pascal Helson](https://sites.google.com/view/page-pers-phelson) •
Released under a [CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.

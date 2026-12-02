# Project: gamma-ray spectroscopy, from counts to isotopes
**Pascal Helson** - [pascal.helson@u-bordeaux.fr](mailto:pascal.helson@u-bordeaux.fr)  
A project of the scientific Python crash course, advanced part.  
This work is licensed under [Creative Commons Attribution 4.0 International
License](http://creativecommons.org/licenses/by/4.0/).


Objectives
-------------------------------------------------------------------------------

A scintillation detector records gamma rays: each photon gives a pulse whose
height, converted into a **channel**, is proportional to its energy. The
histogram of channels is the **spectrum**. In this project, you will analyse
spectra as in a nuclear physics lab:

* finding and fitting the **photopeaks**, with Poisson uncertainties;
* **calibrating** the detector in energy with known sources;
* **identifying** an unknown source from its peaks;
* measuring a **half-life** from a decay curve;
* estimating a detection efficiency by **Monte Carlo** simulation, fast.

**Prerequisites**: the lessons on SciPy (9) and performance (10).
**Duration**: about 2 h.


Before you start
-------------------------------------------------------------------------------

Save this script as `generate_spectra.py` and run it. It simulates the
spectrum of a calibration source (Cs-137 and Co-60), the spectrum of an
unknown source, and the decay of a short-lived source. The true calibration
of the detector and the identity of the sources are hidden inside.

``` python
"""Generate fake gamma-ray spectra measured with a scintillation detector."""

import numpy as np

rng = np.random.default_rng(seed=60)
gain, offset = 0.732, 12.0               # true calibration: E = gain * channel + offset
n_channels = 2048


def measure(lines, n_events, background=20000):
    """Simulate a spectrum: photopeaks, Compton continuum and background."""
    energies = []
    for energy, intensity in lines:
        n = int(n_events * intensity)
        n_photo = int(0.3 * n)                              # full energy absorbed
        energies.append(np.full(n_photo, energy))
        compton_edge = energy * (1 - 1 / (1 + 2 * energy / 511))
        energies.append(rng.uniform(0, compton_edge, n - n_photo))   # Compton
    energies.append(rng.exponential(150, background))      # room background
    energies = np.concatenate(energies)
    resolution = 0.03 * np.sqrt(662 / np.maximum(energies, 1)) / 2.355   # FWHM 3 % at 662 keV
    measured = energies * (1 + resolution * rng.standard_normal(energies.size))
    channels = (measured - offset) / gain
    counts, _ = np.histogram(channels, bins=n_channels, range=(0, n_channels))
    return counts


calibration = measure([(661.7, 1.0), (1173.2, 0.5), (1332.5, 0.5)], 200_000)
unknown = measure([(511.0, 1.0), (1274.5, 0.5)], 150_000)
np.savetxt("calibration_spectrum.txt", calibration, fmt="%d", header="Cs-137 + Co-60, counts per channel")
np.savetxt("unknown_spectrum.txt", unknown, fmt="%d", header="unknown source, counts per channel")

# Decay of a short-lived source: counts in successive 10-minute intervals
t = np.arange(0, 600, 10) + 5                              # minutes
expected = 5000 * np.exp(-np.log(2) * t / 109.8) + 40       # half-life 109.8 min, background
np.savetxt("decay.csv", np.column_stack([t, rng.poisson(expected)]), fmt="%d",
           delimiter=",", header="time_min,counts", comments="")
print("Written calibration_spectrum.txt, unknown_spectrum.txt and decay.csv")
```

> **Copying the examples**: results are shown as comments. A notebook cell
> only displays the value of its last line.

The module `gamma.py` grows during the project. So that the notebook sees the
new functions without restarting the kernel, run this first:

``` python
%load_ext autoreload
%autoreload 2
```


Step 1: look at the spectra
-------------------------------------------------------------------------------

``` python
import matplotlib.pyplot as plt
import numpy as np
from scipy import optimize

calibration = np.loadtxt("calibration_spectrum.txt")
unknown = np.loadtxt("unknown_spectrum.txt")
channels = np.arange(calibration.size)

plt.semilogy(channels, calibration, label="Cs-137 + Co-60")
plt.semilogy(channels, unknown, label="unknown")
plt.xlabel("Channel")
plt.ylabel("Counts")
plt.legend()
```

The logarithmic scale shows everything: the narrow **photopeaks** (the photon
gave all its energy to the detector), the **Compton continuum** below each
peak (only part of the energy), and the background at low energy. Only the
photopeaks tell the energy of the photons.


Step 2: find and fit the peaks
-------------------------------------------------------------------------------

Create the module `gamma.py`:

``` python
"""Analysis of gamma-ray spectra: peaks, energy calibration, half-life."""

import numpy as np
from scipy import optimize, signal


def peak_model(x, area, center, sigma, a, b):
    """A Gaussian peak on a linear background."""
    gauss = area / (sigma * np.sqrt(2 * np.pi)) * np.exp(-0.5 * ((x - center) / sigma) ** 2)
    return gauss + a + b * (x - center)


def find_peaks(counts, prominence=200, width=3):
    """Return the channels of the prominent peaks of a (smoothed) spectrum."""
    smooth = np.convolve(counts, np.ones(5) / 5, mode="same")
    peaks, _ = signal.find_peaks(smooth, prominence=prominence, width=width)
    return peaks


def fit_peak(counts, guess, half_width=40):
    """Fit one peak around a guessed channel.

    The uncertainty of each bin is the square root of its number of counts
    (Poisson statistics).

    Returns
    -------
    dict
        center, sigma, area of the peak, and the uncertainty of the center.
    """
    x = np.arange(guess - half_width, guess + half_width + 1)
    y = counts[x]
    p0 = [y.sum() - y.min() * x.size, guess, half_width / 4, y.min(), 0.0]
    params, covariance = optimize.curve_fit(peak_model, x, y, p0=p0,
                                            sigma=np.sqrt(np.maximum(y, 1)),
                                            absolute_sigma=True)
    return {"center": params[1], "center_err": np.sqrt(covariance[1, 1]),
            "sigma": abs(params[2]), "area": params[0]}


def calibrate(channels, energies):
    """Linear energy calibration: return gain and offset of E = gain * channel + offset."""
    gain, offset = np.polyfit(channels, energies, 1)
    return gain, offset


def decay(t, n0, half_life, background):
    """Counts of a radioactive source with a constant background."""
    return n0 * np.exp(-np.log(2) * t / half_life) + background
```

* `find_peaks` smooths the spectrum (a moving average of 5 channels) and
  keeps the peaks that stand out from their surroundings (`prominence`) and are
  wide enough (`width`) to be real peaks, not noise;
* `fit_peak` fits a Gaussian on a linear background around each peak. The
  number of counts in a bin follows a **Poisson** law: its uncertainty is its
  square root. `sigma=` gives these uncertainties to `curve_fit`, so that the
  uncertainties of the parameters are correct (`absolute_sigma=True`).

``` python
from gamma import find_peaks, fit_peak

peaks = find_peaks(calibration)
peaks
# array([ 887, 1586, 1805])
fits = [fit_peak(calibration, channel) for channel in peaks]
for fit in fits:
    print(f"center {fit['center']:.2f} ± {fit['center_err']:.2f}, "
          f"sigma {fit['sigma']:.1f}, area {fit['area']:.0f}")
# center 887.02 ± 0.06, sigma 11.5, area 59785
# center 1585.94 ± 0.13, sigma 15.4, area 30004
# center 1803.79 ± 0.15, sigma 15.9, area 28916
```

The position of each peak is known within a fraction of a channel, even
though the peaks are 12 to 16 channels wide: a fit uses all the counts of the
peak.


Step 3: energy calibration
-------------------------------------------------------------------------------

The three peaks are the lines of Cs-137 (661.7 keV) and Co-60 (1173.2 and
1332.5 keV). A straight line through the (channel, energy) points gives the
calibration:

``` python
from gamma import calibrate

centers = np.array([fit["center"] for fit in fits])
energies = np.array([661.7, 1173.2, 1332.5])
gain, offset = calibrate(centers, energies)
gain, offset
# (0.73173..., 12.65...)
gain * centers + offset - energies          # residuals (keV)
# array([ 0.02, -0.06,  0.05])
```

Residuals below 0.1 keV: the detector is linear. Always check the
residuals of a calibration.


Step 4: what is the unknown source?
-------------------------------------------------------------------------------

``` python
for channel in find_peaks(unknown):
    fit = fit_peak(unknown, channel)
    energy = gain * fit["center"] + offset
    fwhm = 2.355 * fit["sigma"] * gain          # resolution, in keV
    print(f"{energy:.1f} ± {gain * fit['center_err']:.2f} keV, FWHM {fwhm:.1f} keV")
# 511.1 ± 0.04 keV, FWHM 17.5 keV
# 1274.3 ± 0.12 keV, FWHM 27.9 keV
```

511 keV is the energy of the photons emitted by the annihilation of a
positron; together with a line at 1274.5 keV, this is the signature of
**sodium-22**, a positron emitter. (Check it in a table of gamma lines, such as
the one of the [Laboratoire National Henri Becquerel](http://www.lnhb.fr/nuclear-data/nuclear-data-table/).)


Step 5: a half-life
-------------------------------------------------------------------------------

A short-lived source was counted in successive 10-minute intervals. The
counts decrease exponentially, above a constant background:

``` python
from gamma import decay

t, counts = np.loadtxt("decay.csv", delimiter=",", skiprows=1, unpack=True)
params, covariance = optimize.curve_fit(decay, t, counts, p0=[counts[0], 100, counts[-1]],
                                        sigma=np.sqrt(counts), absolute_sigma=True)
errors = np.sqrt(np.diag(covariance))
print(f"half-life = {params[1]:.1f} ± {errors[1]:.1f} min")
# half-life = 110.5 ± 1.0 min

residuals = (counts - decay(t, *params)) / np.sqrt(counts)
(residuals ** 2).sum() / (t.size - 3)        # reduced chi-square
# 0.77...
```

A half-life of 110 minutes: **fluorine-18** (109.8 min), the isotope of PET
imaging, itself a positron emitter. The **reduced chi-square** close to 1
says that the model describes the data within their Poisson uncertainties: a
value much larger would reveal a bad model, much smaller, overestimated
errors.


Step 6: detection efficiency by Monte Carlo
-------------------------------------------------------------------------------

Which fraction of the photons emitted by a point source reaches the detector?
For a source on the axis of a detector of radius R at a distance d, the
answer is known: `(1 - d / sqrt(d² + R²)) / 2`. But for real geometries
(off-axis sources, shields, several detectors), it is computed by **Monte
Carlo**: draw random directions, and count those that hit. Add to `gamma.py`:

``` python
def geometric_efficiency(n_photons, distance, radius, rng):
    """Monte Carlo estimate of the fraction of photons hitting the detector.

    Photons are emitted isotropically from a point source on the axis of a
    detector whose circular face (of given radius) is at a given distance.
    """
    cos_theta = rng.uniform(-1, 1, n_photons)          # isotropic directions
    forward = cos_theta > 0
    tan_theta = np.sqrt(1 - cos_theta[forward] ** 2) / cos_theta[forward]
    hits = distance * tan_theta <= radius              # crosses the face plane inside
    return hits.sum() / n_photons
```

Isotropic directions have a cosine uniformly distributed between −1 and 1.
A photon going forward hits the plane of the detector at the distance
`d tan θ` from the axis: it is detected if this is less than R. All the
photons are processed at once, without loop:

``` python
from gamma import geometric_efficiency

rng = np.random.default_rng(0)
d, R = 10.0, 3.8                                   # cm
exact = 0.5 * (1 - d / np.sqrt(d**2 + R**2))
for n in [1_000, 100_000, 10_000_000]:
    estimate = geometric_efficiency(n, d, R, rng)
    print(f"{n:>10d}  {estimate:.5f}  error {abs(estimate - exact):.5f}"
          f"  expected ~{np.sqrt(exact * (1 - exact) / n):.5f}")
#       1000  0.03400  error 0.00139  expected ~0.00562
#     100000  0.03227  error 0.00034  expected ~0.00056
#   10000000  0.03251  error 0.00010  expected ~0.00006
```

The error of a Monte Carlo estimate decreases as **1/√N**: 100 times more
photons for 10 times more precision. Hence the need for speed: the vectorized
version processes a million photons in about 15 ms.


Step 7: tests
-------------------------------------------------------------------------------

Create `test_gamma.py`, with cases where the answer is exact:

``` python
"""Tests for gamma.py."""

import numpy as np
import pytest

from gamma import calibrate, decay, fit_peak, geometric_efficiency, peak_model


def test_fit_peak_on_a_perfect_peak():
    x = np.arange(400)
    counts = peak_model(x, area=5000, center=200.3, sigma=8, a=50, b=0)
    fit = fit_peak(counts, 200)
    assert fit["center"] == pytest.approx(200.3, abs=0.01)
    assert fit["sigma"] == pytest.approx(8, rel=0.01)


def test_calibration_of_exact_points():
    gain, offset = calibrate(np.array([100, 500, 900]), np.array([60, 260, 460]))
    assert gain == pytest.approx(0.5)
    assert offset == pytest.approx(10)


def test_decay_halves_after_one_half_life():
    assert decay(109.8, 1000, 109.8, 0) == pytest.approx(500)


def test_monte_carlo_efficiency():
    rng = np.random.default_rng(1)
    d, R = 10.0, 3.8
    exact = 0.5 * (1 - d / np.sqrt(d**2 + R**2))
    n = 1_000_000
    estimate = geometric_efficiency(n, d, R, rng)
    assert abs(estimate - exact) < 4 * np.sqrt(exact * (1 - exact) / n)
```

``` bash
(sci) $ pytest
...
test_gamma.py ....                                                       [100%]
```


Going further
-------------------------------------------------------------------------------

**1.** Fit the decay **without** the uncertainties (no `sigma`). Compare the
half-life and its uncertainty. Which result should you report?

<details><summary>Answer</summary>

``` python
params_u, cov_u = optimize.curve_fit(decay, t, counts, p0=[counts[0], 100, counts[-1]])
params_u[1], np.sqrt(cov_u[1, 1])
# (111.67..., 0.95...)
```

Without weights, all the points count the same, although the first ones
(thousands of counts) are much more precise than the last ones (tens of
counts), and the uncertainties are estimated from the scatter rather than
from Poisson statistics. Report the weighted fit. (For very low counts, a
maximum likelihood fit with the Poisson law is even better.)
</details>

**2.** The resolution of the detector: plot the FWHM (in keV) of the 5 peaks
fitted in this project as a function of the energy. For a scintillator, the
relative resolution FWHM/E should decrease as `1/√E`. Is it the case?

<details><summary>Answer</summary>

``` python
all_fits = [(calibration, c) for c in find_peaks(calibration)] + \
           [(unknown, c) for c in find_peaks(unknown)]
E, fwhm = [], []
for spectrum, channel in all_fits:
    fit = fit_peak(spectrum, channel)
    E.append(gain * fit["center"] + offset)
    fwhm.append(2.355 * fit["sigma"] * gain)
E, fwhm = np.array(E), np.array(fwhm)
plt.loglog(E, fwhm / E, "o")
plt.loglog(E, 0.03 * np.sqrt(662 / E), "--", label="3 % × sqrt(662/E)")
plt.legend()
```

The points follow the `1/√E` law: the statistical fluctuations of the light
collected dominate the resolution. (It's the law used by the generator, with 3 %
at 662 keV, the resolution of a LaBr₃ crystal.)
</details>

**3.** Write the Monte Carlo of step 6 as a loop over photons (one photon at a
time, with `random.uniform`), then compile this loop with Numba. Compare the
three versions for a million photons.

<details><summary>Answer</summary>

``` python
import math
import random

from numba import njit


def efficiency_python(n, d, R):
    hits = 0
    for _ in range(n):
        c = random.uniform(-1, 1)
        if c > 0 and d * math.sqrt(1 - c * c) / c <= R:
            hits += 1
    return hits / n


@njit
def efficiency_numba(n, d, R):
    hits = 0
    for _ in range(n):
        c = np.random.uniform(-1, 1)
        if c > 0 and d * np.sqrt(1 - c * c) / c <= R:
            hits += 1
    return hits / n

efficiency_numba(10, d, R)                 # compile
%timeit efficiency_python(1_000_000, d, R)
# 150 ms   (approximately)
%timeit efficiency_numba(1_000_000, d, R)
# 18 ms    (approximately)
%timeit geometric_efficiency(1_000_000, d, R, rng)
# 15 ms    (approximately)
```

numpy and Numba are equivalent here, 10 times faster than Python. For a more
realistic simulation (photons interacting in the crystal, scattering...), each
photon follows a different path with many conditions: Numba is then the
natural choice. For serious detector simulations, physicists use dedicated
codes (Geant4, with its Python interfaces).
</details>


Resources
-------------------------------------------------------------------------------

* [**Nuclear data tables of the LNHB**](http://www.lnhb.fr/nuclear-data/nuclear-data-table/):
  gamma lines and half-lives of radionuclides.
* [**Fitting data with SciPy**](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.curve_fit.html),
  including weights and uncertainties.
* [**Scikit-HEP**](https://scikit-hep.org/): Python tools for particle and
  nuclear physics (histograms, fits, reading ROOT files...).
* The lessons [**SciPy**](09_scipy.md) and [**Performance**](10_performance.md)
  of this course.

<br/><br/>
---

Copyright © 2026 [Pascal Helson](https://sites.google.com/view/page-pers-phelson) •
Released under a [CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.

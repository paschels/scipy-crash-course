# Project: an enzyme screening in microfluidic droplets
**Pascal Helson** - [pascal.helson@u-bordeaux.fr](mailto:pascal.helson@u-bordeaux.fr)  
A project of the scientific Python crash course, advanced part.  
This work is licensed under [Creative Commons Attribution 4.0 International
License](http://creativecommons.org/licenses/by/4.0/).


Objectives
-------------------------------------------------------------------------------

In droplet microfluidics, thousands of enzyme variants are each encapsulated
in a droplet with a fluorogenic substrate: the more active the enzyme, the
brighter the droplet. The droplets flow in front of a detector, which records
a signal with one peak per droplet. In this project, you'll write the
analysis of such a screening:

* **detecting the droplets** in the detector signal and measuring their
  fluorescence (`scipy.signal`);
* **selecting the hits**, the variants much more active than the population,
  with robust statistics;
* **characterizing** the best variants: fitting the Michaelis–Menten law to
  their kinetics (`scipy.optimize`), with uncertainties;
* testing the analysis on synthetic signals where the answer is known.

**Prerequisites**: the lessons on SciPy (9) and pandas. **Duration**: about 2 h.


Before you start
-------------------------------------------------------------------------------

Create a folder for the project and start JupyterLab (or Spyder) from it, in
the `sci` environment. Then save this script as `generate_screening.py` and
run it (`%run generate_screening.py`): it creates the fake data of a
screening of 3000 droplets, and the kinetics of three variants.

``` python
"""Generate fake data of an enzyme screening in microfluidic droplets."""

import numpy as np
import pandas as pd

rng = np.random.default_rng(seed=7)

# 1. Detector signal: droplets passing in front of a fluorescence detector
fs = 10_000                                   # samples per second
n_droplets = 3000
times = np.cumsum(rng.uniform(0.008, 0.012, n_droplets))      # passage times (s)
activity = rng.lognormal(mean=0, sigma=0.35, size=n_droplets)  # most variants
hits = rng.choice(n_droplets, 15, replace=False)
activity[hits] *= rng.uniform(4, 8, hits.size)                 # a few improved ones
t = np.arange(0, times[-1] + 0.02, 1 / fs)
signal = rng.normal(0.05, 0.02, t.size)                        # background + noise
for t0, a in zip(times, activity):
    window = slice(int((t0 - 0.002) * fs), int((t0 + 0.002) * fs))
    signal[window] += a * np.exp(-((t[window] - t0) / 0.0006) ** 2)
np.save("detector_signal.npy", np.column_stack([t, signal]).astype(np.float32))

# 2. Kinetics of three selected variants, at several substrate concentrations
rows = []
for variant, vmax, km in [("WT", 1.0, 120.0), ("V17", 2.6, 90.0), ("V42", 1.9, 35.0)]:
    for s in [5, 10, 20, 50, 100, 200, 400, 800]:              # substrate (µM)
        for replicate in range(3):
            rate = vmax * s / (km + s) * rng.normal(1, 0.06)
            rows.append({"variant": variant, "substrate_uM": s,
                         "replicate": replicate + 1, "rate": round(rate, 4)})
pd.DataFrame(rows).to_csv("kinetics.csv", index=False)
print("Written detector_signal.npy and kinetics.csv")
```

With your real data, replace this script by the reading of your detector
files: the analysis does not depend on where the numbers come from.

> **Copying the examples**: results are shown as comments. A notebook cell
> only displays the value of its last line.


Step 1: detecting the droplets
-------------------------------------------------------------------------------

Load the signal and look at a short piece of it:

``` python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

data = np.load("detector_signal.npy")
t, values = data[:, 0].astype(float), data[:, 1].astype(float)
t.size, t[-1]
# (300535, 30.05...)

plt.plot(t, values)
plt.xlim(0, 0.2)
plt.xlabel("Time (s)")
plt.ylabel("Fluorescence (a.u.)")
```

Each peak is a droplet, about every 10 ms; the noise floor is around 0.05.
Create the module `screening.py`, with all the functions of the project:

``` python
"""Analysis of a droplet microfluidic enzyme screening."""

import numpy as np
import pandas as pd
from scipy import optimize, signal


def detect_droplets(t, values, threshold=0.3, min_distance=0.005):
    """Detect the droplets in a detector signal.

    Parameters
    ----------
    t, values : numpy.ndarray
        Time (s) and fluorescence of the detector.
    threshold : float
        Minimal height of a droplet peak.
    min_distance : float
        Minimal time (s) between two droplets.

    Returns
    -------
    pandas.DataFrame
        One row per droplet: its time and its fluorescence (peak height).
    """
    fs = 1 / (t[1] - t[0])
    peaks, properties = signal.find_peaks(values, height=threshold,
                                          distance=int(min_distance * fs))
    return pd.DataFrame({"time": t[peaks], "fluorescence": properties["peak_heights"]})


def select_hits(droplets, n_sigma=4):
    """Return the droplets much brighter than the population.

    The population is described robustly by the median and the MAD of the
    logarithm of the fluorescence, which are not influenced by the few hits.
    """
    log_f = np.log(droplets["fluorescence"])
    median = log_f.median()
    mad = 1.4826 * (log_f - median).abs().median()
    return droplets[log_f > median + n_sigma * mad]


def michaelis_menten(s, vmax, km):
    """Reaction rate at substrate concentration s."""
    return vmax * s / (km + s)


def fit_kinetics(data):
    """Fit the Michaelis-Menten law to the rates of one variant.

    Returns
    -------
    dict
        vmax, km and their standard uncertainties.
    """
    s, v = data["substrate_uM"].to_numpy(), data["rate"].to_numpy()
    p0 = [v.max(), np.median(s)]
    params, covariance = optimize.curve_fit(michaelis_menten, s, v, p0=p0)
    errors = np.sqrt(np.diag(covariance))
    return {"vmax": params[0], "vmax_err": errors[0],
            "km": params[1], "km_err": errors[1]}
```

`detect_droplets` relies on `signal.find_peaks` with two conditions: a
minimal **height** (above the noise), and a minimal **distance** between
two peaks, converted from seconds into samples. `properties["peak_heights"]`
gives the height of each peak: the fluorescence of the droplet.

``` python
from screening import detect_droplets

droplets = detect_droplets(t, values)
len(droplets)
# 3000
droplets["fluorescence"].describe().round(3)
# count    3000.000
# mean        1.143
# std         0.562
# min         0.371
# 50%         1.063
# max        14.114
# ...
```

All 3000 droplets are found, in a few milliseconds.


Step 2: selecting the hits
-------------------------------------------------------------------------------

Plot the distribution of fluorescence, on a logarithmic scale: activities
are often spread over orders of magnitude.

``` python
plt.hist(np.log10(droplets["fluorescence"]), bins=100)
plt.xlabel("log10(fluorescence)")
plt.yscale("log")
```

Most droplets form a bell-shaped population; a few lie far on the right:
the hits. How far is "far"? The mean and standard deviation would be pulled
by the hits themselves. `select_hits` describes the population with the
**median** and the **MAD** (median absolute deviation, × 1.4826 to estimate a
standard deviation), which ignore a few extreme values, and keeps the
droplets more than 4 "sigmas" above:

``` python
from screening import select_hits

hits = select_hits(droplets)
len(hits)
# 14
hits.sort_values("fluorescence", ascending=False).head(3).round(3)
#         time  fluorescence
# 1967  19.674        14.114
# 2139  21.390         9.596
# 825    8.262         7.966
```

14 hits out of 3000 droplets. In a real sorter, their times would trigger
the sorting electrodes; here, they tell which variants to characterize.


Step 3: kinetics of the best variants
-------------------------------------------------------------------------------

The selected variants (and the wild type, WT) were produced and their
initial rates measured at 8 substrate concentrations, in triplicate.
The Michaelis–Menten law, `v = Vmax S / (Km + S)`, gives two parameters:
`Vmax`, the maximal rate, and `Km`, the substrate concentration at half
`Vmax` (low `Km`: high affinity). `fit_kinetics` fits it to the data of one
variant; `groupby` applies it to each variant:

``` python
from screening import fit_kinetics, michaelis_menten

kinetics = pd.read_csv("kinetics.csv")
results = pd.DataFrame([{"variant": name, **fit_kinetics(group)}
                        for name, group in kinetics.groupby("variant")])
results.round(3)
#   variant   vmax  vmax_err       km  km_err
# 0     V17  2.479     0.037   80.389   4.029
# 1     V42  1.948     0.035   37.158   2.676
# 2      WT  1.023     0.026  123.755   9.270
```

`{"variant": name, **fit_kinetics(group)}` builds one dictionary from the
name and the fitted values (`**` unpacks a dictionary). Plot the data and the
fits:

``` python
s = np.linspace(0, 800, 200)
for (name, group), row in zip(kinetics.groupby("variant"), results.itertuples()):
    line, = plt.plot(group["substrate_uM"], group["rate"], "o", alpha=0.6)
    plt.plot(s, michaelis_menten(s, row.vmax, row.km), color=line.get_color(),
             label=f"{name}: Km = {row.km:.0f} µM")
plt.xlabel("Substrate (µM)")
plt.ylabel("Initial rate")
plt.legend()
```

V17 is 2.4 times faster than the wild type at saturation; V42 has a 3 times
lower Km: it works better at low substrate concentration. Two different
improvements, that a single fluorescence measurement could not distinguish.


Step 4: tests
-------------------------------------------------------------------------------

Test the analysis on signals built by hand, where the answer is exact.
Create `test_screening.py`:

``` python
"""Tests for screening.py."""

import numpy as np
import pandas as pd
import pytest

from screening import detect_droplets, fit_kinetics, michaelis_menten, select_hits


def test_detect_three_droplets():
    t = np.arange(0, 1, 1e-4)
    values = np.zeros_like(t)
    for t0, height in [(0.1, 1.0), (0.3, 2.0), (0.5, 0.5)]:
        values += height * np.exp(-((t - t0) / 0.0006) ** 2)
    droplets = detect_droplets(t, values)
    assert droplets["time"].tolist() == pytest.approx([0.1, 0.3, 0.5])
    assert droplets["fluorescence"].tolist() == pytest.approx([1.0, 2.0, 0.5])


def test_select_hits_finds_the_outlier():
    rng = np.random.default_rng(0)
    fluo = rng.lognormal(0, 0.3, 1000)
    fluo[123] = 50.0
    hits = select_hits(pd.DataFrame({"fluorescence": fluo}))
    assert 123 in hits.index


def test_fit_recovers_michaelis_menten_parameters():
    s = np.array([5, 10, 20, 50, 100, 200, 400, 800.0])
    data = pd.DataFrame({"substrate_uM": s, "rate": michaelis_menten(s, 2.0, 60.0)})
    fit = fit_kinetics(data)
    assert fit["vmax"] == pytest.approx(2.0)
    assert fit["km"] == pytest.approx(60.0)
```

``` bash
(sci) $ pytest
...
test_screening.py ...                                                    [100%]
```


Going further
-------------------------------------------------------------------------------

**1.** How many hits do you get with a threshold of 3, 4 or 5 MADs? What is
the risk of each choice?

<details><summary>Answer</summary>

``` python
for n_sigma in [3, 4, 5]:
    print(n_sigma, len(select_hits(droplets, n_sigma)))
# 3 20
# 4 14
# 5 10
```

A low threshold catches more true hits but also more false positives (the
tail of the population); a high one misses moderately improved variants. The
right choice depends on what follows: re-screening 20 variants is cheap,
characterizing them all may not be. (The generator hid 15 hits: with 4
MADs, one of them, a weak one, is missed.)
</details>

**2.** Before computers, Michaelis–Menten parameters were obtained with the
**Lineweaver–Burk** plot: a straight line fitted to `1/v` as a function of
`1/S`, with `Vmax = 1 / intercept` and `Km = slope / intercept`. Compute them
with `np.polyfit` and compare with the non-linear fit. Which is more reliable?

<details><summary>Answer</summary>

``` python
for name, group in kinetics.groupby("variant"):
    s, v = group["substrate_uM"].to_numpy(), group["rate"].to_numpy()
    slope, intercept = np.polyfit(1 / s, 1 / v, 1)
    print(name, round(1 / intercept, 3), round(slope / intercept, 1))
# V17 2.476 82.7
# V42 1.879 35.1
# WT 1.092 141.0
```

For WT, Lineweaver–Burk gives Km = 141 µM instead of 124 µM (the true value
used by the generator is 120 µM). Taking the inverse magnifies the errors of
the smallest rates, measured at low substrate, which then dominate the fit.
The direct non-linear fit, easy with `curve_fit`, is more reliable.
</details>

**3.** The **turnover number** `kcat = Vmax / [E]`, with `[E]` the enzyme
concentration, compares enzymes independently of their amount. With
`[E] = 0.05 µM` for all variants (rates in µM/s), add `kcat` and its
uncertainty to `results`, and the catalytic efficiency `kcat / Km`.

<details><summary>Answer</summary>

``` python
enzyme = 0.05
results["kcat"] = results["vmax"] / enzyme
results["kcat_err"] = results["vmax_err"] / enzyme
results["efficiency"] = results["kcat"] / results["km"]
results[["variant", "kcat", "kcat_err", "efficiency"]].round(3)
```

V42 has the highest efficiency `kcat/Km`, the relevant parameter at low
substrate concentration.
</details>

**4.** A real screening lasts one hour, sampled at 10 kHz. How much memory
does the signal take in `float64`? How would you process it?

<details><summary>Answer</summary>

3600 s × 10 000 samples × 8 bytes = 288 MB (and some temporary copies during
the analysis): it fits in memory on most computers. For longer recordings,
process the file **in chunks** (e.g. one minute at a time, with a small
overlap so that no droplet is cut in two), and concatenate the tables of
droplets. Storing the signal in `float32`, as here, halves the memory.
</details>


Resources
-------------------------------------------------------------------------------

* [**scipy.signal.find_peaks**](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.find_peaks.html):
  all the conditions on peaks (height, prominence, width...).
* [**Non-linear least squares with curve_fit**](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.curve_fit.html).
* The lesson [**Scientific computing with SciPy**](09_scipy.md) of this course.

<br/><br/>
---

Copyright © 2026 [Pascal Helson](https://sites.google.com/view/page-pers-phelson) •
Released under a [CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.

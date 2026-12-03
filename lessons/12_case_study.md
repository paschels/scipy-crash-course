# Putting it all together: investigating a production
**Pascal Helson** - [pascal.helson@u-bordeaux.fr](mailto:pascal.helson@u-bordeaux.fr)  
Lecture notes from the scientific Python crash course, advanced part.  
This work is licensed under [Creative Commons Attribution 4.0 International
License](http://creativecommons.org/licenses/by/4.0/).


Objectives
-------------------------------------------------------------------------------

This last session puts everything together on a realistic case study, close
to what you do in your own work: data spread over several tables and many
files, a physical model, measurements with uncertainties, a problem to
understand, and a report to deliver. We will use:

* **pandas**, to organise, clean, merge and summarize tables (with a detailed
  reminder first);
* **SciPy**, to measure each spring from its recording, with uncertainties;
* **tests**, to trust the analysis before running it on everything;
* **statistics, regression and a little machine learning**, to find the
  **cause** of a problem in the data;
* a **script**, to automate the report, and **Git**, to keep track of it;
* **unsupervised learning** (PCA, k-means, t-SNE, hierarchical clustering),
  to discover hidden groups in empirical data.

**The end of the story.** *The spring lab* has received the first production:
36 springs, made of three materials (steel, bronze, titanium), in two batches.
For each spring, the workshop measured the wire diameter and the coil
diameter, and the test bench recorded its oscillation with a mass of 0.2 kg
(as in the SciPy lesson). The production manager asks: **Which springs are
within specifications? If some are not, why? Can we trust the
measurements?** You have one afternoon.

**Contents** (3.5 to 4 hours, including a break; exercises marked ⋆ are for
the fastest, or for later)

* [Before you start](#before-you-start) (10 min)
* [Part 1. A reminder of pandas](#part-1-a-reminder-of-pandas) (45 min)
* [Part 2. The physics of a spring design](#part-2-the-physics-of-a-spring-design) (15 min)
* [Part 3. From one recording to a stiffness](#part-3-from-one-recording-to-a-stiffness) (25 min)
* [Part 4. The whole production](#part-4-the-whole-production) (25 min)
* [Part 5. Investigation: what went wrong?](#part-5-investigation-what-went-wrong) (40 min)
* [Part 6. The report, automated and versioned](#part-6-the-report-automated-and-versioned) (25 min)
* [Part 7. Interacting springs: finding hidden modules](#part-7-interacting-springs-finding-hidden-modules) (40 min)
* [Going further](#going-further)

> **Copying the examples**: the Python blocks can be pasted in IPython,
> Spyder or a notebook; results are shown as comments. Values are displayed
> with `print(...)` and figures with `plt.show()`, so every Jupyter cell shows
> all its results. The scripts are saved in files and run from the shell.



Before you start
-------------------------------------------------------------------------------

Check your environment (section *Update your environment* of the SciPy
lesson), create a folder for the project, and make it a **Git repository**
from the start (Git lesson):

``` bash
(base) $ conda activate sci
(sci) $ cd Documents/python-course
(sci) $ mkdir spring-production
(sci) $ cd spring-production
(sci) $ git init
```

Save this script as `generate_production.py` and run it. It creates:

* `designs.csv`: the design of the three products (material, wire, coils,
  tolerance);
* `springs.csv`: one row per spring, with its batch, the supplier of its wire,
  its measured dimensions, the operator and the date of the test;
* `recordings/`: one recording of the test bench per spring.

As usual, the truth is hidden in the script: try not to read it too
carefully before the end!

``` python
"""Generate the data of a production of springs: design, test bench recordings."""

from pathlib import Path

import numpy as np
import pandas as pd

rng = np.random.default_rng(seed=12)
folder = Path("recordings")
folder.mkdir(exist_ok=True)

# Design of the three products: material, shear modulus of the wire (GPa),
# wire diameter d (mm), coil diameter D (mm), number of active coils n
designs = pd.DataFrame({
    "material": ["steel", "bronze", "titanium"],
    "shear_modulus_GPa": [79.0, 45.0, 44.0],
    "wire_diameter_mm": [0.50, 0.50, 0.50],
    "coil_diameter_mm": [10.0, 10.0, 10.0],
    "active_coils": [30, 29, 21],
    "tolerance": [0.05, 0.05, 0.05],
})
designs.to_csv("designs.csv", index=False)

rows = []
for i in range(1, 37):
    spring = f"S{i:02d}"
    design = designs.iloc[(i - 1) % 3]
    batch = "B1" if i <= 18 else "B2"
    supplier = "Northwire" if (design.material == "titanium" and batch == "B2") else "Wireco"
    d = rng.normal(0.490 if supplier == "Northwire" else 0.500, 0.002)   # measured wire
    D = rng.normal(10.0, 0.03)                                           # measured coil
    if spring == "S25":
        D = 10.21                                   # a badly wound spring
    G = design.shear_modulus_GPa * 1e9
    k = G * (d / 1000) ** 4 / (8 * (D / 1000) ** 3 * design.active_coils)
    k *= rng.normal(1, 0.004)                       # small manufacturing variations
    mass, c = 0.2, rng.uniform(0.06, 0.12)
    t = np.concatenate([[0], np.cumsum(rng.uniform(0.02, 0.05, 500))])
    gamma = c / (2 * mass)
    wd = np.sqrt(k / mass - gamma**2)
    position = 5.0 * np.exp(-gamma * t) * np.cos(wd * t) + rng.normal(0, 0.3, t.size)
    if spring == "S29":
        position = rng.normal(0, 0.3, t.size)       # the sensor was unplugged
    np.savetxt(folder / f"{spring}.csv", np.column_stack([t, position]),
               delimiter=",", header="time_s,position_cm", comments="", fmt="%.4f")
    rows.append({"spring": spring, "material": design.material, "batch": batch,
                 "wire_supplier": supplier, "wire_diameter_mm": round(d, 4),
                 "coil_diameter_mm": round(D, 3), "mass_kg": mass,
                 "operator": rng.choice(["Ana", "Ben"]),
                 "test_date": f"2026-11-{(i - 1) // 6 + 16:02d}"})

springs = pd.DataFrame(rows)
springs.loc[springs["spring"] == "S12", "coil_diameter_mm"] = np.nan   # forgotten
springs.to_csv("springs.csv", index=False)
print("Written designs.csv, springs.csv and 36 recordings")
```

``` bash
(sci) $ python generate_production.py
Written designs.csv, springs.csv and 36 recordings
```

Create a `.gitignore` containing `__pycache__/`, `*.png` and `*.xlsx` (the
results are regenerated by the code), and commit the generator.



Part 1. A reminder of pandas
-------------------------------------------------------------------------------

pandas handles **tables**: one row per observation (here, a spring), named
columns of different types. This part reviews the operations we'll need,
on our two tables. Do it in a notebook, and try each exercise before reading
its answer.

### Reading and looking

``` python
import numpy as np
import pandas as pd

pd.set_option("display.width", 120)      # print wide tables on one line
springs = pd.read_csv("springs.csv")
designs = pd.read_csv("designs.csv")
print(springs.shape)
# (36, 9)
print(springs[["spring", "material", "batch", "wire_supplier",
               "wire_diameter_mm", "coil_diameter_mm"]].head(3))
#   spring  material batch wire_supplier  wire_diameter_mm  coil_diameter_mm
# 0    S01     steel    B1        Wireco            0.5000            10.031
# 1    S02    bronze    B1        Wireco            0.5008             9.982
# 2    S03  titanium    B1        Wireco            0.5001            10.007
print(designs)
#    material  shear_modulus_GPa  wire_diameter_mm  coil_diameter_mm  active_coils  tolerance
# 0     steel               79.0               0.5              10.0            30       0.05
# 1    bronze               45.0               0.5              10.0            29       0.05
# 2  titanium               44.0               0.5              10.0            21       0.05
```

`df[["a", "b"]]` selects several columns (a list of names); `head(n)` shows
the first rows. Two commands to run on any new table:

``` python
springs.info()
#  #   Column            Non-Null Count  Dtype
# ---  ------            --------------  -----
#  0   spring            36 non-null     str
#  ...
#  4   wire_diameter_mm  36 non-null     float64
#  5   coil_diameter_mm  35 non-null     float64
#  ...
print(springs[["wire_diameter_mm", "coil_diameter_mm"]].describe().round(4))
#        wire_diameter_mm  coil_diameter_mm
# count           36.0000           35.0000
# mean             0.4983           10.0071
# std              0.0049            0.0428
# min              0.4860            9.9610
# ...
# max              0.5039           10.2100
```

`info()` reveals that **one coil diameter is missing** (35 values for 36
springs), and `describe()` that one spring has a much larger coil than the
others (10.21 mm, for a mean of 10.007). Two things to remember for later.

### Selecting rows

Rows are selected with **boolean masks**, combined with `&` (and), `|` (or)
and `~` (not), with parentheses:

``` python
print(springs[springs["coil_diameter_mm"].isna()]["spring"].tolist())
# ['S12']
titanium_b2 = springs[(springs["material"] == "titanium") & (springs["batch"] == "B2")]
print(titanium_b2["spring"].tolist())
# ['S21', 'S24', 'S27', 'S30', 'S33', 'S36']
```

### Counting and summarizing

``` python
print(springs["wire_supplier"].value_counts())
# wire_supplier
# Wireco       30
# Northwire     6
# Name: count, dtype: int64

print(pd.crosstab(springs["material"], springs["wire_supplier"]))
# wire_supplier  Northwire  Wireco
# material
# bronze                 0      12
# steel                  0      12
# titanium               6       6

print(springs.groupby("wire_supplier")["wire_diameter_mm"]
      .agg(["mean", "std", "count"]).round(4))
#                  mean     std  count
# wire_supplier
# Northwire      0.4884  0.0020      6
# Wireco         0.5003  0.0021     30
```

`groupby(column)` splits the table into groups, one per value of the column,
and the following operation is computed in each group. Already a clue: the
wire of *Northwire*, used for some titanium springs, is thinner.

### Merging tables

The design of each spring is in another table. `merge` brings it, matching
the rows on a common column (like a `VLOOKUP` in a spreadsheet). Both tables
have columns `wire_diameter_mm` and `coil_diameter_mm` (measured in
`springs`, designed in `designs`): `suffixes` renames them to avoid confusion.

``` python
table = springs.merge(designs, on="material", suffixes=("", "_design"))
print(table[["spring", "material", "wire_diameter_mm", "wire_diameter_mm_design",
             "active_coils"]].head(3))
#   spring  material  wire_diameter_mm  wire_diameter_mm_design  active_coils
# 0    S01     steel            0.5000                      0.5            30
# 1    S02    bronze            0.5008                      0.5            29
# 2    S03  titanium            0.5001                      0.5            21
```

### New columns

Columns are computed like numpy arrays, row by row:

``` python
table["wire_error"] = table["wire_diameter_mm"] / table["wire_diameter_mm_design"] - 1
print((100 * table.groupby(["material", "batch"])["wire_error"].mean()).round(2))
# material  batch
# bronze    B1       0.09
#           B2       0.08
# steel     B1      -0.22
#           B2       0.14
# titanium  B1       0.18
#           B2      -2.31
# Name: wire_error, dtype: float64
```

The wire of the titanium springs of batch B2 is 2.3 % thinner than designed;
everything else is within 0.3 %.

### Exercises

**P1.** How many springs did each operator test, in each batch?

<details><summary>Answer</summary>

``` python
print(pd.crosstab(springs["operator"], springs["batch"]))
# batch     B1  B2
# operator
# Ana       12   8
# Ben        6  10
```

(`springs.groupby(["operator", "batch"]).size().unstack()` gives the same
table.)
</details>

**P2.** Convert the column `test_date` into real dates with
`pd.to_datetime`, and count the springs tested each day.

<details><summary>Answer</summary>

``` python
springs["test_date"] = pd.to_datetime(springs["test_date"])
print(springs.groupby(springs["test_date"].dt.day)["spring"].count())
# test_date
# 16    6
# 17    6
# ...
# 21    6
```

Six springs a day, from November 16 to 21. Real dates allow sorting, filtering
by period, and give access to `.dt.day`, `.dt.month`, `.dt.day_name()`...
</details>

**P3.** Which two springs have the largest coil diameters?

<details><summary>Answer</summary>

``` python
print(springs.sort_values("coil_diameter_mm", ascending=False)
      .head(2)[["spring", "coil_diameter_mm"]])
#    spring  coil_diameter_mm
# 24    S25            10.210
# 15    S16            10.042
```

S25 stands out: 10.21 mm, more than 4 standard deviations above the mean.
</details>

**P4.** What would `springs["coil_diameter_mm"].mean()` give if pandas didn't
ignore the missing value? How do you fill the missing coil diameter of S12
with the design value (10.0 mm)? Should you?

<details><summary>Answer</summary>

pandas statistics ignore `NaN` by default (numpy's `np.mean` would return
`nan`). To fill it:

``` python
filled = springs["coil_diameter_mm"].fillna(10.0)
```

But filling a missing **measurement** with the design value hides the fact
that it was not measured. Better: keep `NaN`, report it, and ask the workshop
to measure S12 again. Fill missing values only when you can justify it, and
say so.
</details>

**P5.** ⋆ Build a table with the mean wire diameter for each material
(rows) and each batch (columns).

<details><summary>Answer</summary>

``` python
springs.pivot_table(values="wire_diameter_mm", index="material",
                    columns="batch", aggfunc="mean").round(4)
```
</details>



Part 2. The physics of a spring design
-------------------------------------------------------------------------------

What stiffness should each spring have? For a helical spring (a wire wound
in a helix), the theory of elasticity gives:

> k = G d⁴ / (8 D³ n)

* **G** is the *shear modulus* of the material (in Pa): how much it resists
  twisting, since a stretched spring actually twists its wire;
* **d** is the diameter of the wire, **D** the diameter of the coil, both in
  metres;
* **n** is the number of active coils.

Note the powers: k varies as the **fourth** power of the wire diameter. A
wire 2 % thinner gives a spring about 8 % softer (0.98⁴ ≈ 0.92)! And k varies
as the inverse of the cube of the coil diameter.

Create the module `springlab.py`, which will contain all the functions of the
project. Its first function applies the formula, with the units of our tables
(GPa and mm):

``` python
"""Measure the stiffness and damping of springs from test bench recordings."""

from pathlib import Path

import numpy as np
import pandas as pd
from scipy import fft, optimize
from scipy.interpolate import CubicSpline


def stiffness_from_geometry(shear_modulus_GPa, wire_diameter_mm, coil_diameter_mm,
                            active_coils):
    """Theoretical stiffness (N/m) of a helical spring: k = G d⁴ / (8 D³ n)."""
    G = shear_modulus_GPa * 1e9
    d = wire_diameter_mm / 1000
    D = coil_diameter_mm / 1000
    return G * d**4 / (8 * D**3 * active_coils)


def load_recording(filename):
    """Return the times (s) and positions (cm) of a recording."""
    data = np.loadtxt(filename, delimiter=",", skiprows=1)
    return data[:, 0], data[:, 1]


def main_frequency(t, x, fs=50):
    """Return the frequency (Hz) of the highest peak of the spectrum."""
    t_reg = np.arange(t[0], t[-1], 1 / fs)
    x_reg = CubicSpline(t, x)(t_reg)
    power = np.abs(fft.rfft(x_reg))
    freqs = fft.rfftfreq(x_reg.size, d=1 / fs)
    return freqs[power[1:].argmax() + 1]          # skip the zero frequency


def damped(t, A, gamma, f, phi):
    """Damped oscillation."""
    return A * np.exp(-gamma * t) * np.cos(2 * np.pi * f * t + phi)


def fit_oscillation(t, x, noise=0.3):
    """Fit a damped oscillation to a recording.

    Parameters
    ----------
    t, x : numpy.ndarray
        Times (s) and positions (cm).
    noise : float
        Uncertainty of each position (cm).

    Returns
    -------
    dict
        gamma (1/s), frequency (Hz), their uncertainties, and the reduced
        chi-square and R² of the fit.
    """
    p0 = [np.abs(x[:20]).max(), 0.2, main_frequency(t, x), 0.0]
    sigma = np.full(t.size, noise)
    params, covariance = optimize.curve_fit(damped, t, x, p0=p0, sigma=sigma,
                                            absolute_sigma=True, maxfev=5000)
    errors = np.sqrt(np.diag(covariance))
    residuals = x - damped(t, *params)
    chi2 = np.sum((residuals / noise) ** 2) / (t.size - 4)
    r2 = 1 - np.sum(residuals**2) / np.sum((x - x.mean())**2)
    # float(): plain Python numbers, nicer to print than np.float64
    return {"gamma": float(abs(params[1])), "gamma_err": float(errors[1]),
            "frequency": float(abs(params[2])), "frequency_err": float(errors[2]),
            "chi2": float(chi2), "r2": float(r2)}


def stiffness_and_damping(frequency, gamma, mass):
    """Return k (N/m) and c (kg/s) from the measured frequency and damping rate."""
    omega_d = 2 * np.pi * frequency
    k = mass * (omega_d**2 + gamma**2)
    c = 2 * mass * gamma
    return k, c


def analyse_recording(filename, mass):
    """Analyse one recording: return k, its uncertainty, c and the quality of the fit."""
    t, x = load_recording(filename)
    fit = fit_oscillation(t, x)
    k, c = stiffness_and_damping(fit["frequency"], fit["gamma"], mass)
    k_err = k * 2 * fit["frequency_err"] / fit["frequency"]
    return {"k": k, "k_err": k_err, "c": c, "chi2": fit["chi2"], "r2": fit["r2"]}


def analyse_folder(folder, springs):
    """Analyse the recordings of all the springs; return one row per spring."""
    rows = []
    for spring in springs.itertuples():
        result = analyse_recording(Path(folder) / f"{spring.spring}.csv", spring.mass_kg)
        rows.append({"spring": spring.spring, **result})
    return pd.DataFrame(rows)
```

(We'll use the other functions in the next parts.) The **nominal** stiffness of
each product follows from its design:

``` python
from springlab import stiffness_from_geometry

designs["k_nominal"] = stiffness_from_geometry(
    designs["shear_modulus_GPa"], designs["wire_diameter_mm"],
    designs["coil_diameter_mm"], designs["active_coils"])
print(designs[["material", "k_nominal"]].round(2))
#    material  k_nominal
# 0     steel      20.57
# 1    bronze      12.12
# 2  titanium      16.37
```

The function works on whole columns at once: numpy and pandas operations are
vectorized. The tolerance of the specifications is ±5 % around these values.

### Exercises

**2.1** By how much does k change if the wire diameter is 1 % too large? If
the coil diameter is 1 % too large?

<details><summary>Answer</summary>

``` python
k_ref = stiffness_from_geometry(79, 0.5, 10, 30)
print(stiffness_from_geometry(79, 0.505, 10, 30) / k_ref - 1)
# 0.0406...                    # +4 %
print(stiffness_from_geometry(79, 0.5, 10.1, 30) / k_ref - 1)
# -0.0294...                   # -3 %
```

The powers of the formula become the factors of the relative errors: 4 for d,
−3 for D. The wire diameter is the most critical dimension of the production.
</details>

**2.2** With the measured dimensions of each spring, compute its
**expected** stiffness (column `k_expected` of `table`, built in Part 1).

<details><summary>Answer</summary>

``` python
table["k_expected"] = stiffness_from_geometry(
    table["shear_modulus_GPa"], table["wire_diameter_mm"],
    table["coil_diameter_mm"], table["active_coils"])
table[["spring", "k_expected"]].head(3).round(2)
```

S12 gets `NaN`: its coil diameter is missing. Missing values propagate through
computations, which is safer than inventing a value.
</details>



Part 3. From one recording to a stiffness
-------------------------------------------------------------------------------

The method is the one of the SciPy lesson, now packed into functions of
`springlab.py`:

1. `main_frequency`: interpolate the recording on a regular grid, and find the
   frequency of the highest peak of its spectrum (the starting value of the
   fit);
2. `fit_oscillation`: fit the damped oscillation
   `x(t) = A e^(−γt) cos(2πft + φ)` with `curve_fit`, using the noise of the
   camera (0.3 cm) as uncertainty of each point. It returns γ, f, their
   uncertainties, the reduced **χ²** and the **R²** of the fit;
3. `stiffness_and_damping`: `k = m ((2πf)² + γ²)` and `c = 2mγ`;
4. `analyse_recording`: all of this for one file, with the uncertainty of k
   (k varies as f², so its relative uncertainty is twice that of f).

Two indicators of quality: the reduced χ² compares the residuals with the
expected noise (≈ 1 for a good model); the R² is the fraction of the variance
of the data explained by the model (1: perfect; 0: no better than a
constant).

``` python
import matplotlib.pyplot as plt

from springlab import analyse_recording, damped, fit_oscillation, load_recording

t, x = load_recording("recordings/S01.csv")
fit = fit_oscillation(t, x)
print({name: round(value, 4) for name, value in fit.items()})
# {'gamma': 0.1765, 'gamma_err': 0.0034, 'frequency': 1.6081,
#  'frequency_err': 0.0006, 'chi2': 0.9943, 'r2': 0.9591}
print(analyse_recording("recordings/S01.csv", mass=0.2))
# {'k': 20.42..., 'k_err': 0.0139..., 'c': 0.0705..., 'chi2': 0.994..., 'r2': 0.959...}
```

S01, a steel spring, has k = 20.42 ± 0.01 N/m, for a nominal value of 20.57:
−0.7 %, within the tolerance.

### Exercises

**3.1** Plot the recording of S01 with the fitted model, and the residuals
below.

<details><summary>Answer</summary>

``` python
from scipy import optimize
from springlab import main_frequency

p0 = [np.abs(x[:20]).max(), 0.2, main_frequency(t, x), 0.0]
params, _ = optimize.curve_fit(damped, t, x, p0=p0)
fig, axes = plt.subplots(2, 1, figsize=(10, 5), sharex=True)
axes[0].plot(t, x, ".", markersize=2)
axes[0].plot(t, damped(t, *params))
axes[1].plot(t, x - damped(t, *params), ".", markersize=2)
axes[1].set_xlabel("Time (s)")
plt.show()
```

Residuals without structure, of the size of the noise: the model is good.
</details>

**3.2** Is the uncertainty of k (0.014 N/m) the whole story? What other
sources of error can you think of?

<details><summary>Answer</summary>

The 0.014 N/m only reflects the noise of the camera. Other sources: the mass
(known within ±1 g, i.e. 0.5 %, directly propagated to k), the calibration of
the camera's time base, the temperature of the spring... Here, the
uncertainty on the mass would dominate: always list the sources of error, and
estimate the largest ones.
</details>



Part 4. The whole production
-------------------------------------------------------------------------------

### Tests first

Before analysing 36 springs and sending a report, check the functions on cases
where we **know** the answer: the geometry formula, a synthetic recording with
known parameters, a recording containing only noise. These checks are
written as **tests**, run by **pytest**.

#### New to pytest? A recap

**The problem.** After each change in `springlab.py`, how do you know you
haven't broken something that worked? Re-running all the analyses by hand and
looking at the numbers is slow, and you will forget some. A **test** is a small
function that does this check for you, and **pytest** is the tool that runs all
your tests in one command.

**A test** is an ordinary Python function that:

1. calls your code on a case where you **already know the answer**;
2. checks the result with `assert`.

`assert condition` does nothing if the condition is true, and stops with an
`AssertionError` if it is false:

``` python
assert 2 + 2 == 4      # nothing happens
assert 2 + 2 == 5      # AssertionError
```

**A complete example.** Say we have a module `conversions.py` with a bug
(there are 1000 mm in a metre, not 100):

``` python
"""Unit conversions."""


def mm_to_m(length_mm):
    """Convert a length from millimetres to metres."""
    return length_mm / 100
```

Its tests go in a separate file, `test_conversions.py`:

``` python
"""Tests for conversions.py."""

import pytest

from conversions import mm_to_m


def test_one_metre():
    assert mm_to_m(1000) == 1


def test_small_length():
    assert mm_to_m(0.5) == pytest.approx(0.0005)
```

**Running the tests.** In a terminal, in the folder of the project:

``` bash
(sci) $ pytest -q
```

or in a notebook cell (the `!` sends the line to the terminal, and
`sys.executable` is the Python of the notebook, so the tests run in the same
environment):

``` python
import sys
!"{sys.executable}" -m pytest -q
```

pytest **finds the tests by their names**: it opens every file named
`test_*.py` (or `*_test.py`) in the folder and its sub-folders, and runs every
function whose name starts with `test_`. You never call the test functions
yourself. Each test runs separately: one failure doesn't stop the others.

**Reading the result.** With the bug, pytest prints an `F` per failed test,
then shows for each failure the line, the value obtained and the value
expected:

```
FF                                                                  [100%]
================================ FAILURES =================================
_____________________________ test_one_metre ______________________________

    def test_one_metre():
>       assert mm_to_m(1000) == 1
E       assert 10.0 == 1
E        +  where 10.0 = mm_to_m(1000)

test_conversions.py:7: AssertionError
...
========================= short test summary info =========================
FAILED test_conversions.py::test_one_metre - assert 10.0 == 1
FAILED test_conversions.py::test_small_length - assert 0.005 == 0.0005 ± 5.0e-10
2 failed in 0.02s
```

`mm_to_m(1000)` gives `10.0` instead of `1`: a factor of 10, so the bug is in
the conversion factor. After replacing `100` by `1000`:

```
..                                                                  [100%]
2 passed in 0.01s
```

One dot per passed test. (Without `-q`, *quiet*, pytest also prints its
version and the list of files; `-v`, *verbose*, prints one line per test.)

**Comparing decimal numbers: `pytest.approx`.** Computers store decimal
numbers with tiny rounding errors: `0.1 + 0.2 == 0.3` is `False`! So decimal
results are compared with a tolerance:

``` python
assert 0.1 + 0.2 == pytest.approx(0.3)                   # tiny default tolerance
assert measured == pytest.approx(1.6, rel=0.005)         # within 0.5 %
assert measured == pytest.approx(20.57, abs=0.01)        # within ± 0.01
```

For a fit on noisy data, the tolerance must be larger than the expected
uncertainty: a fit never gives the exact value.

**What makes a good test.**

* A case where the answer is known **independently** of the code: computed by
  hand, given by a formula, or built on purpose (synthetic data with chosen
  parameters).
* Small and fast: the whole set of tests should run in seconds, so that you
  run it after every change.
* One idea per test, with a name that says it: when `test_bad_recording_has_low_r2`
  fails, you know what is broken without reading the code.
* Also the **cases that should fail**: noise only, a missing value... these
  are where real data surprise you.

**The routine:** modify the code → run `pytest` → all dots? commit. A
failure? Read the line and the values, fix, run again.

pytest is not part of Python itself: it is a package, already installed in the
`sci` environment (`conda install pytest`).

#### The tests of `springlab.py`

Now create `test_springlab.py`, next to `springlab.py`:

``` python
"""Tests for springlab.py."""

import numpy as np
import pandas as pd
import pytest

from springlab import (analyse_folder, damped, fit_oscillation,
                       stiffness_and_damping, stiffness_from_geometry)


def synthetic(gamma=0.25, f=1.6, noise=0.3, seed=0):
    """A recording with known parameters, irregular times and noise."""
    rng = np.random.default_rng(seed)
    t = np.concatenate([[0], np.cumsum(rng.uniform(0.02, 0.05, 500))])
    return t, damped(t, 5.0, gamma, f, 0.0) + rng.normal(0, noise, t.size)


def test_geometry_formula():
    # steel wire 0.5 mm, coil 10 mm, 30 coils: about 20.6 N/m
    assert stiffness_from_geometry(79, 0.5, 10, 30) == pytest.approx(20.57, abs=0.01)
    # k is proportional to d⁴: twice the diameter, 16 times stiffer
    assert stiffness_from_geometry(79, 1.0, 10, 30) == pytest.approx(
        16 * stiffness_from_geometry(79, 0.5, 10, 30))


def test_fit_recovers_known_parameters():
    t, x = synthetic()
    fit = fit_oscillation(t, x)
    assert fit["frequency"] == pytest.approx(1.6, rel=0.005)
    assert fit["gamma"] == pytest.approx(0.25, rel=0.05)
    assert fit["chi2"] == pytest.approx(1, abs=0.2)


def test_bad_recording_has_low_r2():
    rng = np.random.default_rng(1)
    t = np.linspace(0, 20, 500)
    fit = fit_oscillation(t, rng.normal(0, 0.3, t.size))
    assert fit["r2"] < 0.5


def test_stiffness_of_undamped_spring():
    # without damping, f = sqrt(k/m) / (2 pi)
    k, c = stiffness_and_damping(np.sqrt(20 / 0.2) / (2 * np.pi), 0.0, 0.2)
    assert k == pytest.approx(20)
    assert c == 0


def test_analyse_folder(tmp_path):
    t, x = synthetic()
    np.savetxt(tmp_path / "S01.csv", np.column_stack([t, x]), delimiter=",",
               header="time_s,position_cm", comments="")
    springs = pd.DataFrame({"spring": ["S01"], "mass_kg": [0.2]})
    results = analyse_folder(tmp_path, springs)
    expected_k = 0.2 * ((2 * np.pi * 1.6) ** 2 + 0.25 ** 2)
    assert results.loc[0, "k"] == pytest.approx(expected_k, rel=0.01)
```

What each piece does:

* `synthetic()` is **not** a test (its name doesn't start with `test_`): it is
  a helper that builds a fake recording with **chosen** parameters (γ = 0.25,
  f = 1.6 Hz) plus noise. Since we know the truth, we can check that the fit
  finds it.
* `test_geometry_formula` checks the formula on a value computed by hand, and
  a property: twice the wire diameter, 16 times stiffer (d⁴).
* `test_fit_recovers_known_parameters` checks the fit on the synthetic
  recording, with tolerances (`rel=0.005`: 0.5 %), since a fit on noisy data
  never gives exact values.
* `test_bad_recording_has_low_r2` feeds pure noise, like the unplugged sensor
  of a real bench: the fit must say it is bad.
* `test_analyse_folder(tmp_path)` checks the whole chain, from a file to the
  table. `tmp_path` is provided by pytest: because the test asks for an
  argument with this name, pytest gives it a **new empty temporary folder**,
  so the test can write files without touching your data.

Run them:

``` bash
(sci) $ pytest -q
.....                                                               [100%]
5 passed in 1.06s
```

or, in the notebook:

``` python
import sys
!"{sys.executable}" -m pytest -q
```

Five dots, five tests passed. Commit the module and its tests:

``` bash
(sci) $ git add springlab.py test_springlab.py
(sci) $ git commit -m "Analysis functions and their tests"
```

From now on, run the tests after every change to `springlab.py`.

### Analysing all the recordings

`analyse_folder` loops over the springs. **Measure** how long it takes
(performance lesson):

``` python
import time

from springlab import analyse_folder

start = time.perf_counter()
results = analyse_folder("recordings", springs)
print(f"{time.perf_counter() - start:.2f} s")
# 0.05 s   (approximately)
print(results.head(3).round(3))
#   spring       k  k_err      c   chi2     r2
# 0    S01  20.423  0.014  0.071  0.994  0.959
# 1    S02  12.236  0.023  0.119  1.066  0.930
# 2    S03  16.422  0.011  0.067  0.926  0.967
```

About 1.5 ms per spring: no need to optimize anything, even for thousands of
springs.

### Status of each spring

Now merge the results with the table of Part 1, and compare each spring with
its nominal stiffness:

``` python
table = results.merge(table, on="spring")
table = table.merge(designs[["material", "k_nominal"]], on="material")
table["deviation"] = table["k"] / table["k_nominal"] - 1
table["status"] = "OK"
table.loc[table["deviation"].abs() > table["tolerance"], "status"] = "REJECTED"
table.loc[table["r2"] < 0.8, "status"] = "BAD MEASUREMENT"
print(table["status"].value_counts())
# status
# OK                 28
# REJECTED            7
# BAD MEASUREMENT     1
# Name: count, dtype: int64
```

The rules are applied in order: by default "OK"; "REJECTED" if the deviation
exceeds the tolerance; "BAD MEASUREMENT" if the fit is poor, whatever k,
since it can't be trusted.

### Exercises

**4.1** Which spring is a bad measurement? Look at its k, χ² and R², and plot
its recording. What happened?

<details><summary>Answer</summary>

``` python
print(table.loc[table["status"] == "BAD MEASUREMENT",
                ["spring", "k", "chi2", "r2"]].round(3))
#    spring       k   chi2     r2
# 28    S29  35.592  1.023  0.022
t29, x29 = load_recording("recordings/S29.csv")
plt.plot(t29, x29, ".", markersize=2)
plt.show()
```

S29 is pure noise: no oscillation at all, the sensor was probably unplugged.
Its "stiffness" (35.6 N/m) is meaningless. Note that its χ² is close to 1: the
fit found a tiny oscillation hidden in the noise, which "explains" the data as
well as the noise does. **A good χ² is not enough**: the R² (or the fitted
amplitude compared with the noise) shows that there is no signal. S29 must be
**measured again**, not rejected.
</details>

**4.2** ⋆ The analysis is fast here, but imagine 100 000 recordings per year.
Using what you learned in the performance lesson, how would you speed it up
if needed?

<details><summary>Answer</summary>

Measure first: about 1.5 ms per spring, i.e. 2.5 minutes for 100 000: no need.
If it ever mattered, the recordings are independent: analyse them on several
cores with `concurrent.futures.ProcessPoolExecutor`, one task per file (see
the performance lesson), in a script with the `if __name__ == "__main__":`
guard. And then measure again: reading 100 000 small files may take longer
than the computations.
</details>



Part 5. Investigation: what went wrong?
-------------------------------------------------------------------------------

Seven springs are rejected. The production manager doesn't only want a list:
he wants to know **why**, to fix the production.

### Where are the rejected springs?

``` python
columns = ["spring", "material", "batch", "wire_supplier", "k", "deviation"]
print(table.loc[table["status"] == "REJECTED", columns].round(3))
#    spring  material batch wire_supplier       k  deviation
# 20    S21  titanium    B2     Northwire  15.051     -0.081
# 23    S24  titanium    B2     Northwire  14.739     -0.100
# 24    S25     steel    B2        Wireco  18.948     -0.079
# 26    S27  titanium    B2     Northwire  14.507     -0.114
# 29    S30  titanium    B2     Northwire  15.305     -0.065
# 32    S33  titanium    B2     Northwire  14.679     -0.103
# 35    S36  titanium    B2     Northwire  15.338     -0.063

valid = table[table["status"] != "BAD MEASUREMENT"]
print((100 * valid.pivot_table(values="deviation", index="material",
                               columns="batch", aggfunc="mean")).round(1))
# batch      B1   B2
# material
# bronze    0.5  0.7
# steel    -1.9 -0.2
# titanium  1.1 -8.8
```

Two different problems: **all** the titanium springs of batch B2 are 6 to 11 %
too soft (a systematic problem), and **one** steel spring, S25, is 8 % too
soft (an isolated problem).

### Is the titanium difference real?

With 6 springs per group, could it be chance? A **statistical test** answers:
if the two batches had the same mean stiffness, how likely would such a
difference be? `scipy.stats` provides the classic tests:

``` python
from scipy import stats

titanium = valid[valid["material"] == "titanium"]
b1 = titanium.loc[titanium["batch"] == "B1", "k"]
b2 = titanium.loc[titanium["batch"] == "B2", "k"]
result = stats.ttest_ind(b1, b2)
print(result.statistic, result.pvalue)
# 9.05... 3.9...e-06
result = stats.mannwhitneyu(b1, b2)
print(result.statistic, result.pvalue)
# 36.0 0.0021...
```

The p-values are tiny: the difference is not due to chance. (The t-test
assumes normal distributions; the Mann–Whitney test doesn't, and is a safe
choice for small samples.)

### Measured versus expected

Now compare each measured stiffness with the one **expected from its
measured geometry** (Part 2):

``` python
valid = valid.copy()
valid["k_expected"] = stiffness_from_geometry(
    valid["shear_modulus_GPa"], valid["wire_diameter_mm"],
    valid["coil_diameter_mm"], valid["active_coils"])
for supplier, group in valid.groupby("wire_supplier"):
    plt.plot(group["k_expected"], group["k"], "o", label=supplier)
plt.plot([11, 22], [11, 22], "k--")
plt.xlabel("k expected from the measured geometry (N/m)")
plt.ylabel("k measured (N/m)")
plt.legend()
plt.show()

print((valid["k"] / valid["k_expected"] - 1).abs().max())
# 0.0077...
```

All the springs lie on the diagonal: the measured stiffness agrees with the
geometry within 0.8 %, including the rejected ones. **The springs are not
badly made: they are made of a thinner wire**, from the supplier Northwire
(2.3 % thinner, Part 1, hence about 9 % softer). As for S25, its coil diameter
is 10.21 mm instead of 10.0: 2 % larger, hence about 6 % softer. The
geometry explains everything.

### Can the data find the law by themselves?

We used the formula `k = G d⁴ / (8 D³ n)`. Could we have found it from the
data, as in the SciPy lesson? If `k = C G^α d^β D^δ n^ε`, then taking the
logarithm gives a **linear** relation:

> log k = log C + α log G + β log d + δ log D + ε log n

which least squares can fit:

``` python
data = valid.dropna(subset=["coil_diameter_mm"])
X = np.column_stack([np.log(data["shear_modulus_GPa"]), np.log(data["wire_diameter_mm"]),
                     np.log(data["coil_diameter_mm"]), np.log(data["active_coils"]),
                     np.ones(len(data))])
exponents, *_ = np.linalg.lstsq(X, np.log(data["k"]), rcond=None)
print(exponents[:4].round(2))
# [ 1.    4.03 -2.97 -1.  ]
```

The exponents found by the data are 1, 4, −3 and −1: **the formula of the
helical spring, rediscovered from 34 measurements**. This works because the
production has some natural variation of each parameter: data with no
variation teach nothing.

### Exercises

**5.1** S25 is rejected for a deviation of −7.9 %. Is the measurement precise
enough to be sure? Compare the uncertainty of its k with its distance to the
tolerance.

<details><summary>Answer</summary>

``` python
print(table.loc[table["spring"] == "S25", ["k", "k_err", "k_nominal"]].round(3))
#         k  k_err  k_nominal
# 24  18.948  0.023     20.573
```

The lower limit of the tolerance is 0.95 × 20.57 = 19.54 N/m; S25 is 0.59 N/m
below, i.e. 25 times its uncertainty. Even adding the uncertainty of the mass
(0.5 %, i.e. 0.1 N/m), S25 is clearly out of specifications.
</details>

**5.2** Could the titanium problem come from the **operator** rather than
from the batch? Check it with a pivot table of the deviation by operator,
material and batch.

<details><summary>Answer</summary>

``` python
print(valid.pivot_table(values="deviation", index="operator",
                        columns=["material", "batch"], aggfunc="mean").round(3))
# material bronze         steel        titanium
# batch        B1     B2     B1     B2       B1     B2
# operator
# Ana       0.009  0.023 -0.023  0.011    0.010 -0.094
# Ben       0.001  0.003  0.003 -0.029    0.013 -0.081
```

Both operators measured the same large deviation on titanium B2, and nothing
unusual elsewhere: the problem comes from the batch (its wire), not from the
operator. Checking possible confounding factors makes a conclusion much more
solid.
</details>

**5.3** ⋆ *A little machine learning.* Imagine you didn't know the formula.
Train a random forest (scikit-learn) to predict the deviation from the
production data (wire and coil diameters, batch, operator, supplier,
material), and look at the permutation importance of each feature. Which
feature does it point to?

<details><summary>Answer</summary>

``` python
from sklearn.ensemble import RandomForestRegressor
from sklearn.inspection import permutation_importance

data = valid.dropna(subset=["coil_diameter_mm"])
features = pd.get_dummies(data[["wire_diameter_mm", "coil_diameter_mm", "batch",
                                "operator", "wire_supplier", "material"]], dtype=float)
forest = RandomForestRegressor(n_estimators=300, random_state=0)
forest.fit(features, data["deviation"])
importance = permutation_importance(forest, features, data["deviation"],
                                    n_repeats=10, random_state=0)
print(pd.Series(importance.importances_mean, index=features.columns).sort_values(
          ascending=False).head(3).round(3))
# wire_diameter_mm           1.489
# coil_diameter_mm           0.050
# wire_supplier_Northwire    0.015
# dtype: float64
```

The forest points to the wire diameter, far ahead of everything else, then
the coil diameter: the right causes, found without any physics. It can't give
the formula, though, nor extrapolate outside the data (see the project on
machine learning). Physics and data-driven methods complement each other.
</details>



Part 6. The report, automated and versioned
-------------------------------------------------------------------------------

The analysis is done in a notebook; the **report** must be reproducible in
one command, next month, on the next production. Save this script as
`quality_report.py`:

``` python
"""Quality control report of a production of springs."""

import argparse
import logging

import matplotlib.pyplot as plt
import pandas as pd

from springlab import analyse_folder, stiffness_from_geometry

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")


def add_expectations(results, springs, designs):
    """Merge the results with the springs and their design; add k_nominal and k_expected."""
    table = results.merge(springs, on="spring").merge(
        designs[["material", "shear_modulus_GPa", "active_coils", "tolerance",
                 "wire_diameter_mm", "coil_diameter_mm"]],
        on="material", suffixes=("", "_design"))
    table["k_nominal"] = stiffness_from_geometry(
        table["shear_modulus_GPa"], table["wire_diameter_mm_design"],
        table["coil_diameter_mm_design"], table["active_coils"])
    table["k_expected"] = stiffness_from_geometry(
        table["shear_modulus_GPa"], table["wire_diameter_mm"],
        table["coil_diameter_mm"], table["active_coils"])
    return table


def classify(table, min_r2=0.8):
    """Add the deviation from the nominal stiffness and a status to each spring."""
    table = table.copy()
    table["deviation"] = table["k"] / table["k_nominal"] - 1
    table["status"] = "OK"
    table.loc[table["deviation"].abs() > table["tolerance"], "status"] = "REJECTED"
    table.loc[table["r2"] < min_r2, "status"] = "BAD MEASUREMENT"
    return table


def plot_report(table, filename):
    """Save the deviations per material and batch, and measured vs expected k."""
    valid = table[table["status"] != "BAD MEASUREMENT"]
    fig, axes = plt.subplots(1, 2, figsize=(12, 4.5))
    groups = list(valid.groupby(["material", "batch"]))
    for position, ((material, batch), group) in enumerate(groups):
        axes[0].plot([position] * len(group), 100 * group["deviation"], "o", alpha=0.7)
    axes[0].set_xticks(range(len(groups)), [f"{m}\n{b}" for (m, b), _ in groups])
    axes[0].axhspan(-5, 5, color="green", alpha=0.1, label="tolerance")
    axes[0].set_ylabel("Deviation from nominal k (%)")
    axes[0].legend()
    for supplier, group in valid.groupby("wire_supplier"):
        axes[1].plot(group["k_expected"], group["k"], "o", label=supplier)
    axes[1].plot([11, 22], [11, 22], "k--", linewidth=1)
    axes[1].set_xlabel("k expected from the geometry (N/m)")
    axes[1].set_ylabel("k measured (N/m)")
    axes[1].legend()
    fig.tight_layout()
    fig.savefig(filename, dpi=150)
    plt.close(fig)


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("folder", help="folder with one recording per spring")
    parser.add_argument("springs", help="CSV file describing the springs")
    parser.add_argument("designs", help="CSV file describing the designs")
    parser.add_argument("--output", default="quality_report.xlsx", help="Excel report")
    args = parser.parse_args()

    springs = pd.read_csv(args.springs)
    designs = pd.read_csv(args.designs)
    results = analyse_folder(args.folder, springs)
    logging.info("%d recordings analysed", len(results))
    table = classify(add_expectations(results, springs, designs))

    print(table["status"].value_counts().to_string(), "\n")
    columns = ["spring", "material", "batch", "k", "k_expected", "deviation", "r2", "status"]
    print(table.loc[table["status"] != "OK", columns].round(3).to_string(index=False), "\n")
    valid = table[table["status"] != "BAD MEASUREMENT"]
    summary = valid.pivot_table(values="deviation", index="material",
                                columns="batch", aggfunc="mean")
    print("Mean deviation from nominal (%):")
    print((100 * summary).round(1).to_string())

    with pd.ExcelWriter(args.output) as writer:
        table.round(4).to_excel(writer, sheet_name="Springs", index=False)
        summary.round(4).to_excel(writer, sheet_name="Material x batch")
    plot_report(table, "quality_report.png")
    logging.info("report written in %s and quality_report.png", args.output)


if __name__ == "__main__":
    main()
```

It reuses the steps of Parts 4 and 5, in functions: `add_expectations`
(merges and expected stiffnesses), `classify` (deviations and statuses),
`plot_report` (the two figures). `description=__doc__` reuses the docstring of
the module as help message; `logging` reports what the script does.

``` bash
(sci) $ python quality_report.py recordings springs.csv designs.csv
INFO: 36 recordings analysed
status
OK                 28
REJECTED            7
BAD MEASUREMENT     1

spring material batch      k  k_expected  deviation    r2          status
   S21 titanium    B2 15.051      15.144     -0.081 0.948        REJECTED
   ...
   S29   bronze    B2 35.592      12.095      1.936 0.022 BAD MEASUREMENT
   ...

Mean deviation from nominal (%):
batch      B1   B2
material
bronze    0.5  0.7
steel    -1.9 -0.2
titanium  1.1 -8.8
INFO: report written in quality_report.xlsx and quality_report.png
```

Finally, commit everything, and **tag** the version of the code that produced
the report sent to the manager:

``` bash
(sci) $ git add springlab.py test_springlab.py quality_report.py
(sci) $ git commit -m "Quality report of the first production"
(sci) $ git tag -a report-2026-12 -m "Report sent to the production manager"
```

### What do we tell the production manager?

1. **28 springs are within specifications.**
2. **The 6 titanium springs of batch B2 are rejected**: they are 6 to 11 %
   too soft because their wire, from the supplier Northwire, is 2.3 % thinner
   than designed (and k ∝ d⁴). Action: check the wire of this supplier at
   reception.
3. **S25 is rejected**: its coil diameter is 2 % too large. An isolated
   winding defect.
4. **S29 must be measured again**: the sensor was unplugged.
5. S12's coil diameter was not measured: to complete.

The script gives the numbers, the figures and the flags; the
**interpretation** (a supplier, a winding defect, an unplugged sensor) is your
job as a scientist. Congratulations: you've gone from raw recordings to a
documented, tested, reproducible answer, using every tool of this course!



Part 7. Interacting springs: finding hidden modules
-------------------------------------------------------------------------------

### The question

The springs are now mounted in their final product: a frame holding 30
masses, each hanging on its spring. Small **coupling springs** connect some of
the masses, so that they push and pull each other. The designers grouped the
masses into **modules**, strongly coupled inside, almost independent from
each other, but the assembly documents were lost. Nobody knows how many
modules there are, nor which mass belongs to which.

What we have: during a vibration test, the frame was shaken randomly for 60 s,
and a sensor on each mass recorded its position at 50 Hz. **Can we find the
modules from these recordings alone?** This is a typical problem of
*unsupervised learning*: finding structure in data without knowing the
answer, as when looking for groups of genes, cells, neurons, materials or
patients that behave alike.

The idea: masses of the same module are coupled, so they **move together**.
Their recordings should be correlated.

Save this script as `generate_network.py` and run it. It simulates the frame
(with the step-by-step method of the performance lesson, vectorized over the
30 masses) and saves the recordings, with the sensors listed in a random
order. The truth is saved separately, in `modules_truth.csv`, to check our
result at the very end, something never possible with real data.

``` python
"""Simulate a test frame of 30 masses on springs, coupled in hidden modules."""

import numpy as np
import pandas as pd


def main():
    rng = np.random.default_rng(seed=7)
    sizes = [12, 10, 8]                               # three modules (hidden)
    n = sum(sizes)
    module = np.repeat(np.arange(len(sizes)), sizes)

    m, c, k_ground = 0.2, 0.05, 20.0                  # each mass hangs on its spring
    k_within, k_between = 20.0, 0.05                  # coupling springs (N/m)
    K = np.where(module[:, None] == module[None, :], k_within, k_between)
    K = K * (rng.random((n, n)) < 0.6)                # not all pairs are connected
    K = np.triu(K, 1)
    K = K + K.T                                       # symmetric couplings
    stiffness = np.diag(k_ground + K.sum(axis=1)) - K # stiffness matrix

    # Random shaking of the frame, solved step by step (semi-implicit Euler)
    dt, n_steps, every = 0.002, 30_000, 10            # 60 s, recorded at 50 Hz
    x = np.zeros(n)
    v = np.zeros(n)
    records = []
    for step in range(n_steps):
        force = -stiffness @ x - c * v + rng.normal(0, 0.05, n) / np.sqrt(dt)
        v = v + force / m * dt
        x = x + v * dt
        if step % every == 0:
            records.append(x.copy())
    positions = 1000 * np.array(records)              # in mm, shape (3000, 30)

    # The sensors are listed in a random order: the modules are not visible
    order = rng.permutation(n)
    names = [f"M{i:02d}" for i in range(1, n + 1)]
    time = np.arange(len(records)) * dt * every
    recording = pd.DataFrame(positions[:, order], columns=names)
    recording.insert(0, "time_s", time.round(2))
    recording.to_csv("frame_recording.csv", index=False)
    pd.DataFrame({"mass": names, "module": module[order]}).to_csv("modules_truth.csv",
                                                                    index=False)
    print("Written frame_recording.csv:", recording.shape)


if __name__ == "__main__":
    main()
```

``` bash
(sci) $ python generate_network.py
Written frame_recording.csv: (3000, 31)
```

### Look at the data: correlations

Load the recordings, and arrange them with **one row per mass** (30 rows of
3000 values): the masses are the objects we want to group, and their 3000
positions over time describe them.

``` python
recording = pd.read_csv("frame_recording.csv")
names = recording.columns[1:]                  # M01 ... M30
X = recording[names].T.to_numpy()              # transpose: one row per mass
print(X.shape)
# (30, 3000)

correlation = np.corrcoef(X)                   # 30 x 30 correlations
plt.imshow(correlation, cmap="RdBu_r", vmin=-1, vmax=1)
plt.colorbar(label="correlation")
plt.show()
```

`np.corrcoef` computes the correlation between every pair of rows: 1 for two
masses moving exactly together, 0 for independent ones, −1 for opposite
motions. The matrix shows strong correlations (red) between some pairs, but
in a random order: no structure is visible. With 30 masses, there are 435
pairs: we need methods to make sense of them.

### Principal component analysis (PCA)

Each mass is described by 3000 numbers: impossible to plot. **PCA** finds the
few directions in which the data vary most, the *principal components*, and
describes each mass by its coordinates along them. If the masses form groups,
the first components usually separate them.

First, each recording is **standardized** (mean 0, standard deviation 1), so
that masses are compared by the shape of their motion, not by its amplitude:

``` python
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler

X_std = StandardScaler().fit_transform(X.T).T  # standardize each mass's recording
pca = PCA(n_components=10)
scores = pca.fit_transform(X_std)              # coordinates of the masses
print(scores.shape)
# (30, 10)
print(pca.explained_variance_ratio_.round(3))
# [0.227 0.156 0.047 0.045 0.037 0.035 0.034 0.032 0.031 0.029]
```

(`StandardScaler` standardizes **columns**: we transpose to standardize each
mass, then transpose back.) `explained_variance_ratio_` gives the share of the
variability captured by each component. Two components stand out (23 % and
16 %), then all the others are similar (about 4 %), as noise. Two meaningful
dimensions often means **three groups** (two numbers are enough to tell three
groups apart). Plot the masses in this plane:

``` python
fig, axes = plt.subplots(1, 2, figsize=(11, 4))
axes[0].bar(range(1, 11), pca.explained_variance_ratio_)
axes[0].set_xlabel("Principal component")
axes[0].set_ylabel("Explained variance ratio")
axes[1].scatter(scores[:, 0], scores[:, 1])
for name, (pc1, pc2) in zip(names, scores[:, :2]):
    axes[1].annotate(name, (pc1, pc2), fontsize=7)
axes[1].set_xlabel("PC 1")
axes[1].set_ylabel("PC 2")
plt.show()
```

Three clouds of points appear: three modules, probably.

### k-means: assigning each mass to a group

The eye sees groups; **k-means** finds them. Given a number of groups k, it
places k centres and assigns each point to the nearest one, moving the centres
until it stabilizes. But how many groups? The **silhouette score** measures
how well each point fits its group compared with the next one (1: perfect, 0:
between two groups). Try several values of k, on the two meaningful
components:

``` python
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

for n_clusters in range(2, 9):
    groups = KMeans(n_clusters, n_init=10, random_state=0).fit_predict(scores[:, :2])
    print(n_clusters, round(silhouette_score(scores[:, :2], groups), 3))
# 2 0.664
# 3 0.939
# 4 0.86
# 5 0.772
# 6 0.671
# 7 0.636
# 8 0.592
```

The silhouette is maximal for **3 groups**, and very high (0.94): the
modules are well separated. `n_init=10` runs k-means 10 times from different
random starts and keeps the best result; `random_state` makes it
reproducible.

``` python
labels = KMeans(3, n_init=10, random_state=0).fit_predict(scores[:, :2])
modules = pd.DataFrame({"mass": names, "module": labels})
modules.groupby("module")["mass"].apply(list)
```

The best check is the data themselves: reorder the correlation matrix so that
the masses of the same group are next to each other.

``` python
order = np.argsort(labels, kind="stable")      # masses sorted by group
fig, axes = plt.subplots(1, 2, figsize=(11, 5))
axes[0].imshow(correlation, cmap="RdBu_r", vmin=-1, vmax=1)
axes[0].set_title("original order")
axes[1].imshow(correlation[np.ix_(order, order)], cmap="RdBu_r", vmin=-1, vmax=1)
axes[1].set_title("sorted by module")
plt.show()

same = labels[:, None] == labels[None, :]
off_diagonal = ~np.eye(len(labels), dtype=bool)
print(correlation[same & off_diagonal].mean(), correlation[~same].mean())
# 0.439... 0.011...
```

Three blocks appear on the diagonal: masses of a module are correlated (0.44
on average), masses of different modules are not (0.01). `np.ix_(order,
order)` reorders both the rows and the columns.

### t-SNE: a non-linear map

PCA is **linear**: it projects the data on straight axes. When groups are
arranged in more complicated ways (curved, nested, many groups in many
dimensions), linear projections can mix them. **t-SNE** builds a 2D map where
masses that are similar in the full data stay close, without any linearity
constraint. It is widely used for visualizing complex data (cells in
single-cell biology, for instance):

``` python
from sklearn.manifold import TSNE

embedding = TSNE(n_components=2, perplexity=8, random_state=0).fit_transform(X_std)
plt.scatter(embedding[:, 0], embedding[:, 1], c=labels, cmap="viridis")
plt.title("t-SNE, coloured by the k-means groups")
plt.show()
```

The three groups found by k-means form three separate islands: the two methods
agree. Three warnings about t-SNE, though:

* the **distances** between islands, and their sizes, mean nothing: only the
  neighbourhoods are meaningful;
* the result depends on the **perplexity** (roughly, the number of neighbours
  considered; it must be smaller than the number of points) and on the random
  seed: always try several values (exercise 7.2);
* it is a **visualization** tool: don't base conclusions on t-SNE alone.

(UMAP, from the package `umap-learn`, is a faster alternative, with the same
cautions.)

### Did we find the truth?

Only now, look at the hidden answer. The numbers given to the groups are
arbitrary (our "group 0" may be their "module 2"): the **adjusted Rand index**
compares two groupings independently of the names (1: identical; 0: no better
than chance).

``` python
from sklearn.metrics import adjusted_rand_score

truth = pd.read_csv("modules_truth.csv")
print(adjusted_rand_score(truth["module"], labels))
# 1.0
print(pd.crosstab(truth["module"], labels))
# col_0    0   1   2
# module
# 0       12   0   0
# 1        0  10   0
# 2        0   0   8
```

A perfect match: 3 modules of 12, 10 and 8 masses, recovered from the
recordings alone, without knowing the couplings, nor even the number of
modules.

### Exercises

**7.1** Run k-means on the **standardized recordings themselves**
(`X_std`, 3000 dimensions) instead of the first two principal components.
Compare the adjusted Rand index. Why can PCA help clustering?

<details><summary>Answer</summary>

``` python
raw = KMeans(3, n_init=10, random_state=0).fit_predict(X_std)
print(adjusted_rand_score(truth["module"], raw))
# 1.0
```

Here, both work: the modules are strongly coupled. Now weaken the coupling
inside the modules (`k_within = 4.0` in `generate_network.py`), and redo both:
on the raw recordings, the adjusted Rand index drops to about 0.8, while
k-means on the first principal components still finds the modules exactly.
In 3000 dimensions, most of the variability is noise, spread over all
directions; it blurs the distances between masses. PCA keeps the few
directions that carry the structure and discards the noise: a classic first
step before clustering.
</details>

**7.2** Compute the t-SNE map with perplexities 3, 5, 8 and 15, and apply
k-means (3 groups) to each map. Compare the adjusted Rand indices. What do you
conclude?

<details><summary>Answer</summary>

``` python
for perplexity in [3, 5, 8, 15]:
    emb = TSNE(n_components=2, perplexity=perplexity, random_state=0).fit_transform(X_std)
    groups = KMeans(3, n_init=10, random_state=0).fit_predict(emb)
    print(perplexity, round(adjusted_rand_score(truth["module"], groups), 2))
# 3 1.0
# 5 0.79
# 8 1.0
# 15 1.0
```

With a perplexity of 5, the map splits a module in two, and the groups found
on it are wrong. t-SNE maps can change a lot with their parameters: use them
to look at the data, check them against other methods, and never trust a
single run.
</details>

**7.3** *Hierarchical clustering.* Another classic method, in SciPy: start
with each mass alone, and merge step by step the closest groups. Use the
distance `1 − correlation`, draw the **dendrogram** (the tree of merges), and
cut it into 3 groups.

<details><summary>Answer</summary>

``` python
from scipy.cluster import hierarchy
from scipy.spatial.distance import squareform

distance = 1 - correlation
tree = hierarchy.linkage(squareform(distance, checks=False), method="average")
hierarchy.dendrogram(tree, labels=list(names))
plt.show()
groups_h = hierarchy.fcluster(tree, t=3, criterion="maxclust")
print(adjusted_rand_score(truth["module"], groups_h))
# 1.0
```

`squareform` converts the square matrix of distances into the compact form
expected by `linkage`. The dendrogram shows three branches that merge only at
large distances: the modules. Its advantage: it shows the structure at every
scale (modules, sub-modules...) without choosing k in advance.
</details>

**7.4** ⋆ Make the problem harder: in `generate_network.py`, use 6 modules
(`sizes = [6, 6, 5, 5, 4, 4]`), run it again, and redo the analysis. What do
the explained variances, the silhouette scores and the dendrogram suggest?
Is the number of modules still obvious?

<details><summary>Answer</summary>

The explained variances decrease more gradually, and the silhouette scores of
6 and 7 groups are close (0.858 and 0.898 on the first two components): the
"best" k is no longer clear-cut. With more modules, two principal components
are not enough to separate them all; use more components (5 for 6 groups),
compare several criteria (silhouette, dendrogram, block structure of the
reordered correlation matrix), and, above all, check with the physics or the
experiment when you can. Unsupervised methods propose structures; the
scientist decides whether they are real.
</details>



Going further
-------------------------------------------------------------------------------

**1.** Add a column `n_sigma` to the table: the distance of each spring to the
nearest tolerance limit, in units of its uncertainty `k_err`. Which springs
are close to a limit (less than 3 σ)?

<details><summary>Answer</summary>

``` python
low = table["k_nominal"] * (1 - table["tolerance"])
high = table["k_nominal"] * (1 + table["tolerance"])
distance = np.minimum((table["k"] - low).abs(), (high - table["k"]).abs())
table["n_sigma"] = distance / table["k_err"]
print(table.loc[table["n_sigma"] < 3, ["spring", "k", "k_err", "n_sigma"]])
```

For springs within a few σ of a limit, the decision is uncertain: a second
measurement is the honest answer.
</details>

**2.** Add a test to `test_springlab.py` checking that `classify` (in
`quality_report.py`) gives the status "BAD MEASUREMENT" to a spring with a
low R², even if its deviation is small.

<details><summary>Answer</summary>

``` python
from quality_report import classify


def test_classify_bad_measurement_wins():
    table = pd.DataFrame({"k": [20.5], "k_nominal": [20.57], "tolerance": [0.05],
                          "r2": [0.1]})
    assert classify(table).loc[0, "status"] == "BAD MEASUREMENT"
```

The order of the rules in `classify` matters: a test protects it against an
inattentive modification.
</details>

**3.** The next production arrives with 300 springs. What do you need to
change in the code to produce its report?

<details><summary>Answer</summary>

Nothing: put its recordings in a folder, its description in a CSV file, and
run `python quality_report.py new_recordings new_springs.csv designs.csv`.
This is the whole point of the script, the tests and the tag: the analysis is
a **tool**, not a one-shot notebook.
</details>



Resources
-------------------------------------------------------------------------------

* [**10 minutes to pandas**](https://pandas.pydata.org/docs/user_guide/10min.html)
  and the [**pandas getting started tutorials**](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html).
* [**scipy.stats**](https://docs.scipy.org/doc/scipy/reference/stats.html):
  statistical tests and distributions.
* [**Good enough practices in scientific computing**](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510),
  G. Wilson et al., PLOS Computational Biology, 2017.
* [**How to transform code into scientific contribution**](https://www.frontiersin.org/articles/10.3389/fninf.2017.00069/full),
  N. P. Rougier and F. Benureau, Frontiers in Neuroinformatics, 2018.
* The [**project examples**](project_examples.md) of the advanced part, to
  practise on other topics.

<br/><br/>
---

Copyright © 2026 [Pascal Helson](https://sites.google.com/view/page-pers-phelson) •
Released under a [CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.

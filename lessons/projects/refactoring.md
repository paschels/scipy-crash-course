# Project: from a messy script to a clean, fast tool
**Pascal Helson** - [pascal.helson@u-bordeaux.fr](mailto:pascal.helson@u-bordeaux.fr)  
A project of the scientific Python crash course, advanced part.  
This work is licensed under [Creative Commons Attribution 4.0 International
License](http://creativecommons.org/licenses/by/4.0/).


Objectives
-------------------------------------------------------------------------------

Many of us learned Python on our own, from examples and copy-paste. The
result: scripts that work, but that nobody (including us, three months later)
dares to modify, that are slow, and that silently break when the data change.
This project starts from such a script, a real-life style analysis of
bacterial growth curves, and turns it step by step into a clean tool,
**without changing its results**:

* reading code critically, and **keeping a reference** of its results;
* extracting **functions**, with docstrings;
* a **regression test**, to prove that nothing changed;
* **vectorizing** the slow parts (80 times faster);
* a proper **command-line** interface, with logging;
* and only then, fixing a bug **knowingly**.

**Prerequisites**: the lessons on performance (10) and Git (11).
**Duration**: about 2 h.


Before you start
-------------------------------------------------------------------------------

Create a folder for the project, make it a Git repository (`git init`), and
save this script as `generate_plates.py`. It creates the growth curves of a
96-well plate reader experiment (60 wells, three strains): optical density
(OD600) measured every 6 minutes for 24 hours.

``` python
"""Generate fake bacterial growth curves measured by a plate reader."""

from pathlib import Path

import numpy as np
import pandas as pd

rng = np.random.default_rng(seed=9)
folder = Path("growth_curves")
folder.mkdir(exist_ok=True)
t = np.arange(0, 24, 0.1)                                   # hours, every 6 minutes
conditions = []
for well in range(1, 61):
    strain = ["wild type", "mutant A", "mutant B"][(well - 1) % 3]
    rate = {"wild type": 0.9, "mutant A": 0.6, "mutant B": 1.1}[strain] * rng.normal(1, 0.05)
    lag = {"wild type": 2.0, "mutant A": 3.5, "mutant B": 2.5}[strain] * rng.normal(1, 0.1)
    od_max = rng.normal(1.2, 0.05)
    # Gompertz growth model
    od = 0.05 + od_max * np.exp(-np.exp(rate * np.e / od_max * (lag - t) + 1))
    od = od + rng.normal(0, 0.005, t.size)
    pd.DataFrame({"time_h": t.round(1), "od600": od.round(4)}).to_csv(
        folder / f"well_{well:02d}.csv", index=False)
    conditions.append({"well": f"well_{well:02d}", "strain": strain})
pd.DataFrame(conditions).to_csv("plate_layout.csv", index=False)
print("Written 60 growth curves and plate_layout.csv")
```

Here is the script you inherited from a former colleague. Save it as
`messy_analysis.py`:

``` python
# analysis of growth curves - version 3 (final) (really final)
import pandas as pd
import numpy as np
import os
import matplotlib.pyplot as plt

folder = "C:/Users/me/Desktop/manip_juin/growth_curves"
folder = "growth_curves"
layout = pd.read_csv("plate_layout.csv")
res = pd.DataFrame()
for f in sorted(os.listdir(folder)):
    df = pd.read_csv(folder + "/" + f)
    w = f.replace(".csv", "")
    # growth rate = max slope of ln(OD) over 1h windows
    best = 0
    for i, row in df.iterrows():
        if i + 10 < len(df):
            x = df["time_h"][i:i+10]
            y = np.log(df["od600"][i:i+10])
            s = np.polyfit(x, y, 1)[0]
            if s > best:
                best = s
    # final OD = mean of the last 10 points
    tot = 0
    for i, row in df.iterrows():
        if i >= len(df) - 10:
            tot = tot + row["od600"]
    final = tot / 10
    # lag time = first time where OD > 2 x initial OD
    lag = None
    for i, row in df.iterrows():
        if row["od600"] > 2 * df["od600"][0] and lag == None:
            lag = row["time_h"]
    strain = layout[layout["well"] == w]["strain"].values[0]
    res = pd.concat([res, pd.DataFrame({"well": [w], "strain": [strain], "rate": [best], "final_od": [final], "lag": [lag]})])
res.to_csv("results.csv", index=False)
print(res.groupby("strain").mean(numeric_only=True))
plt.figure()
for s in res["strain"].unique():
    plt.hist(res[res["strain"] == s]["rate"], label=s, alpha=0.5)
plt.legend()
plt.savefig("rates.png")
```

> **Copying the examples**: results are shown as comments. A notebook cell
> only displays the value of its last line.


Step 1: run it, and keep the reference
-------------------------------------------------------------------------------

Before changing anything, run the script and **save its results**: they are
our reference. Whatever we change, the results must stay the same (until we
decide otherwise).

``` bash
(sci) $ python generate_plates.py
(sci) $ python messy_analysis.py
               rate  final_od   lag
strain
mutant A   2.085040  1.230930  3.48
mutant B   3.122832  1.256957  2.48
wild type  2.756859  1.253099  2.00
(sci) $ cp results.csv results_reference.csv          # copy on Windows
(sci) $ git add generate_plates.py messy_analysis.py plate_layout.csv results_reference.csv
(sci) $ git commit -m "Original analysis and its reference results"
```

It takes about 3.5 seconds for 60 wells. Now read it carefully. Try to list
its problems before reading the answer.

<details><summary>Answer</summary>

* **Hard-coded paths** (`folder = "C:/Users/me/..."`, immediately overwritten):
  the script only runs on one computer, in one folder.
* **No functions**: impossible to reuse a computation (e.g. the growth rate)
  elsewhere, or to test it.
* **Unclear names**: `res`, `tot`, `best`, `w`, `s`, `f`...
* **Slow loops**: `iterrows` loops over rows, and a `polyfit` per window
  (13 800 fits in total).
* **Fragile logic**: `lag == None` (should be `is None`), a lag time that
  depends on the first measured point only (noisy), the last window skipped
  by `i + 10 < len(df)`.
* **Growing a DataFrame** with `pd.concat` in a loop: slow and convoluted.
* **No checks**: what if a well never grows, or a file is corrupted?
</details>


Step 2: extract functions
-------------------------------------------------------------------------------

The script computes three things for each curve: the maximal growth rate
(largest slope of ln(OD) on 10-point windows), the final OD (mean of the last
10 points), and the lag time (first time the OD exceeds twice the initial OD).
Each becomes a **function**, with a docstring, in a module `growth.py`:

``` python
"""Analysis of bacterial growth curves measured by a plate reader."""

from pathlib import Path

import numpy as np
import pandas as pd
from numpy.lib.stride_tricks import sliding_window_view


def max_growth_rate(t, od, window=10):
    """Maximal specific growth rate (1/h): the largest slope of ln(OD).

    The slope is computed by least squares on every window of `window`
    consecutive points, all at once (no loop).
    """
    x = sliding_window_view(t, window)[:-1]          # same windows as the original script
    y = sliding_window_view(np.log(od), window)[:-1]
    x_centered = x - x.mean(axis=1, keepdims=True)
    y_centered = y - y.mean(axis=1, keepdims=True)
    slopes = (x_centered * y_centered).sum(axis=1) / (x_centered ** 2).sum(axis=1)
    return max(slopes.max(), 0.0)


def final_od(od, n_points=10):
    """Final optical density: mean of the last points."""
    return od[-n_points:].mean()


def lag_time(t, od, factor=2):
    """First time (h) at which the OD exceeds `factor` times the initial OD (NaN if never)."""
    above = np.flatnonzero(od > factor * od[0])
    return t[above[0]] if above.size else np.nan


def analyse_curve(filename):
    """Read one growth curve and return its well name and its three measures."""
    data = pd.read_csv(filename)
    t, od = data["time_h"].to_numpy(), data["od600"].to_numpy()
    return {"well": Path(filename).stem, "rate": max_growth_rate(t, od),
            "final_od": final_od(od), "lag": lag_time(t, od)}


def analyse_folder(folder, layout):
    """Analyse all the curves of a folder, and add the strain of each well."""
    rows = [analyse_curve(f) for f in sorted(Path(folder).glob("*.csv"))]
    results = pd.DataFrame(rows).merge(layout, on="well")
    return results[["well", "strain", "rate", "final_od", "lag"]]
```

Some choices, compared with the original:

* each function takes **arrays** and returns a number: no file, no global
  variable. It can be tested alone;
* `lag_time` returns `NaN` when the OD never doubles, instead of `None`,
  which pandas handles naturally;
* `analyse_folder` builds the table **once**, from a list of dictionaries,
  and gets the strains with a `merge` (pandas lesson);
* `max_growth_rate` is **vectorized**: see step 4.

Note the comment in `max_growth_rate`: `[:-1]` drops the last window,
**exactly like the original script**. We don't fix anything yet: first, the
same results.


Step 3: prove that nothing changed
-------------------------------------------------------------------------------

A **regression test** compares the new results with the reference.
`pd.testing.assert_frame_equal` compares two tables, with a tolerance for
floating-point numbers. Add unit tests for each function, in
`test_growth.py`:

``` python
"""Tests for growth.py."""

import numpy as np
import pandas as pd
import pytest

from growth import analyse_folder, final_od, lag_time, max_growth_rate


def test_growth_rate_of_an_exponential():
    t = np.arange(0, 5, 0.1)
    od = 0.05 * np.exp(0.8 * t)                 # constant rate: 0.8 per hour
    assert max_growth_rate(t, od) == pytest.approx(0.8)


def test_no_growth_gives_zero_rate():
    t = np.arange(0, 5, 0.1)
    od = np.full(t.size, 0.3)
    assert max_growth_rate(t, od) == 0


def test_final_od():
    od = np.r_[np.zeros(20), np.full(10, 1.5)]
    assert final_od(od) == 1.5


def test_lag_time():
    t = np.arange(10.0)
    od = np.array([1, 1, 1, 1.5, 2.5, 3, 4, 5, 6, 7.0])
    assert lag_time(t, od) == 4.0
    assert np.isnan(lag_time(t, np.ones(10)))


def test_same_results_as_the_original_script():
    """Regression test: the new code must reproduce the reference results."""
    layout = pd.read_csv("plate_layout.csv")
    new = analyse_folder("growth_curves", layout)
    reference = pd.read_csv("results_reference.csv")
    pd.testing.assert_frame_equal(new, reference, check_exact=False, rtol=1e-9)
```

``` bash
(sci) $ pytest
...
test_growth.py .....                                                     [100%]
```

All tests pass: the refactored code gives the same results as the original,
to 9 significant digits. Commit!

``` bash
(sci) $ git add growth.py test_growth.py
(sci) $ git commit -m "Extract functions, with tests"
```


Step 4: where did the time go?
-------------------------------------------------------------------------------

Before optimizing, measure. The profiler `cProfile` lists the time spent in
each function:

``` bash
(sci) $ python -m cProfile -s cumtime messy_analysis.py | head -20
#    ncalls  tottime  percall  cumtime  percall filename:lineno(function)
#     57076    0.288    0.000    1.989    0.000 series.py:369(__init__)
#     43380    0.083    0.000    1.694    0.000 frame.py:1538(iterrows)
#     13800    0.170    0.000    1.386    0.000 _polynomial_impl.py:460(polyfit)
# ...
```

(Exact numbers vary.) The time goes into `iterrows`, which creates a pandas
Series for each row, and into the 13 800 calls to `polyfit`.

The vectorized `max_growth_rate` removes both. `sliding_window_view` creates,
**without copying**, a 2D view of all the 10-point windows (one per row);
the slope of a least squares line is `cov(x, y) / var(x)`, computed for all
windows at once with sums along `axis=1`:

``` python
import time

import pandas as pd

from growth import analyse_folder

start = time.perf_counter()
results = analyse_folder("growth_curves", pd.read_csv("plate_layout.csv"))
print(time.perf_counter() - start, "s")
# 0.04 s   (approximately; the original: 3.4 s)
```

About **80 times faster**, with the same results: the regression test
guarantees it.


Step 5: a clean command-line tool
-------------------------------------------------------------------------------

The script itself now only reads the arguments, calls the functions, and
writes the outputs. Save it as `growth_report.py`:

``` python
"""Summarize the growth curves of a plate: one line per well, means per strain."""

import argparse
import logging

import matplotlib.pyplot as plt
import pandas as pd

from growth import analyse_folder

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")


def plot_rates(results, filename):
    """Save a histogram of the growth rates, one colour per strain."""
    fig, ax = plt.subplots()
    for strain, group in results.groupby("strain"):
        ax.hist(group["rate"], label=strain, alpha=0.5)
    ax.set_xlabel("Maximal growth rate (1/h)")
    ax.legend()
    fig.savefig(filename, dpi=150)
    plt.close(fig)


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("folder", help="folder of growth curves (CSV: time_h, od600)")
    parser.add_argument("layout", help="CSV file: well, strain")
    parser.add_argument("--output", default="results.csv", help="results file")
    parser.add_argument("--plot", default="rates.png", help="figure file")
    args = parser.parse_args()

    layout = pd.read_csv(args.layout)
    results = analyse_folder(args.folder, layout)
    logging.info("%d wells analysed", len(results))
    if results["lag"].isna().any():
        logging.warning("no growth detected in: %s",
                        ", ".join(results.loc[results["lag"].isna(), "well"]))
    results.to_csv(args.output, index=False)
    print(results.groupby("strain")[["rate", "final_od", "lag"]].mean())
    plot_rates(results, args.plot)


if __name__ == "__main__":
    main()
```

* `description=__doc__` reuses the docstring of the module as the help
  message;
* the standard module `logging` reports what happens (`INFO`) and what is
  suspicious (`WARNING`): unlike `print`, the level of detail can be changed
  in one place, and messages can be sent to a file;
* every path is an argument: the tool runs on any data, in any folder.

``` bash
(sci) $ python growth_report.py growth_curves plate_layout.csv
INFO: 60 wells analysed
               rate  final_od   lag
strain
mutant A   2.085040  1.230930  3.48
mutant B   3.122832  1.256957  2.48
wild type  2.756859  1.253099  2.00
(sci) $ python growth_report.py -h
```

Commit, and delete `messy_analysis.py` (Git keeps it in the history).


Going further
-------------------------------------------------------------------------------

**1.** Now that the code is tested and readable, **fix** the lag time: it
compares the OD with the first point only, which is noisy. Use the mean of
the first 5 points instead. How many wells change? What happens to the
regression test, and what should you do?

<details><summary>Answer</summary>

``` python
def lag_time(t, od, factor=2, n_start=5):
    """First time (h) at which the OD exceeds `factor` times the initial OD
    (mean of the first `n_start` points); NaN if never."""
    above = np.flatnonzero(od > factor * od[:n_start].mean())
    return t[above[0]] if above.size else np.nan
```

21 wells of 60 change, by one time step (0.1 h), and the spread of the lag
times within each strain decreases slightly. The regression test now
**fails**: this is expected, since we changed the results **on purpose**.
Check that the differences are the expected ones, then regenerate the
reference and commit both with a clear message ("Compute the lag time from
the mean of the first 5 points"). A regression test doesn't forbid changes:
it forbids **unnoticed** changes.
</details>

**2.** A file of the plate is corrupted (create one: an empty
`growth_curves/well_99.csv`). What happens? Make `analyse_folder` skip
unreadable files with a warning, instead of crashing.

<details><summary>Answer</summary>

With an empty file, `pd.read_csv` raises `EmptyDataError` and the whole
analysis stops. In `analyse_folder`:

``` python
import logging

def analyse_folder(folder, layout):
    """Analyse all the curves of a folder, and add the strain of each well."""
    rows = []
    for filename in sorted(Path(folder).glob("*.csv")):
        try:
            rows.append(analyse_curve(filename))
        except Exception as error:
            logging.warning("skipping %s: %s", filename.name, error)
    results = pd.DataFrame(rows).merge(layout, on="well")
    return results[["well", "strain", "rate", "final_od", "lag"]]
```

Skipping is right for a batch analysis, **as long as it is reported**: a
silent skip would be worse than a crash. Add a test with a corrupted file in
a temporary folder (`tmp_path`).
</details>

**3.** The original script skipped the last window of each curve
(`i + 10 < len(df)`). Is it a bug? Does it matter here?

<details><summary>Answer</summary>

It is an off-by-one error: the condition should be `i + 10 <= len(df)`. Here
it doesn't matter, since the maximal growth rate is reached in the middle of
the curve, never in the last hour. Fix it anyway (remove `[:-1]` in
`max_growth_rate`): the regression test will tell you that no result changed,
which is a good way to **check** that it didn't matter.
</details>


Resources
-------------------------------------------------------------------------------

* [**Good enough practices in scientific computing**](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510),
  G. Wilson et al., PLOS Computational Biology, 2017.
* [**The Python profilers**](https://docs.python.org/3/library/profile.html)
  and [**logging HOWTO**](https://docs.python.org/3/howto/logging.html) in the
  official documentation.
* [**Refactoring**](https://refactoring.com/), by Martin Fowler: the reference
  on improving existing code step by step.
* The lessons [**Performance**](10_performance.md) and [**Git**](11_git.md) of
  this course.

<br/><br/>
---

Copyright © 2026 [Pascal Helson](https://sites.google.com/view/page-pers-phelson) •
Released under a [CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.

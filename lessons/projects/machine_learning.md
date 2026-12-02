# Project: a first machine learning model for your data
**Pascal Helson** - [pascal.helson@u-bordeaux.fr](mailto:pascal.helson@u-bordeaux.fr)  
A project of the scientific Python crash course, advanced part.  
This work is licensed under [Creative Commons Attribution 4.0 International
License](http://creativecommons.org/licenses/by/4.0/).


Objectives
-------------------------------------------------------------------------------

"AI" approaches are increasingly used to explore experimental data: predict a
property from the conditions of an experiment, and suggest the next
experiments to do. Before deep learning, the essential tools and, above all,
the essential **traps** can be learned with [scikit-learn], the reference
library of classical machine learning in Python. In this project, a lab of
materials chemistry has synthesized 300 samples of a solid electrolyte, in 30
batches, and measured their ionic conductivity. You will:

* prepare the data for a model (pandas);
* train and compare models, starting with a **baseline**;
* evaluate them **honestly** (test set, cross-validation by batch);
* interpret them (which parameters matter?);
* use them to **suggest** new experiments, and see where they fail.

**Prerequisites**: pandas and the lessons of the advanced part.
**Duration**: about 2 h.


Before you start
-------------------------------------------------------------------------------

Install scikit-learn in the course environment, from a terminal:

``` bash
(sci) $ conda install scikit-learn
```

Then save this script as `generate_materials.py` and run it. Each sample has
a composition `x` (fraction of a substituted element), a sintering
temperature and duration, a dopant, and its conductivity (in log10 of S/cm).
The rules of the "physics" are hidden inside: the model has to find them.

``` python
"""Generate a fake database of synthesized materials and their conductivity."""

import numpy as np
import pandas as pd

rng = np.random.default_rng(seed=3)
rows = []
for batch in range(1, 31):                     # 30 synthesis batches
    batch_effect = rng.normal(0, 0.4)          # each batch is slightly different
    dopant = rng.choice(["none", "Mg", "Al"])
    for sample in range(10):
        x = rng.uniform(0, 0.5)                # fraction of substituted element
        temperature = rng.uniform(700, 1100)   # sintering temperature (°C)
        duration = rng.uniform(1, 12)          # sintering time (h)
        log_sigma = (-6 + 8 * x - 10 * x**2                    # optimum near x = 0.4
                     - ((temperature - 950) / 120) ** 2        # optimum near 950 °C
                     + 0.4 * np.log(duration)
                     + {"none": 0, "Mg": 0.5, "Al": -0.3}[dopant]
                     + batch_effect + rng.normal(0, 0.1))
        rows.append({"batch": f"B{batch:02d}", "x": round(x, 3),
                     "temperature": round(temperature), "duration": round(duration, 1),
                     "dopant": dopant, "log_conductivity": round(log_sigma, 3)})
pd.DataFrame(rows).to_csv("materials.csv", index=False)
print("Written materials.csv with", len(rows), "samples")
```

> **Copying the examples**: results are shown as comments. A notebook cell
> only displays the value of its last line.


Step 1: look at the data
-------------------------------------------------------------------------------

``` python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

df = pd.read_csv("materials.csv")
df.head(3)
#   batch      x  temperature  duration dopant  log_conductivity
# 0   B01  0.401          933       2.0   none            -3.852
# ...
df["dopant"].value_counts()

fig, axes = plt.subplots(1, 3, figsize=(12, 3.5), sharey=True)
for ax, column in zip(axes, ["x", "temperature", "duration"]):
    ax.scatter(df[column], df["log_conductivity"], s=8)
    ax.set_xlabel(column)
axes[0].set_ylabel("log10 conductivity")
```

**Always start by looking.** The temperature seems to have an optimum, the
composition too, but the clouds are wide: several parameters act at the same
time. A model will try to disentangle them.


Step 2: prepare the data
-------------------------------------------------------------------------------

scikit-learn works with a table of numbers `X` (one row per sample, one
column per **feature**) and the quantity to predict `y` (the **target**).
The dopant is a text category: it is converted into 0/1 columns (*one-hot
encoding*). Create the module `materials_ml.py`:

``` python
"""Predict the conductivity of materials from their synthesis parameters."""

import pandas as pd
from sklearn.ensemble import RandomForestRegressor
from sklearn.linear_model import LinearRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

FEATURES = ["x", "temperature", "duration", "dopant"]
TARGET = "log_conductivity"


def prepare(df):
    """Return the feature matrix X (dopant one-hot encoded) and the target y."""
    X = pd.get_dummies(df[FEATURES], columns=["dopant"], dtype=float)
    return X, df[TARGET]


def make_models(seed=0):
    """Return the models to compare, by name."""
    return {
        "linear": make_pipeline(StandardScaler(), LinearRegression()),
        "random forest": RandomForestRegressor(n_estimators=300, random_state=seed),
    }
```

``` python
from materials_ml import make_models, prepare

X, y = prepare(df)
X.columns.tolist()
# ['x', 'temperature', 'duration', 'dopant_Al', 'dopant_Mg', 'dopant_none']
```

`make_models` returns two models: a **linear regression** (with the features
standardized first, in a *pipeline*), and a **random forest**, a set of 300
decision trees whose predictions are averaged, able to learn non-linear
effects. `random_state` makes the results reproducible.


Step 3: train and evaluate
-------------------------------------------------------------------------------

The golden rule: **evaluate a model on data it has never seen**. We keep 25 %
of the samples aside, as a test set. And we always compare with a
**baseline**, a model that predicts the mean of the training data: any useful
model must do better.

``` python
from sklearn.dummy import DummyRegressor
from sklearn.metrics import mean_absolute_error, r2_score
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25,
                                                    random_state=0)
models = {"baseline": DummyRegressor(), **make_models()}
for name, model in models.items():
    model.fit(X_train, y_train)                 # learn
    predicted = model.predict(X_test)           # predict unseen samples
    print(f"{name:14s} MAE {mean_absolute_error(y_test, predicted):.3f}"
          f"  R2 {r2_score(y_test, predicted):.3f}")
# baseline       MAE 1.165  R2 -0.032
# linear         MAE 0.632  R2 0.661
# random forest  MAE 0.399  R2 0.861
```

All models share the same two methods: `fit` (learn from the training data)
and `predict`. The mean absolute error (MAE) is in the unit of the target:
the random forest predicts the log of the conductivity within 0.4 on average,
3 times better than the baseline. The linear model can't represent the
optima.

Plot the predictions against the truth:

``` python
forest = models["random forest"]
plt.scatter(y_test, forest.predict(X_test))
plt.plot([-9, -2], [-9, -2], "k--")
plt.xlabel("measured")
plt.ylabel("predicted")
```


Step 4: an honest evaluation
-------------------------------------------------------------------------------

One test set is one draw: with another split, the score would differ.
**Cross-validation** repeats the process: the data are cut into 5 parts, each
used in turn as test set.

There is a subtler trap. Samples of the same **batch** share conditions that
the model doesn't see (the same precursors, the same furnace day...). With a
random split, samples of a batch are both in the training and the test sets:
the model is evaluated on batches it already knows. But the real question is:
how good is it for a **new** batch? `GroupKFold` keeps each batch entirely on
one side:

``` python
from sklearn.model_selection import GroupKFold, KFold, cross_val_score

for name, cv, groups in [("random folds", KFold(5, shuffle=True, random_state=0), None),
                         ("by batch", GroupKFold(5), df["batch"])]:
    scores = -cross_val_score(forest, X, y, cv=cv, groups=groups,
                              scoring="neg_mean_absolute_error")
    print(f"{name:13s} MAE {scores.mean():.3f}  per fold {scores.round(2)}")
# random folds  MAE 0.390  per fold [0.39 0.37 0.47 0.38 0.34]
# by batch      MAE 0.405  per fold [0.4  0.31 0.45 0.31 0.56]
```

Here the difference is small, but the folds by batch vary a lot (0.31 to
0.56): some batches are much harder to predict. With strong batch effects,
or repeated measurements of the same sample, random splits can be
**very** optimistic. Always split the way the model will be used.
(`scoring="neg_mean_absolute_error"` gives negative values, so that "higher
is better": hence the minus sign.)


Step 5: what did the model learn?
-------------------------------------------------------------------------------

**Permutation importance**: shuffle one feature in the test set, and see how
much the error grows. A feature the model doesn't use can be shuffled without
harm.

``` python
from sklearn.inspection import permutation_importance

importance = permutation_importance(forest, X_test, y_test, n_repeats=10,
                                    random_state=0)
pd.Series(importance.importances_mean, index=X.columns).sort_values(ascending=False).round(3)
# temperature    1.248
# x              0.185
# dopant_Mg      0.062
# duration       0.053
# dopant_Al      0.006
# dopant_none   -0.002
```

The temperature dominates, then the composition; the Mg dopant helps. Compare
with the hidden rules of the generator: the model found the main effects.
Importance is about the **model**, not necessarily about causes: correlated
features share their importance.


Step 6: suggest the next experiments
-------------------------------------------------------------------------------

Train the model on all the data, then predict a grid of candidate
experiments, and rank them:

``` python
forest.fit(X, y)
candidates = pd.DataFrame(
    [(x, temperature, 12.0, dopant)
     for x in np.linspace(0, 0.5, 11)
     for temperature in range(700, 1101, 50)
     for dopant in ["none", "Mg", "Al"]],
    columns=["x", "temperature", "duration", "dopant"])
candidates["log_conductivity"] = 0                     # unknown, not used
X_candidates, _ = prepare(candidates)
candidates["predicted"] = forest.predict(X_candidates[X.columns])
candidates.sort_values("predicted", ascending=False).head(3).round(3)
#         x  temperature  duration dopant  log_conductivity  predicted
# 259  0.45          950      12.0     Mg                 0     -2.904
# 232  0.40          950      12.0     Mg                 0     -2.941
# 205  0.35          950      12.0     Mg                 0     -2.950
```

`X_candidates[X.columns]` puts the columns in the same order as during
training. The model suggests x ≈ 0.4, 950 °C, Mg: close to the true optimum
of the generator. In a real study, these suggestions are tested in the lab,
added to the data, and the model retrained: an *active learning* loop.


Step 7: tests
-------------------------------------------------------------------------------

Machine learning code is tested like any code. We can't test that a model is
"right", but we can test that the data are prepared as expected, that the
model does much better than the baseline, and that results are reproducible
(same `random_state`, same predictions). Create `test_materials_ml.py`:

``` python
"""Tests for materials_ml.py."""

import numpy as np
import pandas as pd
from sklearn.dummy import DummyRegressor
from sklearn.model_selection import GroupKFold, cross_val_score

from materials_ml import make_models, prepare


def test_prepare_encodes_the_dopant():
    df = pd.DataFrame({"x": [0.1, 0.2], "temperature": [900, 950],
                       "duration": [2.0, 4.0], "dopant": ["Mg", "none"],
                       "log_conductivity": [-4.0, -5.0]})
    X, y = prepare(df)
    assert X["dopant_Mg"].tolist() == [1.0, 0.0]
    assert y.tolist() == [-4.0, -5.0]


def test_forest_beats_the_baseline():
    df = pd.read_csv("materials.csv")
    X, y = prepare(df)
    cv, groups = GroupKFold(5), df["batch"]
    baseline = -cross_val_score(DummyRegressor(), X, y, cv=cv, groups=groups,
                                scoring="neg_mean_absolute_error").mean()
    forest = -cross_val_score(make_models()["random forest"], X, y, cv=cv,
                              groups=groups, scoring="neg_mean_absolute_error").mean()
    assert forest < 0.5 * baseline


def test_results_are_reproducible():
    df = pd.read_csv("materials.csv")
    X, y = prepare(df)
    predictions = [make_models(seed=1)["random forest"].fit(X, y).predict(X[:5])
                   for _ in range(2)]
    assert np.array_equal(predictions[0], predictions[1])
```

``` bash
(sci) $ pytest
...
test_materials_ml.py ...                                                 [100%]
```

The second test is a safety net: if a change in the data preparation breaks
the model (a column shifted, a unit changed...), its error will jump, and the
test will fail.


Going further
-------------------------------------------------------------------------------

**1.** How much data does the model need? Train the random forest on the
first 20, 50, 100 and 225 training samples, and compute the test MAE each
time.

<details><summary>Answer</summary>

``` python
for n in [20, 50, 100, 225]:
    model = make_models()["random forest"]
    model.fit(X_train[:n], y_train[:n])
    print(n, round(mean_absolute_error(y_test, model.predict(X_test)), 3))
# 20 0.687
# 50 0.399
# 100 0.418
# 225 0.399
```

The error drops quickly, then stops improving: beyond about 50 samples, the
remaining error comes from the noise and the batch effects, that no amount
of data of this kind can remove. A *learning curve* like this tells whether
more experiments are worth it.
</details>

**2.** Ask the model for samples **outside** the range of the data: x = 0.8
and x = 1.0 (at 950 °C, 12 h, Mg). The true values (from the generator) are
−4.5 and −6.5. What does the model predict? Why?

<details><summary>Answer</summary>

``` python
new = pd.DataFrame({"x": [0.4, 0.8, 1.0], "temperature": 950, "duration": 12.0,
                    "dopant_Al": 0.0, "dopant_Mg": 1.0, "dopant_none": 0.0})
forest.predict(new).round(3)
# array([-2.883, -2.824, -2.824])
```

Above x = 0.5, the forest predicts a constant, the value at the edge of the
data: trees can't **extrapolate**. A model is only reliable inside the domain
of its training data. Physical models, or at least a check of the domain of
validity, remain necessary.
</details>

**3.** The random forest is a set of trees: the spread of their predictions
gives an idea of the uncertainty. Compute the mean and the standard deviation
of the predictions of the 300 trees for the three samples of exercise 2.

<details><summary>Answer</summary>

``` python
trees = np.stack([tree.predict(new.to_numpy()) for tree in forest.estimators_])
trees.mean(axis=0).round(3), trees.std(axis=0).round(3)
# (array([-2.883, -2.824, -2.824]), array([0.212, 0.479, 0.479]))
```

The spread more than doubles outside the data: a useful warning sign, even if
it doesn't capture the true error (1.7 to 3.7 here). Active learning uses
this kind of uncertainty to choose experiments that are both promising and
informative.
</details>

**4.** Try another model, `HistGradientBoostingRegressor` (from
`sklearn.ensemble`), with the cross-validation by batch. Is it better?

<details><summary>Answer</summary>

``` python
from sklearn.ensemble import HistGradientBoostingRegressor

boosting = HistGradientBoostingRegressor(random_state=0)
-cross_val_score(boosting, X, y, cv=GroupKFold(5), groups=df["batch"],
                 scoring="neg_mean_absolute_error").mean()
# 0.376...
```

Slightly better (0.376 vs 0.405). Gradient boosting is often the best choice
for tables of data. Comparing models is easy with scikit-learn: they all have
`fit` and `predict`.
</details>

**5.** Save the trained model to a file, to use it later without retraining.

<details><summary>Answer</summary>

``` python
import joblib

joblib.dump(forest, "model.joblib")
model = joblib.load("model.joblib")
```

Record also the versions of scikit-learn and of the data used (Git and
`environment.yml`!): a saved model may not load with another version of the
library.
</details>


Resources
-------------------------------------------------------------------------------

* [**scikit-learn: Getting started**](https://scikit-learn.org/stable/getting_started.html)
  and its [**user guide**](https://scikit-learn.org/stable/user_guide.html).
* [**Common pitfalls and recommended practices**](https://scikit-learn.org/stable/common_pitfalls.html)
  in the scikit-learn documentation: data leakage, randomness...
* [**Machine learning in Python with scikit-learn**](https://inria.github.io/scikit-learn-mooc/),
  the free MOOC by Inria, the institute behind scikit-learn.
* For deep learning, the next step: [**PyTorch tutorials**](https://pytorch.org/tutorials/).


<!----------------------------- External links ------------------------------->
[scikit-learn]: https://scikit-learn.org
<!---------------------------------------------------------------------------->

<br/><br/>
---

Copyright © 2026 [Pascal Helson](https://sites.google.com/view/page-pers-phelson) •
Released under a [CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.

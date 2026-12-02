# Scientific Python Crash Course

![](data/XKCD.png)

This is the material for a 34 hours crash course on Scientific Python
that has been split in 5 beginner modules (14 hours), a set of alternative
projects, 6 advanced modules (20 hours), and a set of advanced project examples. Modules 9 to 12 follow a single
story, *the spring lab*: from the measurement of one spring to the quality
control of a whole production. Contributions and feedbacks are welcome. Released under a
[CC-BY 4.0
International](https://creativecommons.org/licenses/by/4.0/legalcode) license.  

<a href="http://www.labri.fr/perso/nrougier"><img alt="Nicolas P. Rougier" align="right"/></a><br/><br/><br/>


## Material

### [1. Installation](lessons/01_installation.md) <img src="https://img.shields.io/badge/1H-Beginner-B39DDB.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="180pt" align="left"/>

This lesson aims at providing the student with a clean development environment,
including a Python installation and essential packages (using the [Miniforge]
installer, without administrator rights) and a shell. We'll use the text
editor that already comes with the operating system to write a first script,
introduce the Python & [IPython] shells, and explain how to run a python
script from the command line or from inside the [IPython] shell. No IDE is
needed: Python is separate from the tools used to write code.

**Keywords**: `miniforge`, `conda`, `environment`, `shell`, `editor`, `script`  
**Prerequisites**: None  
**Resources**: [conda-forge](https://conda-forge.org/)

<br/>

<!-- ----------------------------------------------------------------------- -->
### [2. Introduction](lessons/02_introduction.md) <img src="https://img.shields.io/badge/3H-Beginner-B39DDB.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="160pt" align="left"/>

We introduce here the Python language through the interpreter: numbers,
variables, strings and containers, indexing and slicing, and running scripts.
We also learn how to read Python error messages, an essential skill for
beginners. To learn more about the language, consider going through the
excellent tutorial https://docs.python.org/tutorial.

**Keywords**: `python`, `types`, `containers`, `slicing`, `script`, `errors`  
**Prerequisites**: Installation  
**Resources**: [The Python tutorial](https://docs.python.org/3/tutorial/)

<br/>

<!-- ----------------------------------------------------------------------- -->
### [3. Control flow and functions](lessons/03_control_flow_and_functions.md) <img src="https://img.shields.io/badge/3H-Beginner-B39DDB.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="160pt" align="left"/>

This lesson starts with a self-assessment of the previous lesson. We then
learn how to control the execution of a program with conditionals (`if`,
`elif`, `else`) and loops (`while`, `for`, `range`), and how to define and
call our own functions, with a special focus on the difference between
`return` and `print`.

**Keywords**: `self-assessment`, `if`, `loop`, `range`, `function`, `return`  
**Prerequisites**: Introduction  
**Resources**: [Python Tutor](https://pythontutor.com), [Think Python](https://allendowney.github.io/ThinkPython/)

<br/>

<!-- ----------------------------------------------------------------------- -->
### [4. Computing, visualizing and automating](lessons/04_numpy_matplotlib_scripts.md) <img src="https://img.shields.io/badge/3.5H-Beginner-B39DDB.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="200pt" align="left"/>

This lesson introduces the three pillars of everyday scientific work in
Python: computing on arrays with [NumPy], drawing figures with [Matplotlib],
and automating an analysis with a script processing many files from the
command line. We also install two interfaces, [Spyder] and [JupyterLab], and
check that they are just different ways of talking to the same Python.

**Keywords**: `numpy`, `array`, `matplotlib`, `figure`, `argparse`, `spyder`, `jupyter`  
**Prerequisites**: Control flow and functions  
**Resources**: [NumPy for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html), [Matplotlib gallery](https://matplotlib.org/stable/gallery/index.html)

<br/>

<!-- ----------------------------------------------------------------------- -->
### [5. Tables, documentation, tests and the Game of Life](lessons/05_documentation_tests_game_of_life.md) <img src="https://img.shields.io/badge/3.5H-Beginner-B39DDB.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="220pt" align="left"/>

We first learn how to analyse tables of data with [pandas]: reading CSV and
Excel files, selecting, handling missing values, grouping and pivot tables.
We then learn how to document code (names, comments, docstrings, README) and
how to test it with [pytest]. Finally, we put everything together in a small
project: [Conway's Game of Life], programmed first in pure Python, tested,
then vectorized with NumPy, animated with Matplotlib and run as a script with
command-line options. [Alternative projects](lessons/projects.md) are
proposed, closer to the participants' fields (instruments, images,
behaviour, simulation, time series, management of a programme...).

**Keywords**: `pandas`, `groupby`, `docstring`, `pytest`, `project`, `game of life`  
**Prerequisites**: Computing, visualizing and automating  
**Resources**: [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html), [From Python to Numpy](https://www.labri.fr/perso/nrougier/from-python-to-numpy), [LifeWiki](https://conwaylife.com/wiki/)

<br/>

<!-- ----------------------------------------------------------------------- -->
### [6. Alternative projects](lessons/06_projects.md) <img src="https://img.shields.io/badge/1H45-Projects-FFB300.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="180pt" align="left"/>

Eight projects of the same level as the Game of Life, closer to the
participants' fields: automating an instrument and storing data in a
database, managing a research programme (with Grist), counting cells in
microscopy images, analysing animal behaviour, simulating heat diffusion and
waves, and, with [pandas], monitoring time series and analysing whole
experiments. Each one starts from simulated data, and explains how to switch
to real data.

**Keywords**: `instruments`, `database`, `images`, `behaviour`, `simulation`, `time series`, `pandas`  
**Prerequisites**: Tables, documentation, tests and the Game of Life  
**Resources**: [Scientific Python Lectures](https://lectures.scientific-python.org/)

<br/>

<!-- ----------------------------------------------------------------------- -->
### [7. Deeper into NumPy](https://lectures.scientific-python.org/intro/numpy/index.html) <img src="https://img.shields.io/badge/3H-Advanced-EF5350.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="140pt" align="left"/>

This lesson goes deeper into [NumPy], the core library for performant
numerical computing, with support for large, multi-dimensional
arrays and matrices, along with a large collection of high-level mathematical
functions to operate on these arrays.

**Keywords**: `numpy`, `array`, `dtype`, `shape`, `broadcast`  
**Prerequisites**: Computing, visualizing and automating  
**Resources**: [Scientific Python Lectures](https://lectures.scientific-python.org/)

<br/>

<!-- ----------------------------------------------------------------------- -->
### [8. Deeper into Matplotlib](https://github.com/rougier/matplotlib-tutorial) <img src="https://img.shields.io/badge/3H-Advanced-EF5350.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="160pt" align="left"/>

In this lesson, we are going to explore further [Matplotlib] that is the
single most used Python package for 2D-graphics. It provides both a very quick
way to visualize data from Python and to produce publication-quality figures
in many different formats.

**Keywords**: `matplotlib`, `figure`, `plot`, `data`  
**Prerequisites**: Computing, visualizing and automating  
**Resources**: [Scientific Visualization: Python + Matplotlib](https://www.labri.fr/perso/nrougier/scientific-visualization.html)

<br/>

<!-- ----------------------------------------------------------------------- -->
### [9. Scientific computing (SciPy)](lessons/09_scipy.md) <img src="https://img.shields.io/badge/3.5H-Advanced-EF5350.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="200pt" align="left"/>

After updating the course environment with all the packages of the advanced
part, a tour of the main modules of [SciPy], following one experiment from the
raw data to a physical model: a spring filmed while it oscillates. Each step
starts from the physics of the problem and ends with uncertainties and checks. Linear algebra
to calibrate it, image processing to locate the mass, interpolation of
irregular measurements, Fourier transform and filtering to find its
frequency, optimization to measure its damping, and differential equations
and integration to model it.

**Keywords**: `linear algebra`, `image`, `interpolation`, `FFT`, `signal`, `optimization`, `ODE`  
**Prerequisites**: Computing, visualizing and automating  
**Resources**: [SciPy User Guide](https://docs.scipy.org/doc/scipy/tutorial/index.html), [Scientific Python Lectures](https://lectures.scientific-python.org/)

<br/>

<!-- ----------------------------------------------------------------------- -->
### [10. Performance in Python](lessons/10_performance.md) <img src="https://img.shields.io/badge/3.5H-Advanced-EF5350.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="200pt" align="left"/>

How to make numerical code much faster, on the simulation of a thousand
springs: measuring performance, vectorization techniques with NumPy,
compiling loops with [Numba] and [Cython], and choosing the right approach
according to the problem. Based on
[From Python to Numpy](https://www.labri.fr/perso/nrougier/from-python-to-numpy)
and on the [Scientific Python Lectures](https://lectures.scientific-python.org/advanced/interfacing_with_c/interfacing_with_c.html).

**Keywords**: `timeit`, `vectorization`, `broadcast`, `Numba`, `JIT`, `Cython`  
**Prerequisites**: Scientific computing (SciPy)  
**Resources**: [From Python to Numpy](https://www.labri.fr/perso/nrougier/from-python-to-numpy), [100 numpy exercises](https://github.com/rougier/numpy-100)

<br/>

<!-- ----------------------------------------------------------------------- -->
### [11. Version Control (git)](https://swcarpentry.github.io/git-novice/)  <img src="https://img.shields.io/badge/3.5H-Advanced-EF5350.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="220pt" align="left"/>

Version control is the lab notebook of the digital world: it’s what
professionals use to keep track of what they’ve done and to collaborate with
other people. Every large software development project relies on it, and most
programmers use it for their small jobs as well. And it isn’t just for
software: books, papers, small data sets, and anything that changes over time
or needs to be shared can and should be stored in a version control system.
A [practical companion](lessons/11_git.md) applies it to the code of the
spring lab: organising a project, syncing it between computers, and making
results reproducible.

**Keywords**: `git`, `github`, `clone`, `commit`, `push`, `branch`, `tag`  
**Prerequisites**: Installation  
**Resources**: [Software Carpentry](https://software-carpentry.org/), [Practical companion](lessons/11_git.md)

<br/>

<!-- ----------------------------------------------------------------------- -->
### [12. Putting it all together](lessons/12_case_study.md) <img src="https://img.shields.io/badge/3.5H-Advanced-EF5350.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="200pt" align="left"/>

A detailed reminder of [pandas], followed by a case study using all the tools
of the course: the investigation of a production of 36 springs, from the raw
recordings and production tables to a report. Measuring with SciPy and
uncertainties, testing, finding the cause of a problem with statistics,
regression and machine learning (and rediscovering the physical law from the
data), automating the report with a script, and keeping track of it with Git.

**Keywords**: `pandas`, `merge`, `groupby`, `case study`, `quality control`, `reproducibility`  
**Prerequisites**: Tables, documentation, tests and the Game of Life; modules 9 to 11  
**Resources**: [Good enough practices in scientific computing](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510)

<br/>


<!-- ----------------------------------------------------------------------- -->
### [13. Project examples](lessons/project_examples.md) <img src="https://img.shields.io/badge/2H-Projects-FFB300.svg?style=flat-square" align="right"/>

<img src="data/indent.png" width="10pt" height="200pt" align="left"/>

Five projects of the advanced level, inspired by the motivations of the
participants: an enzyme screening in microfluidic droplets, a first machine
learning model for experimental data (scikit-learn), gamma-ray spectroscopy
and Monte Carlo, image registration and optimization for MATLAB users, and
the transformation of a messy script into a clean, fast and tested tool. Each
one starts from simulated data, with exercises and their solutions.

**Keywords**: `screening`, `machine learning`, `scikit-learn`, `spectroscopy`, `Monte Carlo`, `MATLAB`, `refactoring`  
**Prerequisites**: modules 9 to 11  
**Resources**: [scikit-learn MOOC](https://inria.github.io/scikit-learn-mooc/), [NumPy for MATLAB users](https://numpy.org/doc/stable/user/numpy-for-matlab-users.html)

<br/>

### Bibliography
* [SciPy 1.0: fundamental algorithms for scientific computing in Python](https://www.nature.com/articles/s41592-019-0686-2),  
P.Virtanen, R.Gommers & al., Nature Methods, 2020.
* [Array programming with NumPy](https://www.nature.com/articles/s41586-020-2649-2),   
C.R. Harris, K.J. Millman & al., Nature, 2020.
* [How to transform code into scientific contribution](https://www.frontiersin.org/articles/10.3389/fninf.2017.00069/full),  
N.P. Rougier & F.Benureau, Frontiers in Neuroinformatics, 2018.
* [Ten simple rules for better figures](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003833),  
N.P. Rougier, M. Droettboom & P. E. Bourne, Plos Computational Biology, 2014.

### Copyright notice

Copyright © 2021 [Nicolas P. Rougier](http://www.labri.fr/perso/nrougier) —
Released under a [CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.  
Banner image copyright © Randall Monroe ([XKCD #353](https://xkcd.com/353/)) — 
This course has been written in November 2021 using:  
<img src="https://img.shields.io/badge/OSX-12.0.1-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Emacs-27.2-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Git-2.30.1-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Python-3.8.10-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Numpy-1.20.3-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Scipy-1.7.1-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Matplotlib-3.3.4-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Cython-0.29.24-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Numba-0.53.1-999999.svg?style=flat-square"/>

The beginner modules (1 to 5) have been adapted in 2026 (Miniforge instead of
Anaconda, system text editor, new modules 3 to 5) using:  
<img src="https://img.shields.io/badge/Miniforge-conda--forge-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Python-3.12-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Numpy-2-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Matplotlib-3-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/pandas-3-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/pytest-9-999999.svg?style=flat-square"/>

The advanced modules 9 to 12 have been rewritten in 2026 using:  
<img src="https://img.shields.io/badge/Python-3.12-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Scipy-1.18-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Numba-0.68-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Cython-3.3-999999.svg?style=flat-square"/> <img src="https://img.shields.io/badge/Git-2.43-999999.svg?style=flat-square"/>




[Miniforge]:  https://github.com/conda-forge/miniforge
[IPython]:    http://www.ipython.org/
[Jupyter]:    http://www.jupyter.org/
[JupyterLab]: https://jupyterlab.readthedocs.io/
[Spyder]:     https://www.spyder-ide.org/
[NumPy]:      http://www.numpy.org/
[Scipy]:      http://www.scipy.org/
[Matplotlib]: http://www.matplotlib.org/
[pytest]:     https://docs.pytest.org/
[pandas]:     https://pandas.pydata.org/
[Cython]:     https://cython.org/
[Numba]:      https://numba.pydata.org/
[Conway's Game of Life]: https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life

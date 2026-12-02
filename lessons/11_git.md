# Git for the spring lab: organising and syncing your code
**Pascal Helson** - [pascal.helson@u-bordeaux.fr](mailto:pascal.helson@u-bordeaux.fr)  
Lecture notes from the scientific Python crash course, advanced part.  
This work is licensed under [Creative Commons Attribution 4.0 International
License](http://creativecommons.org/licenses/by/4.0/).


Objectives
-------------------------------------------------------------------------------

The main lesson of this session is
[**Version Control with Git**](https://swcarpentry.github.io/git-novice/) by
the Software Carpentry: the principles of version control, commits, history,
remotes and collaboration, explained step by step. **This page is its
practical companion**: once the concepts are clear, we apply them to the code
of *the spring lab* (the previous lessons), to answer three questions every
scientist eventually asks:

* how do I **organise** a project folder, and what do I put under version
  control?
* how do I **sync** my code between my laptop, my desktop and my colleagues?
* how do I make my results **reproducible**: which version of the code
  produced this figure?

**Suggested schedule** (3.5 hours, including a break)

* Software Carpentry, episodes 1 to 9 (setup, tracking changes, history,
  ignoring files, remotes, collaborating, conflicts): about 2 hours
* This page, steps 1 to 6 and exercises: about 1h15

> **Copying the examples**: the commands below are typed in a shell
> (*Terminal* on Linux and macOS, *Miniforge Prompt* or *Git Bash* on
> Windows). Lines starting with `#` show what Git answers.



Before you start
-------------------------------------------------------------------------------

Check that Git is installed (`git --version`). If it isn't, it can be
installed in the course environment, without administrator rights:

``` bash
(sci) $ conda install git
```

Then tell Git who you are, once and for all (these settings are stored in
your home folder):

``` bash
(sci) $ git config --global user.name "Ana Martin"
(sci) $ git config --global user.email "ana.martin@example.fr"
(sci) $ git config --global init.defaultBranch main
(sci) $ git config --global pull.rebase false
```

The last line tells `git pull` to **merge** the changes of others with yours,
the behaviour described in the Software Carpentry lesson. Choose also a simple
editor for commit messages: `git config --global core.editor nano` (Linux,
macOS) or `notepad` (Windows).



Step 1: organise the project
-------------------------------------------------------------------------------

Version control works best when a project is a **folder** with a clear
structure. For the spring lab, gather the code of the previous lessons in a
new folder `spring-lab-code`:

```
spring-lab-code/
├── README.md            what the project does, how to use it
├── environment.yml      the packages needed to run it
├── .gitignore           what Git must ignore
├── springs.py           simulations (performance lesson)
├── settle.py
├── settle_numba.py
├── analysis.ipynb       the notebook of the SciPy lesson
├── data/                small input data (calibration.csv, oscillation.csv...)
└── results/             figures and tables produced by the code
```

**What goes under version control?** Everything that you **write**: code,
notebooks, documentation, small configuration files, small input data that
can't be regenerated. **What doesn't**: everything that the code **produces**
(it can be regenerated: `results/`, `__pycache__/`, compiled files), large
data files (store them elsewhere, and describe where in the README), and
**never** passwords or personal data.

### Exercises

**1.1** Create the folder above with the files you have from the previous
lessons, and write a first `README.md` of a few lines: the title, one sentence
describing the project, and how to run the main script.

<details><summary>Answer</summary>

For example:

``` markdown
# Spring lab

Tools to measure the stiffness and damping of springs from camera
recordings, and to simulate productions of springs.

## Usage

    conda env create -f environment.yml
    conda activate spring-lab
    python springs.py
```

A README doesn't need to be long: it must allow someone (including you, in a
year) to start.
</details>



Step 2: track the changes
-------------------------------------------------------------------------------

Turn the folder into a Git **repository**, and look at what Git sees:

``` bash
(sci) $ cd spring-lab-code
(sci) $ git init
# Initialized empty Git repository in .../spring-lab-code/.git/
(sci) $ git status
# On branch main
#
# No commits yet
#
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#         README.md
#         springs.py
#         ...
```

Before the first commit, create the file `.gitignore`, one pattern per line:

```
# generated files
results/
__pycache__/
*.so
*.pyd
.ipynb_checkpoints/
```

Then **add** the files to the staging area and **commit** them:

``` bash
(sci) $ git add .gitignore README.md springs.py settle.py settle_numba.py
(sci) $ git commit -m "First version of the spring lab code"
# [main (root-commit) 1e923a3] First version of the spring lab code
#  5 files changed, ...
(sci) $ git log --oneline
# 1e923a3 First version of the spring lab code
```

From now on, the cycle is always the same: **modify, `git add`, `git
commit`**. A good commit is small (one change), and its message says
**why** in a few words: "Add the Numba version of settle" is useful, "update"
is not.

### Exercises

**2.1** Add the environment description to the project: create it with
`conda env export --from-history > environment.yml`, look at it, and commit
it.

<details><summary>Answer</summary>

``` bash
(sci) $ conda env export --from-history > environment.yml
(sci) $ git add environment.yml
(sci) $ git commit -m "Describe the conda environment"
```

`--from-history` keeps only the packages you asked for, not their hundreds of
dependencies: the file stays short and works on other systems. With this file,
anyone can recreate your environment with `conda env create -f
environment.yml`.
</details>

**2.2** Run a script that creates a figure in `results/`, then run
`git status`. Does Git propose to add the figure? Why?

<details><summary>Answer</summary>

No: `results/` is listed in `.gitignore`, so Git ignores it. Figures are
**produced** by the code: what matters is to version the code that produces
them (see step 6 to know exactly which version produced a figure).
</details>



Step 3: put the project online
-------------------------------------------------------------------------------

A **remote** repository (on GitHub, GitLab, or your institution's GitLab)
serves as a backup, a reference shared between your computers, and a place
to collaborate.

1. On the GitHub website, click **New repository**, name it
   `spring-lab-code`, and **do not** add a README or a `.gitignore` (your
   repository already has them).
2. GitHub then shows the commands to connect your local repository. Copy the
   address (`https://github.com/<your-name>/spring-lab-code.git`), then:

``` bash
(sci) $ git remote add origin https://github.com/<your-name>/spring-lab-code.git
(sci) $ git push -u origin main
# To https://github.com/<your-name>/spring-lab-code.git
#  * [new branch]      main -> main
# branch 'main' set up to track 'origin/main'.
```

`-u` (only the first time) links your branch `main` to the remote one:
afterwards, `git push` and `git pull` are enough.

> **Authentication.** GitHub does not accept your password on the command
> line. On Windows, Git for Windows opens a browser window to log in, once.
> Otherwise, create a *personal access token* on GitHub (Settings > Developer
> settings) and use it as password, or set up an SSH key: see the episode
> *Remotes in GitHub* of the Software Carpentry lesson. Many institutions
> also host a GitLab server, which works the same way.



Step 4: sync between computers
-------------------------------------------------------------------------------

On your second computer (or for a colleague), **clone** the repository: it
downloads the whole project, with its history.

``` bash
(sci) $ git clone https://github.com/<your-name>/spring-lab-code.git
(sci) $ cd spring-lab-code
(sci) $ conda env create -f environment.yml
```

Then, on every computer, the daily routine is:

``` bash
(sci) $ git pull          # 1. get the latest version, before working
# ... work, test ...
(sci) $ git add springs.py
(sci) $ git commit -m "Add a parallel version of the simulation"
(sci) $ git push          # 2. share your work, when it's done
```

**Pull before you start, push when you stop.** If you forget to pull and
someone pushed in the meantime, Git refuses your push, and tells you what to
do:

``` bash
(sci) $ git push
# error: failed to push some refs to '...'
# hint: Updates were rejected because the remote contains work that you do not
# hint: have locally. This is usually caused by another repository pushing to
# hint: the same ref. If you want to integrate the remote changes, use
# hint: 'git pull' before pushing again.
```

Read the `hint` lines: they say exactly what to do, `git pull`, then
`git push` again.



Step 5: conflicts
-------------------------------------------------------------------------------

Most of the time, `git pull` merges the changes automatically, even in the
same file. But if two people modified **the same lines**, Git can't decide:

``` bash
(sci) $ git pull
# Auto-merging README.md
# CONFLICT (content): Merge conflict in README.md
# Automatic merge failed; fix conflicts and then commit the result.
```

Git marks the conflicting lines in the file:

```
<<<<<<< HEAD
# Spring lab (desktop)
=======
# Spring lab (laptop)
>>>>>>> d1f7a72...
```

Between `<<<<<<<` and `=======`, your version; between `=======` and
`>>>>>>>`, the other one. **Edit the file** to keep what you want (one of the
versions, both, or something new), remove the markers, then finish the merge:

``` bash
(sci) $ git add README.md
(sci) $ git commit -m "Merge the two titles"
(sci) $ git push
```

A conflict is not an error: it's Git asking a question it can't answer alone.
Small, frequent commits and pulls make conflicts rare and small.

### Exercise

**5.1** Provoke a conflict on purpose. Clone your repository in a second
folder (`git clone ... spring-lab-copy`), modify the same line of
`README.md` differently in both folders, commit and push from the first, then
commit and pull from the second. Resolve the conflict.

<details><summary>Answer</summary>

``` bash
(sci) $ git clone https://github.com/<your-name>/spring-lab-code.git spring-lab-copy
# edit line 1 of README.md in both folders, then:
(sci) $ cd spring-lab-copy
(sci) $ git commit -am "Title from the copy"
(sci) $ git push
(sci) $ cd ../spring-lab-code
(sci) $ git commit -am "Title from the original"
(sci) $ git pull
# CONFLICT (content): Merge conflict in README.md
# edit README.md, remove the markers, then:
(sci) $ git add README.md
(sci) $ git commit -m "Merge the titles"
(sci) $ git push
```

`git commit -am` adds all the **already tracked** modified files and commits
them in one command. `git log --oneline --graph` then shows the two branches of
history joining at the merge.
</details>



Step 6: experiments and reproducibility
-------------------------------------------------------------------------------

### Branches for experiments

Want to try a risky idea (a new fitting method, a big refactoring) without
breaking the working version? Create a **branch**: a parallel line of
development.

``` bash
(sci) $ git switch -c faster-fit         # create and go to the new branch
# ... modify, commit, as usual ...
(sci) $ git switch main                  # back to the main version
(sci) $ git merge faster-fit             # it works: bring it into main
(sci) $ git branch -d faster-fit         # the branch is no longer needed
```

If the idea doesn't work, just go back to `main` and delete the branch with
`git branch -D faster-fit`: `main` was never affected.

### Which code produced this figure?

Six months later, a reviewer asks you to modify a figure of your paper. Which
version of the code produced it? Mark the important versions with a **tag**:

``` bash
(sci) $ git tag -a v1.0 -m "Version used for the March report"
(sci) $ git push origin v1.0
```

`git switch --detach v1.0` brings back the code exactly as it was (and
`git switch main` returns to the latest version). Together with
`environment.yml`, a tag makes your results **reproducible**. To cite your
code in a paper, the free service [Zenodo](https://zenodo.org) can archive a
tagged version of a GitHub repository and give it a **DOI**.

**Notebooks** store their outputs (figures, tables) inside the file, which
makes their history hard to read. Clear the outputs before committing
(*Edit > Clear Outputs of All Cells*), or install
[nbstripout](https://github.com/kynan/nbstripout) to do it automatically.

### Exercises

**6.1** Create a branch `numba-parallel`, add to `settle_numba.py` a version
using `@njit(parallel=True)` and `prange`, commit it, then merge it into
`main`. Check the history with `git log --oneline --graph`.

<details><summary>Answer</summary>

``` bash
(sci) $ git switch -c numba-parallel
# edit settle_numba.py, test it, then:
(sci) $ git commit -am "Add a parallel Numba version"
(sci) $ git switch main
(sci) $ git merge numba-parallel
# Fast-forward
(sci) $ git branch -d numba-parallel
(sci) $ git log --oneline --graph
```

*Fast-forward*: since `main` had not changed in the meantime, Git just moved
`main` to the last commit of the branch, without a merge commit.
</details>

**6.2** You realise that your last commit introduced a bug, and you want to
see what changed. Which commands show the differences between the last two
commits, and restore a file as it was in the previous commit?

<details><summary>Answer</summary>

``` bash
(sci) $ git log --oneline                  # find the commits
(sci) $ git diff HEAD~1 HEAD               # what changed in the last commit
(sci) $ git restore --source=HEAD~1 springs.py   # get the previous version of a file
(sci) $ git commit -am "Revert the buggy change in springs.py"
```

`HEAD` is the current commit, `HEAD~1` the one before. Nothing is ever lost in
Git as long as it was committed: this is why committing often is the best
habit.
</details>

**Next lesson**: the spring lab receives the recordings of a whole production.
Time to put everything together.



Resources
-------------------------------------------------------------------------------

* [**Version Control with Git**](https://swcarpentry.github.io/git-novice/),
  the Software Carpentry lesson, the reference for this session.
* [**Pro Git**](https://git-scm.com/book/en/v2), the complete book, free
  online (also in French).
* [**GitHub Docs: Get started**](https://docs.github.com/en/get-started),
  including authentication.
* [**A Quick Introduction to Version Control with Git and GitHub**](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004668),
  J. D. Blischak et al., PLOS Computational Biology, 2016.
* [**Ten simple rules for reproducible computational research**](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003285),
  G. K. Sandve et al., PLOS Computational Biology, 2013.

<br/><br/>
---

Copyright © 2026 [Pascal Helson](https://sites.google.com/view/page-pers-phelson) •
Released under a [CC-BY 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) license.

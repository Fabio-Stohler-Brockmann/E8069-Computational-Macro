# E8069 Computational Macro (HWS 2026)

Material for the PhD course Computational Macro at the University of Mannheim. The [syllabus](Syllabus.pdf) contains the course plan, assessment rules, literature, and trivia topics.

All coding content of the course (code templates, problem sets, coding snippets) is distributed through this repository. Your own solutions go into a separate repository that we set up together in class.

## Formatting and pre-commit hooks (from week 7)

From session 7 on, the code you push is formatted: `black` for Python, `JuliaFormatter` for Julia. A pre-commit hook runs the formatter before every commit, so that you never have to think about it. Set it up once per repository, in your own solutions repository:

1. Put this file into the root of the repository, as `.pre-commit-config.yaml`:

   ```yaml
   repos:
     - repo: https://github.com/psf/black
       rev: 25.1.0
       hooks:
         - id: black-jupyter
     - repo: https://github.com/domluna/JuliaFormatter.jl
       rev: v2.1.2
       hooks:
         - id: julia-formatter
   ```

   Keep only the block of your language if you like. The settings go next to it: `pyproject.toml` with `[tool.black]` and `line-length = 110` for Python, `.JuliaFormatter.toml` with `style = "blue"` and `margin = 110` for Julia.

2. In a terminal in the repository folder (the Python track has `pip` in the `compmacro` environment, the Julia track installs `pre-commit` the same way, it is a Python tool):

   ```
   pip install pre-commit
   pre-commit install
   pre-commit run --all-files
   ```

3. From now on `git commit` runs the hooks first. If a hook changed a file, the commit stops, the file is formatted: `git add` it and commit again. Commit from GitHub Desktop works the same way, the hooks run there too.

Do not add the `nbstripout` hook to this file for the problem sets: it strips the outputs from notebooks before every commit, and your outputs are what I read.

## Before the first session

Please complete the steps below **before 10.09.2026**. Setting up software is sometimes tricky across operating systems, and we lose a lot of class time if we do it live. If you get stuck, send me an email with the error message and I will help you sort it out before the course starts.

The short version:

1. [Create a GitHub account](#1-github-account) and apply for the Student Developer Pack
2. [Install Git](#2-git)
3. [Install GitHub Desktop](#3-github-desktop)
4. [Install VS Code](#4-vs-code) with the Julia, Python, and Jupyter extensions
5. [Install Julia](#5-julia) and/or [Python](#6-python)
6. [Run the checks](#7-check-that-everything-works) at the end of this page
7. Bring a laptop to every session, a good part of the course is spent writing code together

The templates I hand out are written in Julia and in Python. You can in principle work in any language, but I strongly advise you to stick with one of these two. You do not need both, pick the one you are more comfortable with (or want to learn).

## 1. GitHub account

1. Create an account at [github.com](https://github.com/) if you do not have one. Use a username you are happy to keep, it will be visible to your fellow students.
2. Apply for the [GitHub Student Developer Pack](https://education.github.com/pack). It is free for students and includes GitHub Copilot, which we use in the AI-assisted coding module. Verification requires a university email address or proof of enrollment and **approval can take a few days**, so apply early.
3. Once the pack is approved, activate Copilot at [github.com/settings/copilot](https://github.com/settings/copilot).

## 2. Git

Git is the version control system underneath GitHub. You submit all problem sets through it.

**Windows:** download and run the installer from [git-scm.com/downloads](https://git-scm.com/downloads). The default options are fine. When asked about the default editor, pick VS Code if it is already installed. When asked about line endings, keep "Checkout Windows-style, commit Unix-style".

**macOS:** open the Terminal and type `git --version`. If Git is not installed, macOS offers to install the Command Line Tools, accept that. Alternatively use the installer from [git-scm.com/downloads](https://git-scm.com/downloads) or `brew install git` if you use Homebrew.

**Linux:** install through your package manager, for example `sudo apt install git` on Ubuntu or Debian.

After installing, open a terminal (on Windows: Git Bash or PowerShell) and tell Git who you are. Use the same email address as for your GitHub account:

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 3. GitHub Desktop

GitHub Desktop is a graphical interface for Git. We use it in class so that nobody has to memorize commands in week one. You are welcome to use the command line or the Git integration in VS Code instead once you are comfortable.

1. Download and install from [desktop.github.com](https://desktop.github.com/).
2. Start it and sign in with your GitHub account (File, Options on Windows, GitHub Desktop, Settings on macOS).
3. Under Git in the same settings dialog, check that your name and email are filled in.

Linux users: GitHub Desktop has no official Linux build. Use the community build from [github.com/shiftkey/desktop](https://github.com/shiftkey/desktop) or simply work with Git from the command line or from VS Code.

## 4. VS Code

VS Code is the editor we use in class for Julia and Python.

1. Download and install from [code.visualstudio.com](https://code.visualstudio.com/). On Windows, keep the option "Add to PATH" checked.
2. Open VS Code, open the Extensions view (icon on the left bar, or `Ctrl+Shift+X`, on macOS `Cmd+Shift+X`) and install:
   - **Julia** (by julialang) if you work in Julia
   - **Python** (by Microsoft) if you work in Python
   - **Jupyter** (by Microsoft), needed for notebooks in both languages
   - **GitHub Copilot** and **GitHub Copilot Chat** (by GitHub), once your Student Developer Pack is approved
   - Optional but useful: **GitLens** (Git history inside the editor) and **Rainbow CSV**
3. If you installed VS Code before Git, restart VS Code so that it finds Git.

## 5. Julia

Install Julia through `juliaup`, the official version manager. It lets you update Julia and keep several versions side by side, which matters for reproducibility.

**Windows:** open PowerShell or a terminal and run

```
winget install --name Julia --id 9NJNWW8PVKMN -e -s msstore
```

(or install "Julia" from the Microsoft Store).

**macOS and Linux:** open a terminal and run

```
curl -fsSL https://install.julialang.org | sh
```

Accept the defaults. Then close and reopen the terminal.

Check that it works by typing `julia` in a fresh terminal. You should see the Julia banner and a `julia>` prompt. Check the version with `versioninfo()`, it should be the current stable release (1.11 or newer). Exit with `exit()` or `Ctrl+D`.

You do not need to install any packages before the first session. The templates ship with a `Project.toml` and `Manifest.toml` that pin the exact package versions, and we cover how to use those in class.

Finally, connect VS Code to Julia. The Julia extension usually finds a `juliaup` installation on its own. If it does not, open the VS Code settings (`Ctrl+,`), search for `julia executable path` and enter the path shown by `which julia` (macOS, Linux) or `where julia` (Windows).

## 6. Python

Install Python through Anaconda or Miniconda. Both give you the `conda` package manager, which we use later to create an isolated environment for the course.

- **Anaconda** is the full distribution. It is a large download (several GB) but comes with all scientific packages preinstalled and a graphical launcher. Choose this if you prefer clicking over typing.
- **Miniconda** is the minimal version. It installs only Python and `conda`, and you add packages as you need them. Choose this if you want a lean setup or already know your way around a terminal.

Either one is fine for the course. Download the installer for your operating system from [anaconda.com/download](https://www.anaconda.com/download) (the page asks for an email address, there is a small "skip registration" link) and run it with the default options. On Windows, do not add Anaconda to the PATH when the installer warns against it, use the "Anaconda Prompt" from the start menu instead.

Check that it works by opening a terminal (Windows: Anaconda Prompt) and typing `conda --version` and `python --version`. Both should print a version number.

You do not need to install any packages before the first session. The templates ship with an environment file that pins the exact package versions, and we cover how to use it in class.

Finally, tell VS Code to use this Python. Open any `.py` file, click on the Python version in the bottom status bar (or run "Python: Select Interpreter" from the command palette, `Ctrl+Shift+P`) and pick the Anaconda or Miniconda installation.

## 7. Check that everything works

Work through this list. If any item fails, email me with the error message and your operating system.

- [ ] I can log in at github.com and I have applied for the Student Developer Pack
- [ ] `git --version` in a terminal prints a version number
- [ ] `git config --global user.name` prints my name
- [ ] GitHub Desktop opens and shows me as signed in
- [ ] VS Code opens and the extensions listed above are installed
- [ ] Julia: `julia` starts and `1 + 1` at the prompt returns `2`
- [ ] Python: `conda --version` and `python --version` print version numbers
- [ ] VS Code runs a Julia file or a Python file (create a file with `println("hello")` or `print("hello")` and run it)

A good end-to-end test: clone this repository. In GitHub Desktop choose File, Clone repository, paste `https://github.com/Fabio-Stohler/E8069-Computational-Macro`, and pick a folder on your laptop. Then open that folder in VS Code (File, Open Folder). If you see the files of this repository in the VS Code sidebar, you are ready for the first session.

If something does not work, close and reopen the terminal first (installers change the PATH and open terminals do not notice). If that does not help, email me with the error message and your operating system.

## Repository structure

All code comes in two versions with the same content, one in Julia and one in Python. Go to the folder of the language you work in, each has its own README with setup instructions and an overview of the files.

```
E8069-Computational-Macro/
├── README.md            this file
├── Syllabus.pdf         course plan, assessment, literature
├── Julia/               Julia track: environment (Project.toml) and one folder per week
│   ├── README.md
│   ├── Week_1/          Week_1_revision.ipynb: the language constructs used in session 2, on the growth model
│   ├── Week_2/          vfi_on_grid.ipynb (in class, with gaps), vfi_on_grid_solution.ipynb
│   ├── Week_3/          vfi_off_grid.ipynb (in class, with gaps), vfi_off_grid_solution.ipynb, ai_prompts.md
│   ├── Week_5/          markov_chains_and_egm.ipynb (in class, with gaps), ps2_template.ipynb (problem set 2)
│   ├── Week_7/          aggregation_and_young.ipynb (in class, with gaps)
│   ├── Week_8/          profiling_and_equilibrium.ipynb (in class, no gaps)
│   ├── Week_9/          perturbation_and_klein.ipynb (in class, with gaps)
│   ├── Week_10/         reiter_method.ipynb (in class, with gaps)
│   ├── Week_11/         krusell_smith.ipynb (in class, with gaps)
│   ├── Week_12/         neural_networks.ipynb (in class, with gaps)
│   ├── Week_13/         krusell_smith_network.ipynb (in class, with gaps)
│   └── PS_1/            ps1_solution.ipynb: example solution to the coding part of problem set 1
├── Python/              Python track: environment (environment.yml) and one folder per week
│   ├── README.md
│   ├── Week_1/          Week_1_revision.ipynb: the language constructs used in session 2, on the growth model
│   ├── Week_2/          vfi_on_grid.ipynb (in class, with gaps), vfi_on_grid_solution.ipynb
│   ├── Week_3/          vfi_off_grid.ipynb (in class, with gaps), vfi_off_grid_solution.ipynb, ai_prompts.md
│   ├── Week_5/          markov_chains_and_egm.ipynb (in class, with gaps), ps2_template.ipynb (problem set 2)
│   ├── Week_7/          aggregation_and_young.ipynb (in class, with gaps)
│   ├── Week_8/          profiling_and_equilibrium.ipynb (in class, no gaps)
│   ├── Week_9/          perturbation_and_klein.ipynb (in class, with gaps)
│   ├── Week_10/         reiter_method.ipynb (in class, with gaps)
│   ├── Week_11/         krusell_smith.ipynb (in class, with gaps)
│   ├── Week_12/         neural_networks.ipynb (in class, with gaps)
│   ├── Week_13/         krusell_smith_network.ipynb (in class, with gaps)
│   └── PS_1/            ps1_solution.ipynb: example solution to the coding part of problem set 1
└── projects/            information on the final project (later in the semester)
```

The repository fills up over the semester. Problem set templates (gap texts) and coding snippets go into the weekly folders of both language tracks.

## Week 1 primer

Before the next session, work through the notebook `Week_1_revision.ipynb` in `Julia/Week_1` or `Python/Week_1`. It is short and introduces only the language constructs that the live coding in class uses: arrays and elementwise arithmetic, containers for parameters and grids, functions, a `while` loop that runs until a condition is met, and plots. Every part uses the growth model from the dynamic programming review of session 1 as its example: the closed form value and policy functions are evaluated and plotted on a grid, and the recursion `F_{n+1} = alpha + alpha beta F_n` from the slides is run to its limit and shown to converge at the rate `alpha beta`. Three short exercises at the end, not graded.

## Week 2

In session 2 we fill in the notebook `Week_2/vfi_on_grid.ipynb` (Julia or Python track) together: value function iteration on a grid for the growth model of session 1, with gaps marked `___`, and a last section for experimenting with the grid. The solution notebook is posted after the session.

## Week 3

In session 3 we fill in the notebook `Week_3/vfi_off_grid.ipynb` (Julia or Python track): value function iteration off the grid for the same growth model. The household may now choose capital between the grid points, which needs two tools: interpolation (linear interpolation written by hand, the natural cubic spline from a package, `DataInterpolations` in Julia and `scipy` in Python) and the maximization of a continuous function (golden section search, written by hand). Part 5, Howard's improvement algorithm, and part 6, experiments, are for home. **Julia users: week 3 adds the package `DataInterpolations`. Pull before class and run the first cell of the notebook, which installs it (this takes a few minutes the first time).** Python users need nothing new, `scipy` is part of the `compmacro` environment, and the first cell of the notebook installs it if it is missing. `Week_3/ai_prompts.md` has the three prompts of the exercise on AI-assisted coding, together with links to free courses. The solution notebook is posted after the session.

## Week 5

Two sessions this week. Wednesday is the lecture (income on a grid, the CARA benchmark, time iteration, root finding, Howard, the endogenous grid method). On **Thursday, 08.10.2026, 10:15 to 11:45** we fill in `Week_5/markov_chains_and_egm.ipynb` (Julia or Python track): Tauchen and Rouwenhorst with the `QuantEcon` package, printing and comparing the transition matrices, the stationary distribution, a simulation, and then time iteration and the endogenous grid method on the CARA household of the slides, both measured against the exact policy. Part 4 (persistent income) is for home. **Both tracks add a package this week, `quantecon` (Python) and `QuantEcon` (Julia). Pull before class and run the first cell of the notebook, which installs it.** The solution notebook is posted after the session. `Week_5/ps2_template.ipynb` is the template of problem set 2.

## Week 7

On **Thursday, 22.10.2026, 10:00 to 12:00** we fill in `Week_7/aggregation_and_young.ipynb` (Julia or Python track): the code behind the session 6 slides. Part 1 solves the CRRA household of the slides with the endogenous grid method of week 5 (given). Part 2 aggregates by Monte Carlo simulation and measures the sampling error. Part 3 is Young's method: the lottery, where the mass of one cell goes, the policy chain as a sparse matrix, the stationary distribution, and the checks of the slides. Four gaps, every part ends with a number from the slides to compare with. Nothing new to install. The solution notebook is posted after the session.

## Week 8

In the coding session after the midterm (Thursday, 29.10.2026) we work through `Week_8/profiling_and_equilibrium.ipynb` (Julia or Python track), after the session 8 slides. Part 1 is last week's code, given. Part 2 measures Monte Carlo against Young's method and profiles one evaluation of asset supply: timing the pieces, and the profiler of the standard library (session 8). Part 3 wraps the distribution into one equilibrium solver for Huggett and Aiyagari. Part 4 is an experiment: change the grid size and the tolerances of the solver and read off what each costs in time and in digits. No gaps this week, the code is complete; the work is to run it, read the output, and change the settings. Nothing new to install.

## Week 9

On **Thursday, 05.11.2026, 10:15 to 11:45** we fill in `Week_9/perturbation_and_klein.ipynb` (Julia or Python track): the code behind the session 9 slides. Part 1 writes the stochastic growth model as one system of equations `F(x', x) = 0` and finds its steady state. Part 2 linearizes it by finite differences. Part 3 solves the linear system with the eigen-decomposition of Blanchard and Kahn, part 4 with the generalized Schur decomposition of Klein, in a `solve_klein` of ten lines, and on a version of the model with static equations that only Klein can handle. Part 5 computes impulse responses and a simulation, checks both against the exact path of the Brock and Mirman benchmark, and then changes two parameters to the economy of problem set 1 and compares the linear policy with a global solution. Ten gaps, every part ends with a number from the slides to compare with. Nothing new to install. The solution notebook is posted after the session.

## Week 10

On **Thursday, 12.11.2026, 10:15 to 11:45** we fill in `Week_10/reiter_method.ipynb` (Julia or Python track): the code behind the session 10 slides, Reiter's method by hand. The economy has households with CARA utility, persistent income risk, and a constant probability of death, and its aggregate version of five equations is exact. Part 1 solves that aggregate version with the code of week 9. Part 2 solves the steady state on the grid (the EGM on marginal values, Young's method with newborns, bisection on the interest rate) and compares the policy and the distribution with the analytical ones. Part 3 builds Reiter's system with the histogram and the marginal values as variables, 801 of them, linearizes it, and solves it with Klein. Part 4 compares the impulse responses with the aggregate version, part 5 with the same economy without income risk. Eight gaps, every part ends with numbers to compare with. Python: nothing new to install. Julia: one new package, `GLM`, which the first cell installs. The solution notebook is posted after the session.

## Week 11

On **Thursday, 19.11.2026, 10:15 to 11:45** we fill in `Week_11/krusell_smith.ipynb` (Julia or Python track): the code behind the session 11 slides, the algorithm of Krusell and Smith (1998) on the simplest version of their economy. Part 1 solves the economy with a representative agent globally, with the endogenous grid method on a grid for capital and the aggregate state, simulates it, and fits a log-linear law of motion to the simulated capital stock. Part 2 solves the household of Krusell and Smith: the household of weeks 5 to 8 with aggregate capital and the aggregate state as two more state variables, given a perceived law of motion. Part 3 simulates the cross section with Young's method, period by period. Part 4 is the loop: solve, simulate, regress, and update the law of motion until it stops moving. Part 5 tests the law of motion and shows why the mean of the wealth distribution is enough to forecast prices. Eight gaps, every part ends with numbers to compare with. Python: nothing new to install. Julia: one new package, `GLM`, which the first cell installs. The solution notebook is posted after the session.

## Week 12

On **Thursday, 26.11.2026** we fill in `Week_12/neural_networks.ipynb` (Julia or Python track): the code behind the session 12 slides, neural networks from a regression to the stochastic growth model. Part 1 fits a regression with a network: a linear regression is a network without a hidden layer, trained by stochastic gradient descent and compared with OLS, and one hidden layer makes the regression nonlinear. Parts 2 to 4 solve the growth model of week 9 with the Euler equation method of Maliar, Maliar and Winant (2021): the policy is a network that returns the savings rate, the loss is the Euler residual one period forward with two independent shocks, and the training states come from simulating a batch of economies along. With log utility and full depreciation the network is checked against the closed form. Part 5 solves the economy with risk aversion of two and partial depreciation and compares it with the linear solution of week 9. Eight gaps, each followed by a test cell that checks your function on a small example, and every part ends with numbers to compare. **New packages:** PyTorch (`torch`) and `tqdm` in Python, `Flux` and `ProgressMeter` in Julia. Pull the repository and run the first cell of the notebook before the session, the installation takes a few minutes. The solution notebook is posted after the session.

## Week 13

On **Thursday, 03.12.2026** we fill in `Week_13/krusell_smith_network.ipynb` (Julia or Python track): the code behind the session 13 slides, an economy with heterogeneous households and aggregate risk, solved with the method of Maliar, Maliar and Winant (2021). The notebook is the notebook of week 12 with a few changes, and its functions have the same names. Part 1 sets up the economy, a version of Krusell and Smith (1998) with continuous shocks to labor productivity and to TFP, and the network: four inputs (cash on hand and labor productivity of the household, aggregate capital, TFP) and two outputs, the savings rate of week 12 and a multiplier for the borrowing limit. Part 2 builds the loss: the Euler residual for two independent draws of the shocks, as in week 12, and the Fischer-Burmeister residual of the borrowing limit. Aggregate capital tomorrow is the mean of what the households of a simulated panel save, so there is no perceived law of motion. Part 3 trains on the panel, part 4 measures the accuracy with the Euler equation error and looks at aggregate capital, the distribution of capital, and the consumption function. Five gaps, followed by a test cell, and every part ends with numbers to compare. Nothing new to install. The training takes about five minutes. The solution notebook is posted after the session.

## Problem sets and the final project

Problem sets are solved in teams of two and submitted through GitHub. There are three: PS 1 was due on Sunday, 27.09.2026, PS 2 was due on Tuesday, 20.10.2026, at 11:59, and PS 3 is due on Sunday, 22.11.2026, at 23:59. The midterm takes place in class on 28.10.2026, a mock exam is distributed on 21.10.2026. The final project (repository and write-up) is due on 20.12.2026 at 23:59, after the project presentations on Wednesday, 09.12. See the syllabus for details on grading and the AI policy.

The example solution to the coding part of problem set 1 is in `PS_1/ps1_solution.ipynb` (Julia or Python track).

## License

The material in this repository is released under the [MIT License](LICENSE).

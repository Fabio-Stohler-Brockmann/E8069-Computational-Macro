# Julia material

Code for the Julia track of the course. Each week has its own folder. The
Python track lives in `../Python` and covers the same content, pick one
language and stick with it.

## Setup

This folder is a Julia environment: `Project.toml` lists the packages we
use and `Manifest.toml` pins their exact versions, so that everybody in
class runs the same code. Install the packages once. Start Julia in this
folder (in VS Code: right click the `Julia` folder, "Open in Integrated
Terminal", then type `julia`), press `]` to enter the package mode and
run

```
activate .
instantiate
```

Press backspace to leave the package mode. The first `instantiate`
downloads and compiles Plots, IJulia and DataInterpolations, which takes a few minutes.

Tell VS Code to use this environment as well: click on the environment
name in the bottom status bar (it says `Julia env: ...`) and pick this
folder, or run "Julia: Change Current Environment" from the command
palette (`Ctrl+Shift+P`). From then on, the REPL that VS Code starts for
you has the packages available.

## Updating the environment after a pull

When a week adds a package (week 3 adds `DataInterpolations`, week 5 adds `QuantEcon`), the files
`Project.toml` and `Manifest.toml` in this folder change when you pull, but
the package is not on your laptop yet. You do not need to do anything: the
first code cell of the notebooks from week 5 on activates the course environment and
runs `Pkg.instantiate()`, which installs whatever is missing. The first run after
such a pull downloads and compiles the new package and can take a few minutes.

Only if that cell fails, install the packages by hand, as follows:

1. **Pull the course repository.** In GitHub Desktop: select the course
   repository, click "Fetch origin" and then "Pull origin". Or, in a terminal
   in the repository folder, run `git pull`.
2. **Open a terminal in VS Code.** Open the repository folder in VS Code (File,
   Open Folder), then open a terminal with Terminal, New Terminal (or
   ``Ctrl+` ``). The terminal starts in the repository folder, the one that
   contains `Julia/` and `Python/`.
3. **Move to the Julia folder.** Type

   ```
   cd Julia
   ```

   and press Enter. This works in PowerShell (Windows) and in the terminal on
   macOS and Linux. Check with `ls`: you should see `Project.toml` and
   `Manifest.toml`.
4. **Start Julia** in this folder by typing `julia` and pressing Enter. The
   prompt changes to `julia>`.
5. **Update the packages.** Press `]` to enter the package mode, the prompt
   changes to `(@v1.10) pkg>` (or your Julia version). Then run

   ```
   activate .
   instantiate
   ```

   `activate .` selects the course environment in this folder (the prompt now
   reads `(Julia) pkg>`), `instantiate` installs every package listed in
   `Manifest.toml` that is missing on your laptop. This downloads and compiles
   the new packages and can take a few minutes.
6. **Check.** Press backspace to leave the package mode, then type
   `using DataInterpolations`. If no error appears, you are done. Leave Julia
   with `exit()`.
7. **Restart the notebook kernel** if a notebook was open in VS Code while you
   did this (the restart button at the top of the notebook), so that it sees the
   new package.

If you started Julia somewhere else, you do not need to quit: in Julia, type
`cd("path/to/the/repository/Julia")` (with your path, forward slashes also work
on Windows), check with `pwd()`, and continue with step 5.

## How to run the notebooks

All material comes as Jupyter notebooks (`.ipynb`). The Julia kernel for
Jupyter is the package IJulia, which is part of the course environment
and gets installed by `instantiate` above. Run once, in the Julia REPL
with the environment active,

```
using IJulia
```

so that the kernel registers itself with Jupyter. Then open the notebook
in VS Code (the Julia and Jupyter extensions must be installed), pick the
Julia kernel in the top right corner when asked, and run the cells from
top to bottom with `Shift+Enter`. Read the output of each cell, and
change things to see what happens. Plots appear below the cell that
draws them.

If VS Code does not offer a Julia kernel, run `using IJulia; notebook()`
in the REPL instead, which opens the classic Jupyter interface in the
browser (it offers to install a private Jupyter the first time).

Two things that surprise newcomers: Julia indexes from 1, and the first
call of a function (and the first plot) is slow because Julia compiles it.
The second call is fast.

## Week 1: primer

Read before the next session. `Week_1/Week_1_revision.ipynb` introduces the
language constructs that the live coding in class uses, and nothing else, with the
growth model of session 1 as the running example (log utility, production
`k^α`, full depreciation, `α = 0.3` and `β = 0.96` as on the slides). It starts with how to select the course
environment in VS Code (see the setup section above). Five short parts, three
exercises at the end.

| Part | Language | Session 1 material |
| --- | --- | --- |
| 1. Arrays | `range`, `collect`, the dot for elementwise operations, `exp.` and `log.` | the capital grid, output `k^α`, the policy `αβ k^α`, an equidistant and a log spaced grid |
| 2. Containers | `Base.@kwdef` structs with keyword construction, named tuples | `par`, `mpar`, `gri` |
| 3. Functions | the short form `f(x) = ...`, the long form `function ... end`, applying a function to a vector with a dot | the utility function, the closed form value function `E + F ln k` and policy `αβ k^α`, evaluated on the grid |
| 4. Loops | `while` with a condition, here a tolerance and an iteration cap, `global`, `push!`, a `for` loop, `@printf` | the recursion `F_{n+1} = α + αβ F_n` run to its limit, the contraction factor `αβ` read off the distances |
| 5. Plots | `plot`, `plot!`, `scatter!`, `yaxis = :log10`, `hline!`, `layout` | the closed form value and policy functions with the steady state, the convergence of the recursion |

## Week 2: value function iteration on a grid

**In class.** `Week_2/vfi_on_grid.ipynb` is the notebook we fill in together in
session 2: the deterministic growth model of session 1, solved by value
function iteration on a grid, in the structure used by all later templates
(one container for the economic parameters, one for the numerical ones,
the grid, the meshes, the utility function, the loop with a timer, the
checks against the closed form). Gaps are marked `___`, each one is one line
of the pseudo-code on the slides. Section 6 holds the grid experiments, with
an empty cell to try them in. `Week_2/vfi_on_grid_solution.ipynb` is posted
after the session.

## Week 3: value function iteration off the grid

**In class.** `Week_3/vfi_off_grid.ipynb` continues with the growth model of
week 2, but the household may now choose capital between the grid points.
Part 1 zooms in on last week's policy, part 2 builds linear interpolation,
takes the natural cubic spline from the package `DataInterpolations` and checks
what the spline promises at the nodes (it goes through the points, its first and
second derivative are continuous), part 3 is golden section search, part 4 puts
the two together in the Bellman step. Part 5, Howard's improvement algorithm,
and the experiments of part 6 are for home. Gaps are marked `___`, the comment
next to each one says what goes in, and every part ends with a small test or a
number to compare. `Week_3/vfi_off_grid_solution.ipynb` is posted after the
session.

**New package.** Week 3 adds `DataInterpolations` to the environment. Update
the environment before class, see "Updating the environment after a pull"
above.

**AI-assisted coding.** `Week_3/ai_prompts.md` has the three prompts of the
exercise in class, the questions to discuss, the course policy in short, and
links to free courses on working with AI assistants.

## Week 5: Markov chains with QuantEcon, time iteration, and the endogenous grid method

**In class (Thursday, 08.10.2026).** `Week_5/markov_chains_and_egm.ipynb` has three parts.
Part 1 puts income on a grid with `tauchen` and `rouwenhorst` from the
`QuantEcon` package, prints and compares the transition matrices, computes the
stationary distribution and the moments of each chain for several persistences,
and simulates a path, by hand and with `simulate_indices`. Parts 2 and 3 solve
the CARA household of the session 5 slides with time iteration (expected
marginal utility as a matrix product, the Euler residual, vectorized bisection)
and with the endogenous grid method, and measure both against the exact policy.
Gaps are marked `___`, the comment next
to each one says what goes in, and every part ends with a number to compare.
`Week_5/markov_chains_and_egm_solution.ipynb` is posted after the session.

**New package.** Week 5 adds `QuantEcon` to the environment. Pull before class
and run the first cell of the notebook, which installs it (a few minutes the
first time), or follow "Updating the environment after a pull" above.

## Week 7: Monte Carlo against Young's method

**In class, Thursday 22.10., 10:00 to 12:00.** `Week_7/aggregation_and_young.ipynb`
has three parts. Part 1 solves the CRRA household of the session 6 slides with
the endogenous grid method of week 5 (given). Part 2 aggregates by Monte Carlo
simulation, one `interp1` per income state and period, and measures the
sampling error of the mean across seeds. Part 3 is Young's method: the lottery,
the row of the policy chain for one cell written out (where its mass goes), the
chain with `sparse(rows, cols, vals, n, n)` from `SparseArrays`,
`Q' * lam` to the stationary distribution, and the checks of the
slides. Gaps are marked `___`, the comment line above each one says what goes
in, and every part ends with a number from the slides to compare.
`Week_7/aggregation_and_young_solution.ipynb` is posted after the session.

## Week 8: profiling, and one equilibrium wrapper

**In class, the coding session after the midterm.**
`Week_8/profiling_and_equilibrium.ipynb` has four parts. Part 1 is last week's
code, given. Part 2 measures: Monte Carlo against Young in one table, the three
pieces of `A(r)` with `time()`, the sampling profiler `@profile` with `Profile.print`, and what the
profile says. Part 3 wraps the distribution into one `stationary_equilibrium`
that solves Huggett and Aiyagari from an `Economy` (borrowing limit, wage
function, demand function), with warm starts along the bisection. Part 4 runs
the same solver under five settings (grid size, tolerances) and prints the time,
the iteration counts, and the answer for each: change the list and see what a
setting costs. No gaps this week: the code is complete, the work is to run it
and read the output.

**Packages.** Nothing new in either week: everything is in the environment
since week 5 or ships with the language. Run the first cell once after pulling.

## Week 9: perturbation, Blanchard and Kahn, and Klein

**In class, Thursday, 05.11.2026, 10:15 to 11:45.**
`Week_9/perturbation_and_klein.ipynb` has five parts. Part 1 writes the
stochastic growth model as one function `F(x_next, x, par)` of the variables in
logs, states first, and finds the steady state. Part 2 computes the matrices
`A` and `B` of the linear system by central differences (`jacobian`,
`linearize`). Part 3 is `solve_bk`: `eigen` of `A \ B`, the count of stable
eigenvalues, and `H` and `G` from the left eigenvectors. Part 4 is
`solve_klein`: `schur` and `ordschur!` with the stable eigenvalues first, `H` and
`G` from the blocks of `Z`, `S`, and `T`, and the same model with output and
investment as named variables, where `A` is singular. Part 5 uses the solution:
`impulse_response`, `simulate` with a seeded generator against the exact path
of the benchmark, and the transfer to `gamma = 2`, `delta = 0.1` against a
global solution by the endogenous grid method (given) and the Euler equation
error of problem set 1. Ten gaps, marked `___`. The last cell is an experiment
with the persistence of TFP.

**Packages.** Nothing new: `LinearAlgebra`, `Random`, and `Statistics` ship
with Julia, `Plots` is in the environment. Run the first cell once after pulling.

## Week 10: Reiter's method

**In class, Thursday, 12.11.2026, 10:15 to 11:45.**
`Week_10/reiter_method.ipynb` has five parts. Part 1 calibrates the aggregate
economy (a PRANK, five equations) and solves it with `jacobian`, `linearize`,
and `solve_klein` of week 9, the last now with `schur(A, B)` in real
arithmetic. Part 2 solves the household on the grid: `egm_step` on log
marginal values, `lottery` and `transition_matrix` of week 8, `forward` with
newborns, bisection on `r`, and the comparison with the analytical policy and
the analytical CDF of cash on hand (`cdf(Normal(), z)` from `Distributions`).
Part 3 is Reiter's method: `unpack`, `pack`, and `F_reiter` with the histogram
(without its last bin), capital, TFP, and the marginal values in one vector of
801 entries, then `linearize` and `solve_klein`. Part 4 compares the impulse
responses with the aggregate economy, part 5 with the same economy without income risk. Eight
gaps, marked `___`. Part 3 takes a few seconds per cell.

**Packages.** One new entry in `Project.toml`: `Distributions`, which is
already installed as a part of `QuantEcon`. `LinearAlgebra`, `SparseArrays`,
and `Statistics` ship with Julia. Run the first cell once after pulling.

## Week 11: the Krusell and Smith algorithm

**In class, Thursday, 19.11.2026, 10:15 to 11:45.**
`Week_11/krusell_smith.ipynb` has five parts. Part 1 sets up the economy of
Krusell and Smith (1998), with the joint chain of the aggregate state and
employment in `gri.P[z, e, zp, ep]`, and solves its representative agent
version globally: `egm_step_ra` and `solve_ra` on a grid for `(K, Z)`,
`simulate_ra`, and `fit_law_of_motion`. Part 2 solves the household given a
law of motion `B`: `egm_step` and `solve_household` of week 7 with a
four-dimensional policy `C[i, e, k, z]`. Part 3 simulates the histogram along
one path of the aggregate state: `lottery`, `forward` (a loop over the cells
instead of a stored matrix), and `simulate`. Part 4 is the loop,
`solve_krusell_smith`. Part 5 tests the law of motion (`dynamic_forecast`) and
looks at the slope of the savings policy. Eight gaps, marked `___`. The loop of part 4
takes a few seconds.

**Packages.** One new entry in `Project.toml`: `GLM`, for the regression
(`lm`). Run the first cell once after pulling, it installs the package.
`Printf`, `Random`, and `Statistics` ship with Julia, `Plots` and
`DataInterpolations` are in the environment.

## Week 12: neural networks, from a regression to the growth model

**In class, Thursday, 26.11.2026.**
`Week_12/neural_networks.ipynb` has five parts. Part 1 fits a regression with
a neural network: `Dense(1 => 1)` is a linear regression, trained with
`train!` and Flux's `Descent` and compared with `lm`, and
`make_regression_network` adds a hidden layer. Part 2 writes the policy of
the growth model of week 9 as a
network (`make_network`, `policy`). Part 3 builds the loss of Maliar, Maliar
and Winant (2021): `next_state`, `euler_residual`, and `loss_aio` with two
independent shocks. Part 4 trains on a batch of simulated economies
(`solve_growth_model`) and measures the Euler equation error with quadrature
(`euler_error`), against the closed form with log utility and full
depreciation. Part 5 solves the economy with `γ = 2` and `δ = 0.1` and
compares the elasticities of the network policy with week 9. Eight gaps,
marked `___`, and after each cell with gaps a test cell that checks your
function on a small example. Each training run takes about ten seconds once
the code is compiled, and a bar shows its progress.

**Packages.** Two new entries in `Project.toml` that the notebook loads:
`Flux`, for neural networks, and `ProgressMeter`, for the progress bar. A
third entry, `KernelAbstractions`, only holds a package that Flux builds on at
a version that compiles on Windows. Run the first cell once after pulling, it
installs all of them. Do this before the session: installing and compiling
takes several minutes. `GLM`, `Plots`, and
`QuantEcon` are in the environment already.

## Week 13: heterogeneous households, solved with a neural network

**In class, Thursday, 03.12.2026.**
`Week_13/krusell_smith_network.ipynb` is the notebook of week 12 with a few
changes, for the economy of Maliar, Maliar and Winant (2021): a version of
Krusell and Smith (1998) with continuous shocks. The functions have the names
of week 12. Part 1 sets up the economy (`steady_state`, `prices`) and the
network (`make_network`, `policy`): four inputs, and two outputs, the savings
rate and a multiplier for the borrowing limit. Part 2 builds the loss:
`next_state` (aggregate capital tomorrow is the mean over the households of
the panel), `euler_residual`, `fischer_burmeister`, `borrowing_residual`, and
`loss_aio` with two independent draws of the shocks. Part 3 trains on a
simulated panel (`solve_model`). Part 4 simulates with the trained network
(`simulate`), measures the accuracy with the Euler equation error
(`euler_error`), and looks at aggregate capital, the distribution of capital,
and the consumption function. Five gaps, marked `___`, and a test cell that
checks your functions on small examples. The training takes about five
minutes, and a bar shows its progress.

**Packages.** Nothing new: `Flux` and `ProgressMeter` are in `Project.toml`
since week 12.

# Python material

Code for the Python track of the course. Each week has its own folder. The
Julia track lives in `../Julia` and covers the same content, pick one
language and stick with it.

## Setup

Create the course environment once. It pins the package versions so that
everybody in class runs the same code. In a terminal (Windows: Anaconda
Prompt), from this folder:

```
conda env create -f environment.yml
conda activate compmacro
```

Then tell VS Code to use it: open any `.py` file, run "Python: Select
Interpreter" from the command palette (`Ctrl+Shift+P`) and pick
`compmacro`.

If you prefer `pip` and virtual environments, the packages we need this
week are only `numpy` and `matplotlib` (plus `ipykernel` for running cells
in VS Code):

```
python -m venv .venv
.venv\Scripts\activate          (Windows)
source .venv/bin/activate       (macOS, Linux)
pip install numpy matplotlib ipykernel
```

## How to run the notebooks

All material comes as Jupyter notebooks (`.ipynb`). Open the notebook in
VS Code (the Python and Jupyter extensions must be installed), pick the
`compmacro` kernel in the top right corner when asked, and run the cells
from top to bottom with `Shift+Enter`. Read the output of each cell, and
change things to see what happens. Plots appear below the cell that
draws them.

If you prefer the classic interface, `jupyter lab` in a terminal with the
environment activated opens the notebooks in the browser.

## Week 1: primer

Read before the next session. `Week_1/Week_1_revision.ipynb` introduces the
language constructs that the live coding in class uses, and nothing else, with the
growth model of session 1 as the running example (log utility, production
`k^alpha`, full depreciation, `alpha = 0.3` and `beta = 0.96` as on the slides). It starts with how to select the course
environment in VS Code (see the setup section above). Five short parts, three
exercises at the end.

| Part | Language | Session 1 material |
| --- | --- | --- |
| 1. Arrays | `np.linspace`, elementwise arithmetic on arrays, `np.exp` and `np.log` | the capital grid, output `k^alpha`, the policy `alpha beta k^alpha`, an equidistant and a log spaced grid |
| 2. Containers | frozen dataclasses with keyword construction | `par`, `mpar`, `gri` |
| 3. Functions | `def` with a body and `return`, the `lambda` form, applying a function to an array | the utility function, the closed form value function `E + F ln k` and policy `alpha beta k^alpha`, evaluated on the grid |
| 4. Loops | `while` with a condition, here a tolerance and an iteration cap, lists and `append`, a `for` loop, f-strings | the recursion `F_{n+1} = alpha + alpha beta F_n` run to its limit, the contraction factor `alpha beta` read off the distances |
| 5. Plots | `plt.subplots`, `plot`, `scatter`, `semilogy`, `axhline`, `legend` | the closed form value and policy functions with the steady state, the convergence of the recursion |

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
takes the natural cubic spline from `scipy.interpolate.CubicSpline` and checks
what the spline promises at the nodes (it goes through the points, its first and
second derivative are continuous), part 3 is golden section search, part 4 puts
the two together in the Bellman step. Part 5, Howard's improvement algorithm,
and the experiments of part 6 are for home. Gaps are marked `___`, the comment
next to each one says what goes in, and every part ends with a small test or a
number to compare. `scipy` is part of the `compmacro` environment already.
If it is missing on your laptop, run `conda install -n compmacro scipy` in a terminal (or `pip install scipy` if you installed without conda). `Week_3/vfi_off_grid_solution.ipynb` is posted
after the session.

**AI-assisted coding.** `Week_3/ai_prompts.md` has the three prompts of the
exercise in class, the questions to discuss, the course policy in short, and
links to free courses on working with AI assistants.

## Week 5: Markov chains with QuantEcon, time iteration, and the endogenous grid method

**In class (Thursday, 08.10.2026).** `Week_5/markov_chains_and_egm.ipynb` has three parts.
Part 1 puts income on a grid with `qe.tauchen` and `qe.rouwenhorst` from the
`quantecon` package, prints and compares the transition matrices, computes the
stationary distribution and the moments of each chain for several persistences,
and simulates a path, by hand and with `MarkovChain.simulate_indices`. Parts 2
and 3 solve the CARA household of the session 5 slides with time iteration
(expected marginal utility as a matrix product, the Euler residual, vectorized
bisection) and with the endogenous grid method, and measure both against the
exact policy. Gaps are marked `___`,
the comment next to each one says what goes in, and every part ends with a
number to compare. `Week_5/markov_chains_and_egm_solution.ipynb` is posted
after the session.

**New package.** Week 5 adds `quantecon` to the environment. Either update the
environment with `conda env update -f environment.yml` from this folder, or
let the first cell of the notebook install it into the running kernel.

## Week 7: Monte Carlo against Young's method

**In class, Thursday 22.10., 10:00 to 12:00.** `Week_7/aggregation_and_young.ipynb`
has three parts. Part 1 solves the CRRA household of the session 6 slides with
the endogenous grid method of week 5 (given). Part 2 aggregates by Monte Carlo
simulation, one `np.interp` per income state and period, and measures the
sampling error of the mean across seeds. Part 3 is Young's method: the lottery,
the row of the policy chain for one cell written out (where its mass goes), the
chain as a `scipy.sparse` matrix from triplets, `Q.T @ lam` to the stationary distribution, and the checks of the
slides. Gaps are marked `___`, the comment line above each one says what goes
in, and every part ends with a number from the slides to compare.
`Week_7/aggregation_and_young_solution.ipynb` is posted after the session.

## Week 8: profiling, and one equilibrium wrapper

**In class, the coding session after the midterm.**
`Week_8/profiling_and_equilibrium.ipynb` has four parts. Part 1 is last week's
code, given. Part 2 measures: Monte Carlo against Young in one table, the three
pieces of `A(r)` with `time.perf_counter`, the profiler `cProfile` with `pstats`, and what the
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
`linearize`). Part 3 is `solve_bk`: `eig` of `A^{-1} B`, the count of stable
eigenvalues, and `H` and `G` from the left eigenvectors. Part 4 is
`solve_klein`: `scipy.linalg.ordqz` with the stable eigenvalues first, `H` and
`G` from the blocks of `Z`, `S`, and `T`, and the same model with output and
investment as named variables, where `A` is singular. Part 5 uses the solution:
`impulse_response`, `simulate` with a seeded generator against the exact path
of the benchmark, and the transfer to `gamma = 2`, `delta = 0.1` against a
global solution by the endogenous grid method (given) and the Euler equation
error of problem set 1. Ten gaps, marked `___`. The last cell is an experiment
with the persistence of TFP.

**Packages.** Nothing new: `scipy.linalg` ships with `scipy`, in the
environment since week 3. Run the first cell once after pulling.

## Week 10: Reiter's method

**In class, Thursday, 12.11.2026, 10:15 to 11:45.**
`Week_10/reiter_method.ipynb` has five parts. Part 1 calibrates the aggregate
economy (a PRANK, five equations) and solves it with `jacobian`, `linearize`,
and `solve_klein` of week 9, the last now with `ordqz(..., output="real")`.
Part 2 solves the household on the grid: `egm_step` on log marginal values,
`lottery` and `transition_matrix` of week 8, `forward` with newborns,
bisection on `r`, and the comparison with the analytical policy and the
analytical CDF of cash on hand (`scipy.stats.norm`). Part 3 is Reiter's
method: `unpack`, `pack`, and `F_reiter` with the histogram (without its last
bin), capital, TFP, and the marginal values in one vector of 801 entries, then
`linearize` and `solve_klein`. Part 4 compares the impulse responses with
the aggregate economy, part 5 with the same economy without income risk. Eight gaps, marked
`___`. Part 3 takes a few seconds per cell.

**Packages.** Nothing new: `scipy` and `quantecon` are in the environment since
week 5. Run the first cell once after pulling.

## Week 11: the Krusell and Smith algorithm

**In class, Thursday, 19.11.2026, 10:15 to 11:45.**
`Week_11/krusell_smith.ipynb` has five parts. Part 1 sets up the economy of
Krusell and Smith (1998), with the joint chain of the aggregate state and
employment in `gri.P[z, e, zp, ep]`, and solves its representative agent
version globally: `egm_step_ra` and `solve_ra` on a grid for `(K, Z)`,
`simulate_ra`, and `fit_law_of_motion`. Part 2 solves the household given a
law of motion `B`: `egm_step` and `solve_household` of week 7 with a
four-dimensional policy `C[i, e, k, z]`. Part 3 simulates the histogram along
one path of the aggregate state: `lottery`, `forward` (with `np.bincount`
instead of a stored matrix), and `simulate`. Part 4 is the loop,
`solve_krusell_smith`. Part 5 tests the law of motion (`dynamic_forecast`) and
looks at the slope of the savings policy. Eight gaps, marked `___`. The loop of part 4
takes a few seconds.

**Packages.** Nothing new: the notebook needs `numpy`, `scipy`, and
`matplotlib`. Run the first cell once after pulling.

## Week 12: neural networks, from a regression to the growth model

**In class, Thursday, 26.11.2026.**
`Week_12/neural_networks.ipynb` has five parts. Part 1 fits a regression with
a neural network: `nn.Linear(1, 1)` is a linear regression, trained with
`train` and `torch.optim.SGD` and compared with `linregress`, and
`make_regression_network` adds a hidden layer. Part 2 writes the policy of
the growth model of week 9 as a
network (`make_network`, `policy`). Part 3 builds the loss of Maliar, Maliar
and Winant (2021): `next_state`, `euler_residual`, and `loss_aio` with two
independent shocks. Part 4 trains on a batch of simulated economies
(`solve_growth_model`) and measures the Euler equation error with quadrature
(`euler_error`), against the closed form with log utility and full
depreciation. Part 5 solves the economy with `gamma = 2` and `delta = 0.1` and
compares the elasticities of the network policy with week 9. Eight gaps,
marked `___`, and after each cell with gaps a test cell that checks your
function on a small example. Each training run takes between ten seconds and
a minute, and a bar shows its progress.

**New packages.** Week 12 adds PyTorch to the environment (`pytorch` in
`environment.yml`, `torch` on pip) and `tqdm` for the progress bar. Either
update the environment with `conda env update -f environment.yml` from this
folder, or let the first cell of the notebook install them into the running
kernel. Do this before the
session, the download is about 200 MB on Windows and macOS.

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

**Packages.** Nothing new: PyTorch and `tqdm` are in the environment since
week 12.

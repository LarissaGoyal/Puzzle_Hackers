# Puzzle Hackers

An introduction to SAT solving. Over five weeks you will learn enough propositional logic to describe a problem precisely, write it as a set of clauses, and hand it to a SAT solver, a program that decides whether the clauses can all be satisfied at once. Along the way you will encode and solve well-known puzzles, study how solvers search, and finish by building a solver and a small project of your own.

No background in programming or logic is assumed.

## Plan

| Week | Topic | Materials |
|---|---|---|
| 1 | Python and propositional logic | `week_1/` |
| 2 | SAT solvers and encoding puzzles | `week_2/`, `dpll.html` |
| 3 | MaxSAT | released in week 3 |
| 4 | Building your own DPLL solver | released in week 4 |
| 5 | Mini-project: a short report and a five-minute demo | released in week 5 |

The plan may change slightly as we go. New material is added to this repository at the start of each week.

## Repository layout

```
Puzzle_Hackers/
├── README.md
├── Huth_and_Ryan.pdf               the reference textbook
├── dpll.html                       DPLL visualiser (open in a browser)
├── week_1/
│   ├── how_to_use_the_notebook.txt
│   ├── python.ipynb
│   └── week_1.txt                  reading and exercises from Huth & Ryan
└── week_2/
    ├── theory.pdf
    ├── pysat.ipynb
    ├── puzzles1.ipynb
    └── puzzles2.ipynb              optional this week
```

## Getting started

The notebooks (`.ipynb` files) run in a browser, with nothing to install.

1. Open [Google Colab](https://colab.research.google.com) and sign in with a Google account.
2. Choose **File → Upload notebook** and select the notebook.
3. Run cells one at a time with **Shift + Enter**, from top to bottom.

`week_1/how_to_use_the_notebook.txt` explains how notebooks work in more detail.

If you prefer to work on your own computer, install Python 3 and Jupyter, then install PySAT:

```
pip install python-sat
```

From week 2 on, the first cell of each notebook installs PySAT for you, so on Colab you only need to run that cell.

## Week 1: Python and propositional logic

- **`python.ipynb`** teaches the Python used in the rest of the project: values and variables, strings, lists, sets and dictionaries, conditions and loops, functions, recursion, reading and writing files, and errors. Each exercise is followed by a check cell that tells you whether your answer is correct.
- **`week_1.txt`** lists the sections to read from Chapter 1 of Huth & Ryan, *Logic in Computer Science* (2nd ed.), and the exercises to attempt. The book is `Huth_and_Ryan.pdf` in the main folder.

## Week 2: SAT solvers and encoding puzzles

Work through the material in this order.

1. **`theory.pdf`**: theory notes that continue from the week 1 reading. They cover:
   - the SAT problem, and why validity and entailment reduce to it;
   - CNF and DNF;
   - clauses, and turning constraints into clauses;
   - cardinality constraints ("at most one", "exactly one");
   - graph colouring as a worked example of modelling;
   - how the DPLL procedure searches for a satisfying valuation.

   Exercises are in Section 9. The five core exercises are for everyone; the extra practice is for those who want more.
2. **`pysat.ipynb`**: your first SAT solver. You represent formulas in CNF as Python lists, call a solver, read its models, and write formulas in the standard DIMACS file format. The exercises end with colouring a map.
3. **`puzzles1.ipynb`**: three puzzles, each harder than the last.
   - **Knights and Knaves**: turning any statement into clauses.
   - **The Eight Queens**: finding every solution, not just one.
   - **Sudoku**: solving the puzzle, and proving that its solution is unique.

**Optional: `puzzles2.ipynb`.** Two more puzzles, Minesweeper and Nonograms, for those who want to solve more. It is not required this week, but it may become part of next week's work, so anything you do now counts as a head start.

## DPLL visualiser

`dpll.html` shows, step by step, how the DPLL procedure from Section 8 of `theory.pdf` searches for a satisfying valuation. You type a formula in CNF (or pick one of the examples), and it draws the search tree as it grows: each decision step splits the tree, with T to the left and F to the right, and each assignment forced by unit propagation goes straight down. Alongside the tree it shows which clauses are satisfied and what has been assigned so far.

To use it, download the file and open it in any web browser. On GitHub, open the file and click **Download raw file**; GitHub itself only shows the code. It works offline, and nothing you type leaves your computer.

## Submitting your work

You submit work through your own copy, or **fork**, of this repository on GitHub. No knowledge of Git is needed: everything below is done in the browser.

### Once: make your fork

1. Create a free account at [github.com](https://github.com) if you do not have one.
2. Open this repository and click **Fork** (top right), then **Create fork**.
3. You now have a copy at `github.com/<your-username>/Puzzle_Hackers`. All your submissions go there.

### Every week: get the new material

New material is added to this repository at the start of each week; your fork does not receive it automatically. On the main page of your fork, click **Sync fork**, then **Update branch**.

Do not edit or replace the files that came from this repository. Put your work in the `submissions/` folder described below, so that syncing never runs into conflicts.

### Every week: submit

1. Finish the notebook and run every cell from top to bottom, so that the outputs are saved.
2. Download it. On Colab: **File → Download → Download .ipynb**.
3. On your computer, make a folder named `submissions`, and inside it a folder named after the week (`week_1`, `week_2`, ...). Put your completed notebooks in the week folder.
4. On the main page of your fork, click **Add file → Upload files** and drag the whole `submissions` folder onto the page. It is added to the `submissions` folder already in your fork, if there is one.
5. Write a short message such as `week 2 submission` and click **Commit changes**.
6. Open your notebook on GitHub and check that the outputs are visible.

Your fork should end up looking like this:

```
submissions/
├── week_1/
│   └── python.ipynb
└── week_2/
    ├── pysat.ipynb
    └── puzzles1.ipynb
```

To change a submission, upload the corrected notebook again in the same way; the new file replaces the old one.

If you already use Git, you can instead clone your fork, add your work under `submissions/week_1/`, `submissions/week_2/`, ..., and push.

## References

- M. Huth and M. Ryan, *Logic in Computer Science: Modelling and Reasoning about Systems*, 2nd ed., Cambridge University Press, 2004. Chapter 1.
- PySAT documentation: <https://pysathq.github.io>
- Further reading on SAT solving is listed in Section 10 of `theory.pdf`.
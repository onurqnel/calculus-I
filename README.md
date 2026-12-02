# Calculus I: SageMath Notebooks and Coursework

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

My work for **MATH 1110H (Calculus I)** at Trent University, Fall 2024, taught by Dr. Stefan Bilaniuk. I did it as a first-year B.Sc. Software Engineering student. The repo has my assignment and quiz submissions, plus **SageMath notebooks** where I solved assignment problems with code instead of by hand and checked the answers programmatically.

## What this shows

- **Computational problem solving.** I used SageMath (Python-based) for symbolic algebra, plotting, differential equations, series, and integration.
- **Checking my own results.** Notebooks verify solutions in code, for example `bool(dy_dx == x*y)` to confirm an ODE solution satisfies its initial condition. They also cross-check two methods against each other, such as a Riemann-sum limit versus `integral()`.
- **Documentation habits.** Each question is labelled in the code, with comments that map back to the assignment text.

## Contents

| Path | What's inside |
| --- | --- |
| [assignments/](assignments/) | Assignments 1 to 6 and the Pi assignment. Each folder has `submission.pdf` (my work) and, for assignments 2 to 5, `notebook.ipynb` (SageMath source with saved outputs). |
| [quizzes/](quizzes/) | Quizzes 1 to 11, with my `submission.pdf` and the instructor's solutions. |
| [exams/](exams/) | Instructor solutions for the midterm and final. |
| [docs/](docs/) | Course outline and README images. |

In total: 7 assignments, 11 quizzes, a midterm, a final, and 4 SageMath notebooks.

## Notebooks

| Notebook | Topics |
| --- | --- |
| [A2](assignments/a02/notebook.ipynb) | Plotting, solving polynomial equations, polynomial division over ℚ, comparing sin(x) and x, inverse of sinh |
| [A3](assignments/a03/notebook.ipynb) | Solving first-order ODEs with `desolve`, initial-value problems, symbolic verification, factoring a nonlinear ODE |
| [A4](assignments/a04/notebook.ipynb) | Closed-form summation formulas, geometric and telescoping series, limits of partial sums |
| [A5](assignments/a05/notebook.ipynb) | Riemann sums: setting up the right-hand rule, taking the limit symbolically, confirming with `integral()` |

| Plot from A2: sin(x) against x | Region from A5: ∫(x² − 1) dx |
| --- | --- |
| ![sin(x) vs x](docs/img/sin-vs-x.png) | ![Region under x² − 1](docs/img/integral-region.png) |

## Running the notebooks

The notebooks include saved outputs, so GitHub renders them without any setup. To re-run them:

1. Install [SageMath](https://doc.sagemath.org/html/en/installation/) (the notebooks were written with 10.4).
2. From the repo root, run `sage -n jupyter`.
3. Open any `assignments/aNN/notebook.ipynb` and select the **SageMath** kernel.

## My role

I am the sole author of everything labelled `submission.pdf` and of the notebooks. The solution PDFs (`instructor-solutions.pdf`, the exam solutions, and the course outline) were written by the instructor. They are included for reference only and are not covered by the license.

## License

The notebooks and my submissions are released under the [MIT License](LICENSE).

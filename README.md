# Penalty methods, visually

![Tests](https://github.com/Ryansanei/penalty-methods/actions/workflows/test.yml/badge.svg)
![JavaScript](https://img.shields.io/badge/JavaScript-no%20dependencies-3B22D6)
![Python](https://img.shields.io/badge/Python-standard%20library-3B22D6)
[![Live demo](https://img.shields.io/badge/live-demo-C4238F)](https://ryansanei.github.io/penalty-methods/)

**How do you solve a problem that has rules, using a solver that knows nothing about rules? Charge it a fine for breaking them.** This interactive project shows how that works, where it fails, and how to fix it.

[![A drone route is planned again as the penalty rises and the no-fly zones move](assets/demo.gif)](https://ryansanei.github.io/penalty-methods/)

## Try it live, no install needed

| Demo | What it shows |
|---|---|
| [**Drone route**](https://ryansanei.github.io/penalty-methods/?view=route) | Drag the no-fly zones and the route is planned again as you move them. |
| [**Quadratic penalty**](https://ryansanei.github.io/penalty-methods/?view=quad) | The answer gets closer to the boundary but always breaks the rule a little. |
| [**Linear penalty**](https://ryansanei.github.io/penalty-methods/?view=lin) | Once the penalty is large enough, the answer is exact. The curve gets a corner. |
| [**Log barrier**](https://ryansanei.github.io/penalty-methods/?view=bar) | The answer approaches from the allowed side and never crosses. |
| [**Gradient descent**](https://ryansanei.github.io/penalty-methods/?view=two) | A large penalty makes a simple solver very slow. Raising it in stages helps. |

It works on phones too, and switches between English and [Persian](https://ryansanei.github.io/penalty-methods/?lang=fa). Keys: `1` to `5` change the view, `Space` plays.

## Gallery

<table>
<tr>
<td align="center"><img src="docs/images/quadratic.png" width="400" alt="Quadratic penalty: 0.900 breaks the rule by 0.100"><br><sub>Quadratic penalty: close, but outside</sub></td>
<td align="center"><img src="docs/images/linear.png" width="400" alt="Linear penalty: exactly on the boundary"><br><sub>Linear penalty: exact from r = 2</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/images/barrier.png" width="400" alt="Log barrier: approaching from inside"><br><sub>Log barrier: always inside</sub></td>
<td align="center"><img src="docs/images/descent.png" width="400" alt="Gradient descent needs 448 steps at r = 99"><br><sub>Gradient descent: 448 steps at r = 99</sub></td>
</tr>
</table>

## The idea

To minimize $f(x)$ under a constraint, minimize a single function with no constraint at all:

$$Q_r(x) = f(x) + r\,[\text{violation}(x)]^2$$

For the smallest example, minimize $x^2$ subject to $x \ge 1$, the exact answer for each method is known:

| Method | Added term | Its answer | Side |
|---|---|---|---|
| Quadratic penalty | $r\,[1-x]_+^2$ | $r/(1+r)$ | outside, never arrives |
| Linear penalty | $r\,[1-x]_+$ | $\min(r/2,\ 1)$ | exact from $r = 2$ |
| Log barrier | $-\mu\ln(x-1)$ | $(1+\sqrt{1+2\mu})/2$ | inside, never arrives |

## The drone route

A route from A to B has 159 movable waypoints. The solver minimizes

```
160 · Σ |pᵢ₊₁ − pᵢ|²  +  r · Σ max(0, R − distance to zone centre)²
```

The first term keeps the route short and evenly spaced. The second is the fine for entering a zone. There are no walls anywhere.

Results on the first map:

| r | Route | Deepest cut into a zone | With a 50 m safety margin |
|---:|---:|---:|---:|
| 1 | 8.87 km | 257 m inside | 216 m inside |
| 10 | 9.13 km | 41 m inside | 10 m clear |
| 100 | 9.18 km | 5 m inside | 46 m clear |
| 1000 | 9.19 km | 0.8 m inside | 49 m clear |

Raising r alone never quite reaches a legal route. Planning for slightly larger zones does.

**Method.** Gauss–Newton with step halving. Each step solves one block-tridiagonal system, so a full plan takes a few milliseconds. The solver starts from the straight line and raises r in stages.

**Limits.** The problem is not convex, so the route is a good local answer, not always the shortest one. The zones are circles, and the model ignores wind, turning limits and battery.

## Why not just use a huge penalty?

Gradient descent on `x² + y² + r · max(0, 1 − x)²`, fixed step `1/(2 + 2r)`, start (0.2, 0.9), stop within 0.01 of the minimum:

| r | Steps, solved directly | Steps, raising r in stages |
|---:|---:|---:|
| 1 | 7 | 7 |
| 9 | 43 | 8 |
| 99 | 448 | 9 |
| 999 | 4498 | 10 |

The condition number is 1 + r. The gain from stages is larger here than usual, because the best y is the same in every stage.

## Slides and report

[![Four slides from the presentation](docs/images/slides.png)](docs/slides/penalty-methods-slides.pdf)

| | English | Persian original |
|---|---|---|
| Report, with the convergence proof | [Read online](docs/report.md) | [PDF](docs/persian/report-fa.pdf) · [Word](docs/persian/report-fa.docx) |
| Slides | [PDF](docs/slides/penalty-methods-slides.pdf) · [PowerPoint](docs/slides/penalty-methods-slides.pptx) | [PDF](docs/persian/slides-fa.pdf) · [PowerPoint](docs/persian/slides-fa.pptx) |

The PowerPoint files use the Vazirmatn font. Install it from `assets/` if the text looks different.

## Run it yourself

You only need this if you want to change the code. Download the repository and open `index.html`; it works offline.

```bash
python3 penalty_methods.py                  # tables for the three methods
python3 penalty_methods.py --plot           # figures, needs matplotlib
node --test tests/solver.test.js            # solver tests
python3 -m unittest discover tests          # Python tests
```

| File | Contents |
|---|---|
| `solver.js` | All the mathematics, with no drawing code |
| `app.js`, `style.css`, `index.html` | The interface |
| `penalty_methods.py` | The one-variable example as a command-line program |
| `tests/` | Checks against exact formulas, finite differences and geometry |

## Authors

[Sobhan Ebrahimi](https://github.com/Sobhan026), Sobhan Eskandari and [Ryan Sanei](https://github.com/Ryansanei), for a course on nonlinear optimization.

## Sources

- J. Nocedal and S. J. Wright, *Numerical Optimization*, 2nd ed., Springer, 2006, chapter 17.
- Carnegie Mellon University, *Convex Optimization*, Fall 2013, lecture 16, "Penalty Methods".
- S. Boyd and L. Vandenberghe, *Convex Optimization*, Cambridge University Press, 2004, chapter 11.

The Vazirmatn font is included under the SIL Open Font License (`assets/Vazirmatn-OFL.txt`).

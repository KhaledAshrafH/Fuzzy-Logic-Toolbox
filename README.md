<div align="center">

<img src="assets/cover.png" alt="Fuzzy Logic Toolbox cover" width="100%" />

# Fuzzy Logic Toolbox

**Build a fuzzy inference system in plain text (variables, triangular and trapezoidal sets, IF-THEN rules) and get a crisp, labelled answer, from the console or a Swing GUI that plots every membership function.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Java_Swing-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java Swing" />
  <img src="https://img.shields.io/badge/JFreeChart-C0392B?style=for-the-badge" alt="JFreeChart" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/fuzzy-logic-toolbox"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Fuzzy-Logic-Toolbox/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**Fuzzy Logic Toolbox** builds and runs **fuzzy inference systems** for the *Soft Computing* course at FCAI, Cairo University. You describe the problem in plain text: the input and output variables, their linguistic terms (*low*, *medium*, *high*…) and the IF-THEN rules that link them. The toolbox then turns crisp inputs into a crisp output and its label, for example **“The predicted risk is normal (37.5)”**.

It runs in two modes:

| | 🖥️ Console | 🪟 GUI |
|---|---|---|
| **Input** | Typed step by step from a menu | A text file with the same keystrokes, such as [`input.txt`](input.txt) |
| **Output** | Screen + `output.txt` | Result panel + `output.txt` in a folder you choose |
| **Charts** | | One JFreeChart window per variable |

<p align="center">
  <img src="assets/gui.png" alt="Fuzzy Logic Toolbox GUI showing the predicted risk and wash time" width="480" />
</p>

## 🔄 How It Works

```mermaid
flowchart LR
    A[Crisp inputs<br/>funding = 50<br/>experience = 40] --> B[Fuzzification<br/>degree of membership<br/>in every fuzzy set]
    B --> C[Inference<br/>NOT = 1 − μ<br/>AND = min · OR = max]
    C --> D[Aggregation<br/>strongest rule<br/>per output set]
    D --> E[Defuzzification<br/>weighted average<br/>of set centroids]
    E --> F[risk = 37.5<br/>label: normal]
```

1. **Fuzzification:** each input's crisp value is matched against the edges of every triangle (`TRI a b c`) or trapezoid (`TRAP a b c d`) to get its membership degree from 0 to 1.
2. **Inference:** for each rule, `not` is applied first, then `and`, then `or`. The result is the rule's firing strength.
3. **Aggregation:** each output set keeps the strongest rule that points to it.
4. **Defuzzification:** each output set is reduced to its centroid (the mean of its points), and the result is the average of the centroids weighted by those strengths.
5. **Label:** the output range `[0, upper]` is split into as many equal parts as there are sets, and the part the result falls in names it.

## 🧪 Example: Project Risk Estimation

The first system in [`input.txt`](input.txt) estimates a project's risk from its funding and its team's experience:

```text
proj_funding IN  [0,100]   very_low TRAP 0 0 10 30 · low TRAP 10 30 40 60 · medium TRAP 40 60 70 90 · high TRAP 70 90 100 100
exp_level    IN  [0,60]    beginner TRI 0 15 30    · intermediate TRI 15 30 45 · expert TRI 30 60 60
risk         OUT [0,100]   low TRI 0 25 50         · normal TRI 25 50 75       · high TRI 50 100 100
```

<p align="center">
  <img src="assets/charts-risk.png" alt="Membership function charts for proj_funding, exp_level and risk" width="100%" />
</p>

**Step by step for funding = 50 and experience = 40** (worked by hand and matched by the program):

| Step | Values |
|---|---|
| Fuzzification | funding: low **0.5**, medium **0.5** · experience: intermediate **0.33**, expert **0.33** |
| Rule 1: `proj_funding high or exp_level expert => risk low` | max(0, 0.33) = **0.33** → low |
| Rule 2: `proj_funding medium and exp_level intermediate => risk normal` | min(0.5, 0.33) = **0.33** → normal |
| Rules 3–5 (`medium and beginner`, `low and beginner`, `very_low and not expert`) | **0** |
| Centroids | low = 25 · normal = 50 · high = 83.3 |
| Weighted average | (0.33 × 25 + 0.33 × 50) / (0.33 + 0.33) = **37.5** |
| Label | 37.5 is in the second third of [0, 100] → **normal** |

The second system decides a washing machine's **wash time** from *dirt* and *fabric*, with rules such as `dirt small and not fabric soft or dirt medium and fabric soft => Wash_time small`:

<p align="center">
  <img src="assets/charts-wash.png" alt="Membership function charts for dirt, fabric and Wash_time" width="100%" />
</p>

Running `input.txt` in the GUI writes exactly the committed [`output.txt`](output.txt):

```text
Running the simulation...
Fuzzification => done
Inference => done
Defuzzification => done
The predicted risk is normal (37.5)
The predicted Wash_time is small (18.75)
```

## 📝 Input Format

The same commands work typed in the console or saved in a file for the GUI:

| Step | Command | Then type | Example |
|---|:-:|---|---|
| New system | `1` | A name, then a description that **ends with a period** | `Project Risk Estimation` |
| Add variables | `1` | `name IN\|OUT [lower,upper]` per line, then `x` | `exp_level IN [0,60]` |
| Add fuzzy sets | `2` | The variable's name, then `set TRI a b c` or `set TRAP a b c d` per line, then `x` | `expert TRI 30 60 60` |
| Add rules | `3` | `var set [and\|or [not]] var set … => out set [and out set]`, then `x` | `proj_funding very_low and not exp_level expert => risk high` |
| Run | `4` | One crisp value per input variable, in the order they were added | `50` then `40` |
| Close the system | `close` | | |
| Quit | `2` | | |

- A rule can set **several outputs** at once: `… => risk low and risk2 high` becomes one rule per output.
- Fuzzy sets can only be added after the variables, rules after the sets, and the simulation needs both sets and rules. Otherwise the menu prints a message such as `CANT START THE SIMULATION! Please add the fuzzy sets and rules first.`

> [!WARNING]
> **Known issues (found by running the program):**
> - **Whole numbers only.** Ranges, set points and crisp values are read as integers: typing `50.5` stops the program with `InputMismatchException`. The range parser also drops minus signs, so `[-10,10]` is read as `[10,10]`.
> - **If no rule fires** (for example funding = 35 and experience = 0), the weighted average is 0 / 0 and the program stops with `IndexOutOfBoundsException`.
> - The **label** comes from splitting `[0, upper]` into equal parts, not from the output sets, so it ignores the lower bound and can differ from the set with the highest membership.
> - After a simulation, console output is redirected to a file named `con.txt`. On Windows that name is the console device, so nothing changes; on Linux and macOS the menus disappear into a `con.txt` file.
> - In console mode, `output.txt` keeps every result since the program started, not only the last run.
> - `close` (any word starting with `c`) leaves a system, but the menu does not list it.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Java 15+ (text blocks, switch expressions); tested on JDK 21 |
| **GUI** | Java Swing (file choosers, result panel) |
| **Charts** | JFreeChart 1.0.1, JCommon 1.0.0 |
| **Fuzzy logic** | Triangular and trapezoidal membership functions, min / max / 1 − μ for AND / OR / NOT, Weighted-average defuzzification |

## 📁 Project Structure

```text
Fuzzy-Logic-Toolbox
├── src/Main.java          # everything: data classes, fuzzification, inference, defuzzification, console menus, Swing GUI, charts
├── Jar_File/              # jfreechart-1.0.1.jar, jcommon-1.0.0.jar
├── input.txt              # two example systems (project risk, wash time) for the GUI
├── output.txt             # the result of running input.txt
├── inputs.txt             # scratch notes and debug output from development
└── out/                   # compiled classes (committed)
```

## 🚀 Getting Started

**Prerequisites:** JDK 15 or newer.

```bash
git clone https://github.com/KhaledAshrafH/Fuzzy-Logic-Toolbox.git
cd Fuzzy-Logic-Toolbox
javac -cp "Jar_File/*" -d bin src/Main.java
java -cp "bin:Jar_File/*" Main
```

On Windows, use `;` instead of `:`. In IntelliJ IDEA, open the folder: the JFreeChart jars are already set up as libraries.

```text
Fuzzy Logic Toolbox
===================
1- Run with GUI
2- Run with Console
3- Quit
```

- **GUI:** choose `input.txt`, choose an output folder, and press **Run**. The result appears in the panel and in `output.txt`, and one chart opens for each variable.
- **Console:** follow the menus as in the [input format](#-input-format) table. You can also replay the example: `(echo 2; cat input.txt; echo; echo 3) | java -cp "bin:Jar_File/*" Main`, then read `output.txt`.\

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Ahmed Sayed | [@AhmedSayed117](https://github.com/AhmedSayed117) |
| Ebrahim Muhammed | [@EbrahimHeggy](https://github.com/EbrahimHeggy) |

## 🙏 Acknowledgments

Built for the *Soft Computing* course at the Faculty of Computers and Artificial Intelligence, Cairo University. Thanks to Dr. Samar Hesham for the guidance throughout the course.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>

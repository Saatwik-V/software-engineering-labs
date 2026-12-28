<picture>
  <source media="(max-width: 640px)" srcset="docs/assets/banner-phone.svg">
  <img src="docs/assets/banner.svg" width="100%" alt="SE Labs: seven software engineering labs covering requirements, Agile, architecture, AI-assisted coding, static analysis, coverage and fuzzing">
</picture>

<p align="center">
<br>
<b>Course work</b> &nbsp;·&nbsp; Software Engineering, PES University &nbsp;·&nbsp; PES1UG24CS509
</p>

## The seven labs

| Lab | Topic | What is in the folder |
|---|---|---|
| [1](Lab-1/) | Requirements and use cases | A requirements table, a UML use-case diagram and a use-case flow document |
| [2](Lab-2/) | Agile in Jira | Backlog creation and a sprint simulation |
| [3](Lab-3/) | Architecture | A UML component diagram and a written justification of the architecture chosen |
| [4](Lab-4/) | AI-assisted coding | Fixing a buggy checkers game with an LLM: the chat history and a recording before and after |
| [5](Lab-5/) | Static analysis | Pylint, Flake8 and Bandit reports before and after the fixes |
| [6](Lab-6/) | Code and branch coverage | Coverage tests for a gym membership module, with before and after screenshots |
| [7](Lab-7/) | Fuzz testing | Property-based tests with Hypothesis that found and fixed input-validation bugs |

## Two results worth opening

**Lab 5, static analysis.** One script went through three tools and three fix commits. The reports in the folder show Pylint going from 3.46 to 10.00, Bandit from 3 findings to 0 (including an SQL injection fixed with a parameterised query), and Flake8 from 6 violations to 0.

**Lab 7, fuzz testing.** Hypothesis generated inputs that crashed three functions in `gym_membership.py` on `None`, empty or malformed strings, division by zero, `nan` and `inf`. The functions were hardened and the 6 fuzz tests now pass.

## Run the code

Labs 5, 6 and 7 are the three with runnable code; the others are documents and recordings. You need Python 3.10 or newer. All commands below were run on Python 3.13 and give the results quoted in this README.

```bash
git clone https://github.com/Saatwik-V/se-labs-pes1ug24cs509.git && cd se-labs-pes1ug24cs509
python3 -m venv .venv && source .venv/bin/activate
pip install pytest pytest-cov hypothesis pylint bandit flake8
```

| Lab | Run from | Command | Expect |
|---|---|---|---|
| 5 | `Lab-5/` | `python wildlife_sightings.py` | the script's sightings summary |
| 5 | `Lab-5/` | `pylint wildlife_sightings.py` and `flake8 wildlife_sightings.py` and `bandit wildlife_sightings.py` | Pylint 10.00/10, no Flake8 output, no Bandit findings |
| 6 | `Lab-6/` | `pytest -q test_gym_membership.py` | 27 passed |
| 6 | `Lab-6/` | `pytest -q CodeCoverageTest_gym_membership.py BranchCoverageTest_gym_membership.py --cov=gym_membership --cov-branch --cov-report=term-missing` | 42 passed, 100% statement and branch coverage of `gym_membership.py` |
| 7 | `Lab-7/` | `pytest -q test_gym_membership.py` | 6 passed (Hypothesis generates the inputs) |
| 7 | `Lab-7/` | `python gym_membership.py` | asks for a plan code such as `GOLD-12` (interactive) |

Run each command from the folder named in the second column, because the tests import `gym_membership` from the folder they sit in. Lab 5 also lists its tools in [`Lab-5/requirements.txt`](Lab-5/requirements.txt), and the before and after reports in the same folder are the output of these tools.

<details>
<summary><code>ls</code>&nbsp; where the evidence is</summary>
<br>

- Lab 4 recordings: [`checkers_with_bugs.mp4`](Lab-4/checkers_with_bugs.mp4) and [`checkers_after_fixing_bugs.mp4`](Lab-4/checkers_after_fixing_bugs.mp4)
- Lab 5: [`issues.md`](Lab-5/issues.md) lists every finding with its line number and fix, and [`reflection.md`](Lab-5/reflection.md) has the written answers
- Lab 6: [`Code_coverage.png`](Lab-6/Code_coverage.png), [`Branch_coverage_initial_analysis.png`](Lab-6/Branch_coverage_initial_analysis.png) and [`Branch_Coverage_final_report.png`](Lab-6/Branch_Coverage_final_report.png)
- Lab 7: [`Lab_7_FuzzTesting_PES1UG24CS509.pdf`](Lab-7/Lab_7_FuzzTesting_PES1UG24CS509.pdf) with the terminal screenshots

</details>

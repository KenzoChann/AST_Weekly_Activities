# AST Weekly Activities
 
Weekly class practicals for **Automated Software Testing (192-211)** at Siam University. The exercises use Python and [pytest](https://docs.pytest.org/), starting with first assertions in Week 1 and ending with code coverage in Week 7.
 
## Topics by week
 
| Week | Folder | Topic | What it covers |
|---|---|---|---|
| 1 | `week1` | First tests | `assert`, testing simple functions, Roman numeral converter |
| 2 | `week2` | Test design | Positive, negative and boundary tests, clear names, independent tests |
| 3 | `week3` | Assertions | Lists, dicts, sets, floats with `approx`, exceptions, test classes |
| 4 | `week4` | Markers | `skip`, `skipif`, `xfail`, custom markers, `pytest.ini` |
| 4 | `week4/fixture-lab` | Fixtures | Setup and teardown, scopes, factories, shared fixtures in `conftest.py` |
| 5 | `week5_param-lab` | Parametrization | `parametrize`, test IDs, parametrized fixtures, CSV and JSON test data |
| 6 | `week6_mock_test` | Mocking | `Mock`, `patch`, `side_effect`, checking calls, retry logic |
| 7 | `week7_Coverage` | Coverage | `pytest-cov`, line and branch coverage, `.coveragerc` |
 
## Setup
 
You need Python 3 and two packages. The tests were last checked with Python 3.13, pytest 9.1 and pytest-cov 7.1.
 
```bash
# 1. Create a virtual environment
python -m venv .venv
 
# 2. Activate it
.venv\Scripts\activate         # Windows
source .venv/bin/activate      # macOS / Linux
 
# 3. Install the packages
pip install pytest pytest-cov
```
 
## Running the tests
 
**Go into a week's folder first, then run pytest there.** Running it from the top folder fails, because some weeks reuse the same file names and Week 5 opens its data files by relative path.
 
```bash
cd weekly-class-practical/week2
pytest
```
 
Useful options:
 
```bash
pytest -v                              # show each test name
pytest -s                              # show print() output (good for fixtures)
pytest test_bank.py                    # run one file
pytest test_grades.py::test_minimum_valid   # run one test
```
 
### Week 4: markers
 
`test_strict.py` uses an unregistered marker on purpose, to show what `--strict-markers` does. It stops the whole run, so leave it out:
 
```bash
cd weekly-class-practical/week4
pytest --ignore=test_strict.py             # everything else, including fixture-lab
pytest -m smoke --ignore=test_strict.py    # only the smoke tests
```
 
### Week 7: coverage
 
```bash
cd weekly-class-practical/week7_Coverage
pytest --cov                           # coverage for the whole folder
pytest --cov --cov-report=html         # HTML report in htmlcov/index.html
pytest --cov=shipping test_shipping_complete.py   # one module, one test file
```
 
`.coveragerc` turns on branch coverage and fails the run if the total is below 80%.
 
## Expected results
 
| Folder | Result |
|---|---|
| `week1` | 20 passed |
| `week2` | 24 passed |
| `week3` | 18 passed |
| `week4` (without `test_strict.py`) | 28 passed, 1 skipped, 1 xfailed, 1 xpassed |
| `week5_param-lab` | 57 passed, 1 xfailed |
| `week6_mock_test` | 22 passed |
| `week7_Coverage` | 14 passed, 92% coverage |
 
The Week 4 count includes the 22 tests in `fixture-lab`. On Windows, `test_hosts_file` is skipped because `/etc/hosts` does not exist there.
 
**Reading the results:** *skipped* means the test did not run, *xfailed* means it failed as expected, and *xpassed* means it was expected to fail but passed.
 
## Examples that are "bad" on purpose
 
These files show a problem rather than good practice:
 
| File | What it shows |
|---|---|
| `week2/test_bad.py` | One test checks too many things at once |
| `week2/test_dependent.py` | Tests share one account, so `test_withdraw` fails when run alone. `test_independent.py` is the fixed version |
| `week4/test_strict.py` | An unregistered marker causes a collection error |
| `week6_mock_test/test_problem.py` | The result depends on a random temperature. `test_solution_preview.py` fixes this with `patch` |
| `week7_Coverage/test_misleading.py` | Code runs and counts as covered, but nothing is really checked |
| `week7_Coverage/test_access_weak.py` | Reaches 100% coverage with only 2 of the 4 input combinations. `test_access_complete.py` tests all 4 |
 
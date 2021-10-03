The two reccomended python test frameworks we support are `pytest` and `unittest`.

## Running tests on GitHub Actions
We have an action workflow for running unit tests to check for regressions on pull requests as part of our CI strategy. The packages for the testing are configured by `Dockerfile.unittest`. 

## Running tests locally
### unittest
To run all unit tests using unittest:
1. Begin by installing unittest:
    ```bash
   pip install unittest
    ```
2. Run unittest in the project root:
    ```bash
    # From the root directory of the project
    python -m unittest
    ```

### pytest
To run all unit tests using pytest:

1. Begin by installing pytest:
    ```bash
   pip install pytest
    ```
2. Run pytest in the project root:
    ```bash
    # From the root directory of the project
    python -m pytest
    ```
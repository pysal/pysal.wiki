In order for packages to be included into `pysal` as a submodule, it must have a few things:

# Python version
- must support python 3. 

# Organization
- must be organized in the same hierarchy as [the submodule template](https://github.com/pysal/submodule_template). Note specifically:
    - `tests` inside of the package, rather than outside.
    - `data` within tests is only referred to by tests, and is used as comparison output for testing.
    - `notebooks` is outside of the package. 

# Documentation & testing
- must have unittesting on user-facing classes (those exposed by the API)
- must have docstrings for all user-facing functions
- must run these tests nightly (using either [nightli.es](https://nightli.es) or CRON jobs on travis)
- must have three notebooks in `notebooks`
- must host documentation

# Code Standards
- must only refer to data in `lib.examples`
- all file-level imports (those made at the top of a file) must be included in the package's `requirements.txt`
- all function-level imports (those made at the top of a function) must be decorated with the [`requires` decorator](https://github.com/pysal/libpysal/blob/master/libpysal/common.py#L104) or raises an explicit exception (i.e. `raise ImportError('this function requires `PACKAGE`, which is not installed.')) if its requirements are not met. 
- must be pep8 compliant. We recommend using [`autopep8`](https://github.com/hhatto/autopep8) to automatically convert non-compliant code, and using [`flake8`](http://flake8.pycqa.org/en/latest/) thereafter.
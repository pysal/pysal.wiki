In order for packages to be included into `pysal` as a submodule, it:
- must have unittesting on user-facing classes
- must have docstrings for all user-facing functions
- must run these tests nightly
- they must have three notebooks in `notebooks`
- they must refer to data in `lib.examples`
- they must only have module-level imports that the package supports in its `requirements.txt`
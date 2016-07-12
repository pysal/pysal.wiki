This is a checklist of things completed, in progress, or to be finished for @ljwolf's GSOC Project, taken from [RFC: 
Clarifying a Core Data Model for PySAL](https://gist.github.com/ljwolf/9730be2bfa14327a262d21e78d55d5f5#file-a-model-proposal-ipynb)

- [x] `pdio`: Pandas tools for PySAL, the engine of the labelled array API
    - [x] read/write operations that target Pandas Dataframes
- [ ] `geocomp`: tabular GIS for PySAL
    - [x] conversion interface between pdio's df+geo and geopandas
    - [x] extensions of shapely_ext to tabular GIS operations
    - [x] Wrap/replicate spatial table operations from geopandas (sjoin)
    - [ ] <s>NOGR pure python/cython GIS</s> targeting a reduced DE9IM
- [ ] work in mainline PySAL
    - [ ] make unlabelled array api consistent (shaping, typing)
    - [ ] dataframe-capable functions/methods in:
         - [x] `weights`: `from_dataframe`, `from_iterable` for polymorphic constructors
         - [ ] `spreg`: `from_formula`
         - [x] `ESDA`: `classify_series`, exploratory statistics `__init__` functions take series/frames
         - [x] `core`: `to_dataframe` as a file handle method
    - [ ] `cg: serialization changes to `__str__` and `__reduce__` <s>**REQUIRES NOGR**</s> does not.
    - [ ] close [flagged tickets](https://github.com/pysal/pysal/issues?q=is%3Aissue+is%3Aopen+label%3Aljwolf_GSOC)

### Before merging current feature branch (Due before midterm deadline):
- [x] Remove unused decorators from `pysal.common`. 
- [x] Add a `prefer_shapely` or `prefer_attributes` function to rebuild `ops.atomic` dispatch on the fly
- [x] Verify that `ops.tabular.join` has the right docstring & UX
- [x] See if spmin/spmax/sptrace can be removed from sputils:
    -  Not worth it. just because they've been made redundant by `.min()` working on sparse matrix doesn't mean we should make such a basic operation slower for the people who might import from sputils/utils. Though, adding a deprecation warning might be reasonable. 
- [x] Return/Readd `__author__` to:
    - [x] `Contigutiy.py`
    - [x] `Distance.py`
    - [x] `weights.py`
    - [x] `_contW_lists.py`
- [x] `HAC` estimators must have specifically **kernel** weights, not just any *W*. 
- [x] Pagination on `__all__` in `pysal.weights.user`.
- [x] `idVariable` must return to `rook_from_shapefile`
- [x] Superfluous space on l550 of `pysal.weights.user`
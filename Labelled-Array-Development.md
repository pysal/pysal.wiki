This is a checklist of things completed, in progress, or to be finished for @ljwolf's GSOC Project, taken from [RFC: 
Clarifying a Core Data Model for PySAL](https://gist.github.com/ljwolf/9730be2bfa14327a262d21e78d55d5f5#file-a-model-proposal-ipynb)

- [x] `pdio`: Pandas tools for PySAL, the engine of the labelled array API
    - [x] read/write operations that target Pandas Dataframes
- [ ] `geocomp`: tabular GIS for PySAL
    - [x] conversion interface between pdio's df+geo and geopandas
    - [x] extensions of shapely_ext to tabular GIS operations
    - [x] Wrap/replicate spatial table operations from geopandas (sjoin)
    - [ ] NOGR pure python/cython GIS
- [ ] work in mainline PySAL
    - [ ] make unlabelled array api consistent (shaping, typing)
    - [ ] dataframe-capable functions/methods in:
         - [x] `weights`: `from_dataframe`, `from_iterable` for polymorphic constructors
         - [ ] `spreg`: `from_formula`
         - [ ] `ESDA`: `classify_series`, exploratory statistics `__init__` functions take series/frames
         - [x] `core`: `to_dataframe` as a file handle method
    - [ ] `cg: serialization changes to `__str__` and `__reduce__` **REQUIRES NOGR**
    - [ ] close [flagged tickets](https://github.com/pysal/pysal/issues?q=is%3Aissue+is%3Aopen+label%3Aljwolf_GSOC)

Before merging current feature branch (Due before midterm deadline):
- [ ] Remove unused decorators from `pysal.common`. 
- [ ] Add a `prefer_shapely` or `prefer_attributes` function to rebuild `ops.atomic` dispatch on the fly
- [ ] Verify that `ops.tabular.join` has the right docstring & UX
- [ ] See if spmin/spmax/sptrace can be removed from sputils:
    -  *answer pending*
- [ ] Return/Readd `__author__` to:
    - [ ] `Contigutiy.py`
    - [ ] `Distance.py`
    - [ ] `weights.py`
    - [ ] `_contW_lists.py`
- `HAC` estimators must have specifically **kernel** weights, not just any *W*. 
- Pagination on `__all__` in `pysal.weights.user`.
- `idVariable` must return to `rook_from_shapefile`
- Superfluous space on l550 of `pysal.weights.user`
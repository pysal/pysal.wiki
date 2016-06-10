This is a checklist of things completed, in progress, or to be finished for @ljwolf's GSOC Project, taken from [RFC: 
Clarifying a Core Data Model for PySAL](https://gist.github.com/ljwolf/9730be2bfa14327a262d21e78d55d5f5#file-a-model-proposal-ipynb)

- [ ] pdio: Pandas tools for PySAL, the engine of the labelled array API
    - [ ] read/write operations that target Pandas Dataframes
- [ ] geocomp: tabular GIS for PySAL
    - [ ] conversion interface between pdio's df+geo and geopandas
    - [ ] resolve longstanding issue #474
    - [ ] extensions of shapely_ext to tabular GIS operations (dissolve, spatial join, etc), targeting feature completeness of GIS operations in geopandas
    - [ ] Wrap/replicate spatial table operations from geopandas (sjoin)
    - [ ] NOGR pure python/cython GIS
- [ ] work in mainline PySAL
    - [ ] make unlabelled array api consistent (shaping, typing)
    - [ ] dataframe- [ ]capable functions/methods in:
         - [ ] weights: `from_dataframe`, `from_iterable` for polymorphic constructors
         - [ ] spreg: `from_formula`
         - [ ] ESDA: `classify_series`, exploratory statistics `__init__` functions take series/frames
         - [ ] core: `to_dataframe` as a file handle method
    - [ ] cg: serialization changes to `__str__` and `__reduce__`
    - [ ] missing data masking
    - [ ] close [flagged tickets](https://github.com/pysal/pysal/issues?q=is%3Aissue+is%3Aopen+label%3Aljwolf_GSOC)
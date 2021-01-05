# Google Summer of Code 2021


[PySAL](https://github.com/pysal/pysal) is inviting students to join in PySAL's development by applying for
[Google Summer of Code 2020](https://summerofcode.withgoogle.com).
This is the sixth year PySAL will be seeking to participate, and are submitting underneath the
[NumFocus Organization](https://numfocus.org/programs/google-summer-code).

## Introduction

PySAL is an open source library of spatial analysis functions written in
Python intended to support the development of high level applications. See
our [documentation](https://pysal.org/pysal) for more
details. The
[developer guide](https://pysal.readthedocs.org/en/latest/developers/index.html)
describes in more details how to make contributions to PySAL and our work
flow for contributing to the project. Our
[issues](https://github.com/pysal/pysal/issues) are also on github, which
include bug reports and 'wishlist' items and enhancement plans and ideas.

If you are interested in participating in GSoC as a student, the best
approach is to become an active and engaged contributor to the project
right away. You should take a look at some of the
[existing issues](https://github.com/pysal/pysal/issues) on GitHub and
see if there are any you think you might be able to take a crack at.
Try submitting a pull request for something and start getting the hang
of the process and interacting with the PySAL code base and
[development community](https://github.com/orgs/pysal/people). 
It is a good idea to start on your proposal early, post a draft to the
[pysal chat room](https://gitter.im/pysal/pysal)
and iterate based on the feedback you receive. This will not only improve
the quality of your proposal, but also help you find a suitable mentor.

# Project Ideas

❗ ⚠️ **These need to be downsized in order to accommodate the changes to the GSOC program** ⚠️ ❗  

Below is a listing of possible projects that students might consider.
We also encourage students to propose their own projects, though several
of the following topics are relatively high on our priority list.
Our priority list is flexible, and it is important that the topic
matches the interest and background of the student.

When considering the following projects, don't be put off by the knowledge
prerequisites -- you don't need to be an expert, and there is some scope for
research and learning within the GSoC period. However, familiarity with and
interest in the subject area and involved technologies will be helpful!

## Raster awareness in PySAL

Throughout PySAL, much of the current functionality implemented is, in
principle, suitable for both vector and raster data. Examples of this 
include global and local statistics in `esda` like the Moran's I, (Spatial) 
Markov chains in `giddy`, or inequality and segregation measures in their
respective packages. Although PySAL methods abstract from
data sources, the library is currently designed to make workflows based on
vector much smoother than those on raster. However, applications of these methods that rely on raster rather
than vector data will likely appear more and more as new sources for data that
traditionally have been generated in vector format are being released in raster 
(e.g. population data in the [GHSL](https://ghsl.jrc.ec.europa.eu/), or
demographic statistics from the [WorldPop
project](https://www.worldpop.org/)).

This project will develop a thin layer that interfaces functionality in PySAL
with data provided in raster format. At their core, most methods in PySAL
require an array-like data structure (e.g. one/two-dimensional 
`numpy.ndarray`, `pandas.Series`/`pandas.DataFrame`) and a spatial weights
matrix expressed in the `pysal.lib.weights.W` form. An interface to raster
data will provide functionality to seamlessly build these objects from
rasters. Raster access will be offloaded to `rasterio`, but the project will
cover the steps required to transform the data structures provided by
`rasterio` into those that PySAL expects. This includes, for example: identify
missing values in the raster and eliminate them from the computation of
spatial weights matrix, reshaping and alignment of raster data with spatial
weights matrix, or processing of outputs from pysal to write them out using
`rasterio`. Once these steps have been accomplished, the project could also
identify areas in the analytical libraries of interest (e.g. `esda`, `giddy`)
that could be optimised to scale them to the size raster datasets usually
feature.

### Skills

- Experience in dealing with raster data (e.g. GeoTIFF), ideally in python
  (through `rasterio`)
- Familiarity with PySAL main data structures
- General familiarity with `pandas` and `geopandas` data structures
  (e.g. `Geo/DataFrames`, `Geo/Series`), and data manipulation operations
  available in `pandas`

### Related Readings

- Documentation for [`esda`](https://esda.readthedocs.io/en/latest/), 
  [`giddy`](https://giddy.readthedocs.io/en/latest/), 
  [`inequality`](https://inequality.readthedocs.io/en/latest/),
  [`segregation`](https://github.com/pysal/segregation)
- Documentation for [`rasterio`](https://rasterio.readthedocs.io/en/latest/)

### Difficulty Level: `low`/`intermediate`

### Mentors

- [Dani Arribas-Bel](https://github.com/darribas)
- [Serge Rey](https://github.com/sjsrey)
- [Levi Wolf](https://github.com/ljwolf)

## Panel Data Spatial Econometrics

With the exception of seemingly unrelated regressions (SUR), the models covered in pysal.spreg only deal with cross-sectional data. There is a lack of support to deal with common spatial panel model settings, i.e., situations with observations in both the spatial and time domain.

The goal of this project is to extend the functionality in pysal.spreg with data handling, estimation methods and specification tests for both static and dynamic spatial panel models. This will cover fixed effects as well as random effects specifications. The initial focus will be on models where the cross-sectional dimension dominates (N >> T), and include estimation methods and specification tests for spatial lag, spatial error and spatial Durbin specifications. The ultimate goal is to also include functionality to deal with more general spatial effects in models with both large N and large T.

### Skills
- Familiarity with pysal.spreg, Scipy sparse matrices (scipy.sparse) and Numpy
- Solid understanding of panel data econometrics and fundamentals of spatial econometrics

### Related Readings:
- Anselin, Luc, Julie Le Gallo and Hubert Jayet (2008).  Spatial panel econometrics. In L. Matyas and P. Sevestre (Eds.), The Econometrics of Panel Data, Fundamentals and Recent Developments in Theory and Practice (3rd Edition), pp. 627-662. Berlin: Springer-Verlag.
- Lee, Lung-Fei and Jihay Yu (2011). Estimation of spatial panels. Foundations and Trends in Econometrics 4, 1-164.
- Elhorst, J. Paul (2014). Spatial Econometrics, From Cross-Sectional Data to Spatial Panels. Berlin: Springer-Verlag.

### Difficulty Level: intermediate

### Mentors: Pedro Amaral, Luc Anselin, Sergio Rey


## spatial gaussian process models
Gaussian processes are becoming a critical part of machine learning. These models have fundamental utility in geographical applications because they allow us to model the effects of interactions between places. Spatial Gaussian processes are two-dimensional extension of the classic [one-dimensional Gaussian Process](https://scikit-learn.org/stable/auto_examples/gaussian_process/plot_gpr_noisy_targets.html#sphx-glr-auto-examples-gaussian-process-plot-gpr-noisy-targets-py). This project could include implementations of Kriging/co-Kriging or Bayesian Gaussian Process regression like [Gelfand et al (2003)](https://www.tandfonline.com/doi/abs/10.1198/016214503000170) in Python tools. This project encourages students to examine the implementation and exploration of Gaussian Processes for spatial data using [Scikit-Learn](https://scikit-learn.org/stable/modules/gaussian_process.html), [GPy](https://sheffieldml.github.io/GPy/), or [PyMC3](https://docs.pymc.io/Gaussian_Processes.html). 

### Related Reading
- [Introductory example from `sklearn`](https://scikit-learn.org/stable/auto_examples/gaussian_process/plot_gpr_noisy_targets.html#sphx-glr-auto-examples-gaussian-process-plot-gpr-noisy-targets-py)
- [Gaussian Processes for Machine Learning](http://www.gaussianprocess.org/gpml/chapters/RW.pdf)
- [MacKay's *Introduction to Gaussian Processes*](https://www.ics.uci.edu/~welling/teaching/KernelsICS273B/gpB.pdf)

### Skills
- interest in spatial statistics and machine learning
- experience with PyMC3, GPy, or Sklearn preferred

### Difficulty Level: `high`

### Mentors
- [Levi John Wolf](https://github.com/ljwolf)

## [ESDA enhancements](https://github.com/pysal/esda/issues/61) and/or [segregation statistic enhancements](https://github.com/pysal/segregation/issues/142) (updated for 2021)

Exploratory Spatial Data Analysis (ESDA) is one of the most important steps in understanding spatial data. There have been a range of statistics proposed over the years, with more on the horizon. However, there remains a need to implement these statistics in contemporary programming languages. PySAL is currently looking for a GSoC student that would be interested in implementing statistics like:

- multinomial join counts (i.e. multiclass/color)

- cage statistic criterion for aggregation error

- local gamma

- [Local Spatial Dispersion (LSD)](https://www.tandfonline.com/doi/full/10.1080/13658816.2017.1402914?casa_token=Tt2BJB5rQd4AAAAA%3AWzH4yurHaXw1gdrkQq4kBWpsggkHjVu7qZMlJC9CCvUpe_mJlCqMcAr0ytHUeiqSpH6JcMYGTgI8vg)

- [Distortion Index](https://github.com/pysal/segregation/issues/142) 

- [Rathelot's Index](https://github.com/pysal/segregation/issues/36)

- Expanding reporting capabilities of existing statistics in the submodule (e.g., Sokal VarI for local Moran, Saddlepoint approximation for local moran, [bootstrap inference for LOSH](https://link.springer.com/article/10.1007/s00168-014-0605-5), and others)


### Difficulty Level: dependent on the statistic, anywhere from `easy` to `high`

## Open Source Facility Location Modeling (spopt) Development 
Facility location modeling is critically important for both public- and private-sector application, planning, and decision-making contexts. Currently, most of the facility location modeling has been implemented by commercial software such as the Location-Allocation tool in ArcGIS Network Analyst. There are a few limitations to this widely used tool. First, it can only deal with network distance rather than other types of distance measures. Further, heuristic methods have been used to solve the optimization problems and the solution quality cannot be guaranteed. Some of the open-source tools have been developed in both Python and R on this topic such as [PySpatialOpt](https://github.com/apulverizer/pyspatialopt) and [Maxcovr](https://github.com/njtierney/maxcovr). However, the comprehensive development of an open-source facility location modeling toolset is needed to reduce the barrier to implement facility location modeling in the future. 

PySAL is currently looking for a GSoC student that would be interested in implementing models like:

- LSCP/MCLP/BCLP (coverage models)
- p-Median/p-Center (location-allocation models)
- p-Dispersion (dispersion model)
- implement model components such as facility capacity, demand unit shape, demand weight, distance metric, and solution approach by incorporating open-source GIS(networkX, geopandas, shapely) and optimization packages([PULP](https://github.com/coin-or/pulp)).

### Related Reading
- [Open-Source Approaches for Location Coverage Modelling](https://link.springer.com/chapter/10.1007/978-3-030-58232-6_7)
- [Business site selection, location analysis, and GIS](https://www.wiley.com/en-us/Business+Site+Selection%2C+Location+Analysis+and+GIS-p-9780470191064)
- [Location covering models: history, applications and advancements](https://www.springer.com/gb/book/9783319998459)

### Skills
- interest in facility location modeling and spatial optimization
- knowledge and experience with facility location modeling theories and optimization solvers are preferred

### Difficulty Level: intermediate

### Mentors
- [Levi John Wolf](https://github.com/ljwolf)
- [Qunshan Zhao](https://github.com/qszhao)

## Point pattern analysis extension

Point pattern analysis is a fundamental  discipline to GIS and spatial statistics. It is the study of the spatial arrangement of points in space. [PySAL/pointpats](https://pointpats.readthedocs.io/en/latest/) was developed to accommodate the need for high-level, easy to use functionality for statistical analysis of planar point patterns in Python. 

The goal of this project is to extend methodologies of existing point pattern analysis in PySAL and pointpats, i.e. through clustering workflows, and implement new functionality to allow for the analysis of the relationship between two or more point patterns, while keeping an eye on analysis performance. This project could include the implementation of functionality to facilitate a workflow for cluster analysis: though reducing point cloud dimensionality, clustering point clouds with existing clustering methodology and hulling identified clusters. Visualisations that allow for the comparison and quick iteration over different clustering methodologies could be developed for [`pysal/splot`](https://splot.readthedocs.io/en/latest/) and exposed in `pysal/pointpats`. Additionally, this project encourages students to examine the implementation and suitability of methodologies for [`comparative or relational analysis`](https://www.seas.upenn.edu/~ese502/NOTEBOOK/Part_I/5_Comparative_Analyses.pdf) between two or more point patterns in Python, i.e. [Wasserstein distance in `Scipy`](https://docs.scipy.org/doc/scipy-1.4.1/reference/generated/scipy.stats.wasserstein_distance.html#scipy.stats.wasserstein_distance).


### Skills
- Ideally experience with spatial statistics, spatial clustering and point pattern analysis
- Familiarity with PySAL and pointpats main data structures
- Familiarity with visualisation in `matplotlib`, and data analysis with `sklearn` and `scipy`

### Related Readings:
- Documentation for [`pointpats`](https://pointpats.readthedocs.io/en/latest/), and [`sklearn.cluster`](`https://scikit-learn.org/stable/modules/clustering.html#clustering`)
- [`Introduction to point pattern analysis’](https://mgimond.github.io/Spatial/point-pattern-analysis.html)
- [`Examples for Indices of Dependence Between Types in Multivariate Point Patterns`](https://onlinelibrary.wiley.com/doi/abs/10.1111/1467-9469.00165)

### Difficulty Level: `intermediate`

### Mentors:
- [Stefanie Lumnitz](https://github.com/slumnitz)
- [Levi John Wolf](https://github.com/ljwolf)
- [Serge Rey](https://github.com/sjsrey)


## Other

PySAL is an open source project and as such we invite contributions from any
interested developer. If you have an idea for an enhancement for PySAL please
contact one of the [developers](https://github.com/orgs/pysal/people) to
discuss the possibilities for the project in GSOC20.

Some of the above guidelines were 'borrowed' from previously successful GSoC
Mentoring Organizations, such as [Julia](http://julialang.org) and
[Statsmodels](http://statsmodels.sourceforge.net).

## Timeline

- January 29 19:00 UTC 	Mentoring organizations can begin submitting applications to Google
- February 19 19:00 UTC 	Mentoring organization application deadline
- February 19 - March 8 	Google program administrators review organization applications
- March 9 19:00 UTC 	List of accepted mentoring organizations published
- March 9 - March 29 	Potential student participants discuss application ideas with mentoring organizations
- March 29 18:00 UTC 	Student application period begins
- April 13 18:00 UTC 	Student application deadline
- May 3 18:00 UTC 	Student slot requests due from Org Admins
- May 13 18:00 UTC 	Student Project selections due from Org Admins
- May 17 18:00 UTC 	Accepted student projects announced

**Community Bonding Period**
 	
Students get to know mentors, read documentation, get up to speed to begin working on their projects
- June 7 	Coding officially begins!
- July 12 18:00 UTC 	Mentors and students can begin submitting Phase 1 evaluations
- July 16 18:00 UTC 	Phase 1 Evaluation deadline

**Work Period**
 	
Students work on their project with guidance from Mentors
- August 16 - 23 18:00 UTC 	Final week: Students submit their final work product and their final mentor evaluation
- August 23 - 30 18:00 UTC 	Mentors submit final student evaluations
- August 31 	Final results of Google Summer of Code 2021 announced

Source: https://developers.google.com/open-source/gsoc/timeline
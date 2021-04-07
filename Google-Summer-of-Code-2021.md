# Google Summer of Code 2021


[PySAL](https://github.com/pysal/pysal) is inviting students to join in PySAL's development by applying for
[Google Summer of Code 2021](https://summerofcode.withgoogle.com).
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

Below is a listing of possible projects that students might consider.
We also encourage students to propose their own projects, though several
of the following topics are relatively high on our priority list.
Our priority list is flexible, and it is important that the topic
matches the interest and background of the student.

When considering the following projects, don't be put off by the knowledge
prerequisites -- you don't need to be an expert, and there is some scope for
research and learning within the GSoC period. However, familiarity with and
interest in the subject area and involved technologies will be helpful!


## [ESDA enhancements: New Estimators](https://github.com/pysal/esda/issues/61) and/or [segregation statistic enhancements](https://github.com/pysal/segregation/issues/142)

Exploratory Spatial Data Analysis (ESDA) is one of the most important steps in understanding spatial data. There have been a range of statistics proposed over the years, with more on the horizon. However, there remains a need to implement these statistics in contemporary programming languages. PySAL is currently looking for a GSoC student that would be interested in implementing statistics like:

- multinomial join counts (i.e. multiclass/color) (`intermediate`)

- cage statistic criterion for aggregation error (`hard`)

- local gamma statistic (`easy`)

- [Local Spatial Dispersion (LSD)](https://www.tandfonline.com/doi/full/10.1080/13658816.2017.1402914?casa_token=Tt2BJB5rQd4AAAAA%3AWzH4yurHaXw1gdrkQq4kBWpsggkHjVu7qZMlJC9CCvUpe_mJlCqMcAr0ytHUeiqSpH6JcMYGTgI8vg) (`intermediate`)

- [Distortion Index](https://github.com/pysal/segregation/issues/142) (`easy`)

- [Rathelot's Index](https://github.com/pysal/segregation/issues/36) (`easy`)

- [Distance decay/variogram estimators](https://github.com/pysal/esda/issues/125) (`intermediate`)

- Lee's local spatial pearson statistic and local aspatial pearson/local Tau migration from `giddy`.

- [Local neighbour match test](https://doi.org/10.1111/gean.12237) (`easy`)

- Expanding reporting capabilities of existing statistics in the submodule (e.g. Saddlepoint approximation for local moran, [bootstrap inference for LOSH](https://link.springer.com/article/10.1007/s00168-014-0605-5), and others) (`easy`)

### Difficulty Level: dependent on the statistic, anywhere from `easy` to `hard`. 

### Mentors
- Jeff Sauer (@jeffcsauer)
- Levi Wolf (@ljwolf)
- Serge Rey (@sjsrey)

## Interfaces for consistent statistical analysis

Our packages for exploratory spatial data analysis (ESDA), spatial regression, and map classification are thoroughly-used parts of our library. The APIs for these different packages vary significantly, and can be challenging for new users. Setting out a clear and consistent pattern, such as that defined in [Scikit-Learn](https://scikit-learn.org/stable/developers/develop.html), can make our library easier to compose, use, and extend. Thus, this project would accept students interested in exploring a code covenant for these packages. The code would primarily be *interface*, not *statistical* code, and we would be seeing students to
1. separate estimation, validity-checking, and diagnostic code from our current clases
2. co-develop (or adopt existing) consistent APIs for supervised and unsupervised geographical estimators
3. implement these new classes using a mix-in strategy, as seen in Scikit-Learn, alongside the stripped-down functions for estimation. 

### Mentors
- Levi Wolf (@ljwolf)
- Dani Arribas-Bel (@darribas)
- Serge Rey (@sjsrey)

## Open Source Facility Location Modeling (spopt) Development 

Facility location modeling is critically important for both public- and private-sector application, planning, and decision-making contexts. Currently, most of the facility location modeling has been implemented by commercial software such as the Location-Allocation tool in ArcGIS Network Analyst. There are a few limitations to this widely used tool. First, it can only deal with network distance rather than other types of distance measures. Further, heuristic methods have been used to solve the optimization problems and the solution quality cannot be guaranteed. Some of the open-source tools have been developed in both Python and R on this topic such as [PySpatialOpt](https://github.com/apulverizer/pyspatialopt) and [Maxcovr](https://github.com/njtierney/maxcovr). However, the comprehensive development of an open-source facility location modeling toolset is needed to reduce the barrier to implement facility location modeling in the future. 

PySAL is currently looking for a GSoC student that would be interested in working with the [`spopt`](https://github.com/pysal/spopt) package to implement models like:

- Location Set Covering Problem
- Maximum Coverage Location Problem 
- Branch Coverage Location Problem 
- p-Median/p-Center (location-allocation models)
- p-Dispersion (dispersion model)
- implement model components such as facility capacity, demand unit shape, demand weight, distance metric, and solution approach by incorporating open-source GIS(networkX, geopandas, shapely) and optimization packages([PULP](https://github.com/coin-or/pulp)).
- see examples [in `pysal/spaghetti`](https://pysal.org/spaghetti/notebooks/facility-location.html)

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
- [James Gaboardi](https://github.com/jGaboardi)

## Point pattern analysis extension

Point pattern analysis is a fundamental discipline to GIS and spatial statistics. It is the study of the spatial arrangement of points in space. [PySAL/pointpats](https://pointpats.readthedocs.io/en/latest/) was developed to accommodate the need for high-level, easy to use functionality for statistical analysis of planar point patterns in Python. 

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
discuss the possibilities for the project in GSOC21.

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
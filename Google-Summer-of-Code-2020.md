# Google Summer of Code 2020


[PySAL](https://github.com/pysal/pysal) is inviting students to join in PySAL's development by applying for
[Google Summer of Code 2020](https://summerofcode.withgoogle.com).
This is the fifth year PySAL will be seeking to participate, and are submitting underneath the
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

## Project Ideas

Below are a listing of possible projects that students might consider.
We also encourage students to propose their own projects, though several
of the following topics are relatively high on our priority list.
Our priority list is flexible, and it is important that the topic
matches the interest and background of the student.

When considering the following projects, don't be put off by the knowledge
prerequisites -- you don't need to be an expert, and there is some scope for
research and learning within the GSoC period. However, familiarity with and
interest in the subject area and involved technologies will be helpful!

	

# GSOC brainstorming

## raster awareness for pysal [Dani, Serge, Levi, ...]

- weights & API compatibility to treat rasters as first class citizens

- optimization of the raster case, in that there’s a simpler graph required for the regular graph

- fragstats equivalent for ESDA?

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


## spatial gaussian process models [Levi]

- specifically, on top of sklearn, gpflow, or gpy

## ESDA enhancement ([esda#61](https://github.com/pysal/esda/issues/61))

- local join counts

- multinomial join counts (i.e. multiclass/color)

- multivariate join count statistics (i.e. more than one binary variate)

- cage statistic criterion for aggregation error

- local gamma

- multivariate geary (d) [ljwolf/multi_c.py](https://gist.github.com/ljwolf/302d6e1a7dbef5b5cdb57f27ee881db5)

- local indicator of spatial heterogeneity (LOSH, getis & ord?)


## spopt models [Serge, Levi, ...]

- [facility location models](https://onlinelibrary.wiley.com/doi/book/10.1002/9780470432761) 

## Point pattern extensions [Stef, Serge, Levi, Dani...]
- extending pointpats
  - allowing comparisons of patterns
  - visualization
  - co-location?


## Other

PySAL is an open source project and as such we invite contributions from any
interested developer. If you have an idea for an enhancement for PySAL please
contact one of the [developers](https://github.com/orgs/pysal/people) to
discuss the possibilities for the project in GSOC20.

Some of the above guidelines were 'borrowed' from previously successful GSoC
Mentoring Organizations, such as [Julia](http://julialang.org) and
[Statsmodels](http://statsmodels.sourceforge.net).

## Timeline

- January 15-Feb 5 - sub-organization applications due
- February 5-19 - organizations reviewed by Google
- February 20 - List of accepted mentoring organizations published
- February 20-March 16 Student participants discuss application ideas with mentoring organizations
- March 16 - Application period begins
- March 31 - Student application deadline
- April 27 - Accepted student proposals announced
- April 27 - May 18 - community bonding
- May 18 - Coding begins!
- August 10-17 - final week
- August 25 - Final results of Google Summer of Code 2020 announced

Source: https://developers.google.com/open-source/gsoc/timeline
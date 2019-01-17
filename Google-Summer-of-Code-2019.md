# Google Summer of Code 2018


[PySAL](https://github.com/pysal/pysal) is inviting students to join in PySAL's development by applying for
[Google Summer of Code 2018](https://developers.google.com/open-source/gsoc/).
This is the third year PySAL will be seeking to participate, and we hope
to again work under the umbrella of the
[Python Software Foundation](http://python-gsoc.org/) (PSF).

## Introduction

PySAL is an open source library of spatial analysis functions written in
Python intended to support the development of high level applications. See
our [documentation](https://pysal.readthedocs.org/en/latest/) for more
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

## Guidelines and Prerequisites

Students should start by reading the
[guidelines](https://wiki.python.org/moin/SummerOfCode/Expectations) for
participation. Google also provides guidelines to
[help with writing a proposal](http://write.flossmanuals.net/gsocstudentguide/writing-a-proposal/)
as part of their
[GSoC Student Guide](http://write.flossmanuals.net/gsocstudentguide/what-is-google-summer-of-code/).
It is a good idea to start on your proposal early, post a draft to the
[pysal-dev mailing list](https://groups.google.com/forum/#!forum/pysal-dev)
and iterate based on the feedback you receive. This will not only improve
the quality of your proposal, but also help you find a suitable mentor.

Please note that as a sub-organization of the PSF (and active members of the Python community), we ask that all mentors and students working with PySAL abide by the
[Python Community Code of Conduct](https://www.python.org/psf/codeofconduct/).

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



### Geovisualization Module

PySAL was originally conceived as a library implementing advanced spatial
statistics and econometric methods. Given that there were many different
visualization toolkits in the Python ecosystem as well as GIS packages,
visualization was not a focus of our library. However, over time users of PySAL
wanted the ability to visualize the results of the computations that the
analytical components provided. In response a contributed module
[viz](https://github.com/pysal/pysal/wiki/PySAL-Visualization-Project) was
developed to explore alternative approaches towards providing light-weight
visualization for PySAL.

The goal of the viz module is to provide a simple to use and lightweight
interface that connects PySAL to different popular visualization toolkits.
While much progress has been made, there is more that can be done on the viz
project as the visualization space is one that is constantly evolving.

Specific activities for the viz project include:

- Refinement and extension of the matplotlib interface (e.g. legends, [views for analytics](https://github.com/pysal/pysal/wiki/PySAL-Visualization-Project#common-views), regression object plots)
- Development of interactive visualizations in jupyter
- Exploration of potential interfaces for alternative packages (e.g., Bokeh, folium, D3)
- Exploration of collaboration with [geopandas](https://github.com/geopandas)

Difficulty level: **intermediate**

Mentors: [Dani Arribas-Bel](https://github.com/darribas), [Serge Rey](https://github.com/sjsrey), [Joris Van den Bossche](https://jorisvandenbossche.github.io/)

### Bayesian Spatial Models

Many of the models in `pysal.spreg` have long been able to be estimated using Bayesian methods. However, due to the lack of support for the simultaneous autoregressive specifications in common Bayesian spatial analysis packages, many statistical users end up writing custom Gibbs samplers for new model specifications. 

To help the Bayesian computation community in Python and the spatial analysis community generally, a project demonstrating implementations of the common simultaneous autoregressive spatial model specifications in `pysal.spreg`, in addition to spatial gaussian process models, conditional autoregressive models, geographically-weighted regressions, or spatial kernel regressions, would provide a set of common reference implementations for Bayesian Spatial Econometrics. These implementations could target either [PyMC3](https://github.com/pymc-devs/pymc3) or [Stan](https://github.com/stan-dev/pystan), but the goal would be to provide examples that allow HMC techniques to be used to estimate common spatial econometric models. 

To make these estimation techniques efficient, we anticipate interested candidates possibly needing familiarity with sparse matrix techniques & libraries in python, namely `theano.sparse` and `scipy.sparse`. This module may be rolled together with with the new multilevel model estimators in [`spvcm`](https://github.com/pysal/spvcm) or local model estimators in [`mgwr`](https://github.com/pysal/mgwr). Together, this would include any custom classes, distributions, or utilities required to state & estimate models efficiently in either PyMC3 or Stan, as well as examples demonstrating how to do so. 

Skills:
- Familiarity with Theano, Numpy, Stan, and PyMC3
- Background or familiarity with econometric methods and techniques
- Basic understanding of Bayesian statistics, particularly Bayesian linear models or Gaussian process models 

Related Readings:
- Bannerjee, G. and B. Carlin and A. Gelfand. 2014. *Hierarchical Modeling and Analysis for Spatial Data*
- LeSage, J. and R.K. Pace. 2010. *Introduction to Spatial Econometrics*

Related Viewings:
- Van den Bossche, Joris, Dani Arribas-Bel, Sergio Rey, and Levi Wolf. [Introduction to Geospatial Data Analysis and with Python](https://youtu.be/kJXUUO5M4ok)
- Anselin, Luc. [Spatial Data Science](https://www.youtube.com/playlist?list=PLzREt6r1Nenlu-
MBaxCRL2KZNk62n7o1g). 


Difficulty Level: **intermediate**

Mentors: [Levi John Wolf](https://github.com/ljwolf), [Serge Rey](https://github.com/sjsrey)

### PySAL Refactoring
We have begun a major refactoring of the library as described [here](
https://github.com/pysal/pysal/wiki/pysal3). This project would be perfect for a student who is interested in learning how a library can be redesigned for improved modularity, while maintaining backwards compatibility.

Difficulty level: **intermediate**

Mentors: [Serge Rey](https://github.com/sjsrey),  [Dani Arribas-Bel](https://github.com/darribas), [Wei Kang](https://github.com/weikang9009)


### Other

PySAL is an open source project and as such we invite contributions from any
interested developer. If you have an idea for an enhancement for PySAL please
contact one of the [developers](https://github.com/orgs/pysal/people) to
discuss the possibilities for the project in GSOC19.

Some of the above guidelines were 'borrowed' from previously successful GSoC
Mentoring Organizations, such as [Julia](http://julialang.org) and
[Statsmodels](http://statsmodels.sourceforge.net).




## Timeline

- January 15-Feb 4- sub-organization applications due into PSF
- February 26 - organizations announced
- February 27-March 20 students discuss applications with mentoring organizations
- March 25 - April 9th Student application period
- May 6 Accepted student proposals announced
- May 6 - May 27 community bonding
- May 27 - Aug 26 coding
- August September 3 results announced

Source: https://developers.google.com/open-source/gsoc/timeline

## Student Application Template

Python Software Foundation's student [application template](https://wiki.python.org/moin/SummerOfCode/ApplicationTemplate2016).
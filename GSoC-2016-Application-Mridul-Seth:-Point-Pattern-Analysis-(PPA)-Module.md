This application is based on [ApplicationTemplate2016](https://wiki.python.org/moin/SummerOfCode/ApplicationTemplate2016) 


## sub org info

##### Which python sub-org are you applying to work with?

PySAL

## student info

* **Name:** Mridul Seth
* **GitHub:** [MridulS](https://github.com/MridulS)
* **Email:** seth.mridul@gmail.com
* **Time Zone:** UTC +5:30 IST
* **GSoC Blog RSS feed:** https://summercode2016.wordpress.com/

**About:** Hello, I am third year undergraduate student at BITS Pilani KK Birla Goa Campus double majoring in Mathematics and Electronics Engineering. I have been using python for over 2.5 years now and I am comfortable with git. I [participated in GSoC 2015](http://www.google-melange.com/gsoc/project/details/google/gsoc2015/mridulseth/5668600916475904) and successfully completed the project as a student with [NetworkX, Python Software Foundation](https://github.com/networkx/networkx). 

## code sample
Link to a patch/code sample, preferably one you have submitted to your sub-org (*)

* [Replace deprecated np.rank with np.ndim #748](https://github.com/pysal/pysal/pull/748)
* [[WIP] Add J function to network submodule #752](https://github.com/pysal/pysal/pull/752)
* [Add initial unittests for centrography #26](https://github.com/sjsrey/pysal/pull/26)
* [Add initial tests for pointpattern and some code improvement in pointpattern.py #25]
(https://github.com/sjsrey/pysal/pull/25)
* [Add superimpose to point pattern #30
](https://github.com/sjsrey/pysal/pull/30)
* [Add unique to point pattern #34](https://github.com/sjsrey/pysal/pull/34)
* [Fixed logical bug in PointPattern #29
](https://github.com/sjsrey/pysal/pull/29)
* [Add centrography methods to the namespace #27
](https://github.com/sjsrey/pysal/pull/27)
* [Add flip coordinates to point pattern #35](https://github.com/sjsrey/pysal/pull/35)


More to come :)

## project info

##### Proposal Title: 
PySAL: Extending Point Pattern Analysis (PPA) Module

##### Proposal Abstract:

The goal of this project is to create a comprehensive Point Pattern Analysis (PPA) module with a clean API and robust tests. The initial work has been started in [this branch](https://github.com/sjsrey/pysal/tree/points_contrib/pysal/contrib/points). The project will also include creating example jupyter notebooks and documentation. [spatstat](https://github.com/spatstat/spatstat) will serve as a good reference to start with.

Specific activities/goals of this project as mentioned on the [ideas age](https://github.com/pysal/pysal/wiki/Google-Summer-of-Code-2016):

* additional tests/additional test coverage
* optimization of envelopes and simulation based inference
* algorithmic improvements and speedups
* additional statistical tests and generating processes
* development of educational resources

  
##### Proposal Detailed Description/Timeline (*):

The initial weeks of this project will focus on creating robust tests for already implemented functions and classes. Extending the PointPattern Class(Should match the functionality of http://www.inside-r.org/packages/cran/spatstat/docs/ppp.object) and updating the jupyter example notebooks will take place in the initial weeks 

##### Week 1 (23rd May - 29th May) - Week 2 (30th May - 5th June)

* Work on implementing a thorough testing routine
* Review and extend the base API of PointPattern class
* Updating the documentation and examples
* Juypter notebooks

The next couple of weeks will focus on extending the Window class and implementing Pixel_Image class, these can also be used to represent point pattern data.
##### Week 3 (6th June - 12th June) - Week 4 (13th June - 19th June)

* Work on implementing a thorough testing routine
* Review PointPattern class
* Work on extending base API of Window.
* Updating the documentation and examples
* Jupyter notebooks

##### Week 5 (20th June - 26th June) - Week 6 (27th June - 3rd July)

* Work on implementing a thorough testing routine
* Review PointPattern class and Window Class
* Work on implementing base API of Pixel_Image.
* Updating the documentation and examples
* Jupyter notebooks

After implementing the base classes, we'll work on various statistics of point pattern (with marks). Currently G, F, J, K and L functions are available for point patterns. The next part of project will look into optimising these functions and respective envelope simulations and working on multimark G, K, J functions.

##### Week 7 (4th July - 10th July) - Week 9 (18th July - 24th July)

* Review Pixel_Image.
* Optimising implemented functions
* Adding support for multimark functions (bivariate, dot)
* Updating the documentation and examples
* Jupyter notebooks

Currently we have PoissonPointProcess and PoissonClusterPointProcess simulations. Extend the planar point simulation to include various processes like Matérn Model I/II inhibition, Simple Sequential Inhibition, Thomas, Matérn Cluster, etc.

##### Week 10 (25th July - 31st July) - Week 11 (1st August - 7th August)

* Implementing new point process simulations.
* Updating the documentation and examples
* Jupyter notebooks


##### Week 12 (8th August - 14th August) - Week 13 (15th August - 23rd August) [Final Week]

* Review the work done over the summer
* Bug fixes
* Code clean up.
* Updating the documentation and examples
* Jupyter notebooks

## other commitments

##### Do you have any other commitments during the main GSoC time period, May 23rd to August 23rd?

N/A

##### Have you applied with any other organizations? If so, do you have a preferred project/org? (This will help us in the event that more than one organization decides they wish to accept your proposal.)

N/A


## extra information

##### University info

* University Name: BITS Pilani KK Birla Goa Campus, India
* Major: Mathematics + Electronics Engineering
* Current Year and Expected Graduation date: 3rd year, May 2018
* Degree (e.g. BSc, PhD): MSc(Hons.) and B.E.(Hons)
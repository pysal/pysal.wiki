This template is available with more examples/explanation at
http://python-gsoc.org/studenttemplate.html

# Sub-org name
Sub-organization: PySAL

# Student info
* Name: Stefanie Lumnitz
* GitHub: slumnitz
* Email: stefanie.lumnitz@gmail.com
* Tel.: +1 604 356 4349
* Time Zone: Pacific (UTC -8)
* GSoC Blog: stefgsoc.wordpress.com

# University info
* University Name: University of British Columbia (Canada)
* Research interests: data science, remote sensing, environmental policy
* Research project: Deep learning, google street view imagery and remote sensing for improved bio-surveillance in urban areas.
* Degree: MSc. by Research

# Code sample:
I have contributed to PySal viz package in the following pull requests:

* Improve code and documentation of `viz.plot.mplot` #1022 - https://github.com/pysal/pysal/pull/1022

* Fixed imports and typos in `mapping_guide.ipynb` #1024 - https://github.com/pysal/pysal/pull/1024

Pull request #1022 showcases my Matplotlib experience.

# Project info
## Proposal Title:  "PySAL - Geovisualization Module"

## Proposal Abstract: To Do

## proposal Description:

The goal of the viz module is to meet the growing demand for a simple to use, lightweight interface that connects`PySAL` to different popular visualization toolkits. The viz module will ultimately provide the users with both, static plots ready for publication and simple vizualizations that allow for quick iteration over ideas to interactively explore their data. For more detailed information please see the viz module website: https://github.com/pysal/pysal/wiki/PySAL-Visualization-Project.

The viz module is structured into three levels with the high-level providing visualization functions for end users. The two lower layers are mostly created already, setting the basis for this project to design and implement new high-level functionality. So far the exisitng Moran plot (https://github.com/pysal/pysal/blob/master/pysal/contrib/viz/plot.py) provides a great example of how such functionality could look like. Initial work on LISA and Choropleth maps has been started in the project but many functions remain to be coded. Besides refining existing plots, common views indicate that the `matplotlib` interface needs to be extended by new maps (Join Count BW, regression maps), scatter plots (space-time LISA, bivariate LISA, pairwise regression plots ...) and many more visualizations. 

Next to functional static plots the project will leverage more recent visualization technologies of the constantly evovling visualization space.
This geovisualization project provides the scope to incorporate interactive vizsualizations developed in jupyter within the viz module. It allows for exploration of potential new interfaces for alternative packages like Bokeh (plots with interacticities such as tooltips and zooming) and Folium (for plotting on top of web-sourced base layers, e.g. OpenStreetMap). Finally, we will explore possibilities to collaborate with geopandas. 

Additionally, we will refacture the module to ensure all functionality can be accessed in the `contib.viz` namespace and work towards its inclusion into the `PySAL` user guide.


## Schedule and Deliverables:
Project milestones are described next.

### Prepare for the project and interact with mentors - Community bonding period
I will familiarize myself with the PySAL code base and overall structure to easily integrate work on the viz component in PySAL (e.g. developer guidelines:  https://github.com/pysal/pysal/wiki). I will read relevant scientific literature about visualizations to be implemented during this GSoC (e.g. LISA plots, ...). Additionally, my main concern during the bonding period is to interact with my mentors and figure out small details about the features I intend to implement.

### Refinement and extension of the Matplotlib interface - 4 weeks

MILESTONE by end of week 4: Prototype examples of select views using Matplotlib and create API to implement viz as a module. Include examples in PySAL documentation. 

* **week 1 - Scatterplots**: Improve exisitng Space-time LISA and Bivariate LISA code. Prototyping different scatterplots (e.g. Pairwise regression plots, observed vs. simulated envelopes ....) in Matplotlib that have already been identified as needed by the PySAL community.  

* **week 2 - Maps**: Improve exisitng maps like Choropleth visualizations. Prototype needed map visualizations in Matplotlib (e.g. LISA, Join Count (BW), Regression maps).

* **week 3 & 4**: Prototype time series (spatial dynamics) visualization. Create API for viz module implementation and update documentation.


### Development of interactive visualizations in Jupyter - 4 weeks

MILESTONE by end of week 8: Implement interactive visualizations using the Bokeh package in the viz module. Create API and update documentation. 

* week 5

* week 6

* week 7

* week 8
Create API for interactive visualization prototype in viz module and update documentation.

### Exploration of potential interfaces for alternative packages - 2 weeks

MILESTONE by end of week 10:

* week 9

* week 10

### Exploration of collaboration with geopandas - 2 weeks

MILESTONE by end of week 12:

* week 11

* week 12



# other commitments

I plan to attend the SciPy conference from 11 to 15 of July.

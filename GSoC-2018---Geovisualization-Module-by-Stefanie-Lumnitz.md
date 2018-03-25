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
I have contributed to PySal `viz` module in the following pull requests:

* Improve code and documentation of `viz.plot.mplot` #1022 - https://github.com/pysal/pysal/pull/1022

* Fixed imports and typos in `mapping_guide.ipynb` #1024 - https://github.com/pysal/pysal/pull/1024

Pull request #1022 showcases my Matplotlib experience.

# Project info
## Proposal Title:  "PySAL - Geovisualization Module"

## Proposal Abstract: 
The goal of this project is to design and implement a visualization module in PySAL, the `viz` module. This will meet the growing demand for a simple to use, lightweight interface that connects PySAL to different popular visualization toolkits. The `viz` module will ultimately provide the users with both static plots ready for publication and interactive visualizations that allow for quick iteration and data exploration. In a first phase we will therefore create different visualizations in both a static version with Matplotlib and an interactive version with Bokeh. We will then create a common API for easy access to both versions. After adding documentation we will be able to provide a complete and user friendly module. Finally, we will explore how alternative visualization packages, like Vega, could be integrated into the `viz` module in future. 

## Proposal Description:

The goal of the `viz` module is to meet the growing demand for a simple to use, lightweight interface that connects PySAL to different popular visualization toolkits. The `viz` module will ultimately provide the users with both, static plots ready for publication and simple visualizations that allow for quick iteration over ideas to interactively explore their data. For more detailed information please see the `viz` module website: https://github.com/pysal/pysal/wiki/PySAL-Visualization-Project.

The `viz` module is structured into three levels with the high-level providing visualization functions for end users. The two lower layers are mostly created already, setting the basis for this project to design and implement new high-level functionality. So far the existing Moran plot (https://github.com/pysal/pysal/blob/master/pysal/contrib/viz/plot.py) provides a great example of how such functionality could look like. Initial work on LISA and choropleth maps has been started in the project but many functions remain to be coded. Besides refining existing plots, common views indicate that the Matplotlib interface needs to be extended by new maps (Join Count BW, regression maps), scatter plots (space-time LISA, bivariate LISA, pairwise regression plots ...) and many more visualizations. 

Next to functional static plots the project will leverage more recent visualization technologies of the constantly evolving visualization space.
This geovisualization project provides the scope to incorporate interactive visualizations developed in Jupyter within the `viz` module. It allows for exploration of potential new interfaces for alternative packages like Bokeh (plots with interactivity such as tooltips and zooming) and Folium (for plotting on top of web-sourced base layers, e.g. OpenStreetMap).

Additionally, we will refactor the module to ensure all functionality can be accessed in the `contrib.viz` namespace and work towards its inclusion into the PySAL user guide.


## Schedule and Deliverables:
Project milestones are described next.

### Prepare for the project and interact with mentors - Community bonding period
I will familiarize myself with the PySAL code base and overall structure to easily integrate work on the `viz` component in PySAL (e.g. developer guidelines:  https://github.com/pysal/pysal/wiki). I will read relevant scientific literature about visualizations to be implemented during this GSoC (e.g. LISA plots, ...). Additionally, my main concern during the bonding period is to interact with my mentors and figure out small details about the features I intend to implement.

### Phase I: Development of static and interactive Scatterplot functionality - 6 weeks

MILESTONE by end of week 6: Prototype examples of select scatterplots using Matplotlib for a static and Bokeh for an interactive visualization built in Jupyter. Create common API for static and interactive plotting. Include examples in PySAL documentation. 

* **week 1 & 2 - blueprint scatterplots**: Improve existing static Space-time LISA and Bivariate LISA code in Matplotlib. Prototype interactive Space-time LISA and Bivariate LISA code in Bokeh.

* **week 3 - prototype common API**: Start design of common API for both static and interactive visualizations, which will provide a blueprint for all other visualizations created at a later point in time. Therefore engage in discussions and consensus building with the whole development team. This will continue over the next weeks and will be finalized by the end of phase I. Prototype common API for both static and interactive visualization, e.g. a pattern to select geopandas columns and a plotting backend:
```
gdf = geopandas.read_file(filename)
mplot(gdf, values='vals', weights='w', 
      title='Interactive Moran's I plot',
      method='interactive')
```

* **week 4 & 5 - prototype scatterplots**: Prototype different additional static and interactive scatterplots (e.g. Pairwise regression plots, observed vs. simulated envelopes ....) in Matplotlib and Bokeh that have already been identified as needed by the PySAL community. 

* **week 6 - finalize API and documentation**: Finalize common API blueprint and create API for all existing static and interactive plot pairs. Build the documentation for the `viz` module and a gallery of plots (using `sphinx-gallery`)
in the html documentation.

Improve existing maps like choropleth visualizations. Prototype needed map visualizations in Matplotlib (e.g. LISA, Join Count (BW), Regression maps).


### Phase II: Development of static and interactive map and other custom functionality - 4 weeks

MILESTONE by end of week 10: Prototype examples of select maps and other custom visualizations using Matplotlib for a static and Bokeh for an interactive visualization built in Jupyter. Include examples in PySAL documentation. 

* **week 7 & 8 - maps**: Improve existing static maps like choropleth visualizations. Prototype needed static map visualizations in Matplotlib (e.g. LISA, Join Count (BW), Regression maps) and interactive maps in Bokeh. 

* **week 9 - custom visualizations**: Prototype needed static and interactive custom visualizations (e.g. Rose diagram plotting the output of `pysal.spatial_dynamics.directional.rose`, Lorenz curve) in Matplotlib and Bokeh.

* **week 10 - integrate in `viz` module**: Create API for new static and interactive visualization prototypes in `viz` module and update documentation.


### Phase III: Exploration of potential interfaces for alternative packages - 2 weeks
Phase I and II have produced a complete and user friendly visualization module. In the last two weeks we explore how a Vega backend could be integrated into the `viz` module in the future. We do this using a single well understood map (choropleth).

MILESTONE by end of week 12: Vega implementation of chorophleth map and example in Jupyter of potential future API to call Vega implementation.

* **week 11 - create Vega choropleth example**: Create a Vega implementation of the choropleth map.

* **week 12 - develop PySAL to Vega bridge**: Develop a PySAL to Vega bridge in order to pass PySAL data to Vega for visualization. Finalize common API design for Vega implementation.


# Other commitments

I plan to attend the SciPy conference from 11 to 15 of July.
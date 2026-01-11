

[PySAL](https://github.com/pysal/pysal) is inviting students to join in PySAL's development by applying for
[Google Summer of Code 2026](https://summerofcode.withgoogle.com).
This is the eleventh year PySAL will be seeking to participate.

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
[pysal discord](https://discord.gg/BxFTEPFFZn)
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


## Implementation of Spatial Polarization Indices

### Description

This project will implement a new family of **spatial polarization indices** in the PySAL ecosystem. Spatial polarization captures patterns of spatially concentrated advantage and disadvantage that are not well described by traditional measures of spatial inequality. Unlike existing approaches that rely on exogenously defined regions, these indices integrate **distributional polarization** with **spatial adjacency** to identify **endogenous, spatially coherent clusters** of economic advantage and disadvantage.

The proposed methods are graph-based and define spatial polarization as a function of the intersection between:

- an **attribute graph** encoding similarity in an economic variable (e.g., income classes), and  
- a **spatial graph** encoding geographic adjacency or neighborhood structure.

This framework supports **bipolar and multipolar polarization**, links **global, meso-, and local** scales of analysis, and accommodates **dynamic regional configurations** over time.

---

### Project Goals

The contributor will design and implement a well-documented, tested, and extensible implementation of spatial polarization indices consistent with PySAL design principles. Core goals include:

- Implementing **spatial bipolarization** using median-based attribute partitions.
- Extending the framework to **spatial multipolarization** (e.g., quartiles or user-defined classes).
- Supporting **multi-scale decomposition**, including:
  - global polarization indices,
  - meso-level component cohesion and fragmentation metrics, and
  - local indicators of spatial polarization.
- Implementing analytical and permutation based inference 
- Enabling **dynamic, endogenous regionalization** for longitudinal spatial data.
- Providing visualization utilities for intersection graphs and local polarization measures.

---

### Expected Deliverables

- A new module inside `PySAL/inequality`  implementing spatial polarization indices.
- APIs aligned with existing PySAL components (`libpysal`, `esda`, `inequality`).
- Unit tests and validation against published examples.
- Example notebooks demonstrating:
  - differences between inequality and spatial polarization,
  - bipolar versus multipolar spatial polarization,
  - dynamic polarization over time.
- Clear documentation suitable for both researchers and applied users.

---

### Skills Required

- Strong Python programming skills.
- Familiarity with graph concepts and network analysis.
- Experience with GeoPandas, NumPy, and PySAL.
- Background in spatial analysis, regional science, or quantitative geography is highly desirable.

---

### Difficulty

**Hard**

---

### Project Size

- **175 hours** (core implementation), or  
- **350 hours** (including dynamic analysis, visualization, and advanced diagnostics).

---

### Mentors

- [Serge Rey](http://github.com/sjsrey)

---

### Notes

Contributors are encouraged to engage early with the PySAL community, review related PySAL modules, and discuss design choices with potential mentors prior to submitting a formal proposal.


### Related Reading

  - Rey, S.J. (2025) "[Mind the gap and the map: Measuring distributional and spatial income polarization](https://github.com/user-attachments/files/24263388/sea.pdf)." *Spatial Economic Analysis*   10.1080/17421772.2025.2606783

---


## **Modernize and Unify PySAL Ecosystem Documentation**

### Short Description 
Improve the discoverability, consistency, and usability of the PySAL documentation across the entire ecosystem by designing and implementing a modern documentation framework, migrating existing content to that framework, and creating tutorials and interactive examples.

### Motivation
PySAL is a rich ecosystem of spatial analysis packages for Python with extensive functionality ranging from spatial regression to network-based analysis and visualization. While comprehensive documentation exists (see https://pysal.org/docs/), it is inconsistent in structure and style across subpackages and lacks a unified, scalable framework for authoring, navigation, and interactive examples. A modern documentation experience will significantly lower the barrier to entry for new users, support reproducible spatial workflows, and make it easier for maintainers to keep documentation up to date.

### Project Scope  
A contributor will design and implement a unified documentation template and overall structure that can be shared by PySAL packages. The project involves:

- Auditing the current documentation structure across PySAL subpackages, identifying gaps, inconsistencies, and missing content.
- Selecting and configuring documentation tooling (e.g., Sphinx with MyST Markdown support, Jupyter Book or a similar framework), with support for consistent theming, search, versioning, and cross-package linking.
- Migrating existing content from disparate sources into the unified structure for a subset of core PySAL subpackages (e.g., `libpysal`, `esda`, `segregation`, `inequality`).
- Creating interactive tutorials and notebooks that demonstrate common spatial analysis workflows and are executable via Binder or Colab.
- Establishing a CI/CD workflow to automate documentation builds, link checking, and deployments on release.
- Writing documentation contribution guidelines to help future contributors author and maintain high-quality documentation.

### Expected Deliverables
- A documented template and organizational structure for the PySAL documentation ecosystem.
- Migrated and restructured documentation for a set of core subpackages.
- A suite of interactive tutorial notebooks covering key spatial analysis tasks.
- A CI workflow that validates, builds, and deploys documentation automatically.
- A contribution guide describing best practices and workflows for future documentation contributions.

### Skills Required
- Proficiency in Python and familiarity with the scientific Python ecosystem.
- Experience with documentation tooling such as Sphinx, MyST, Jupyter Book, or similar.
- Familiarity with Markdown and reStructuredText, including generating API documentation from docstrings.
- Ability to create clear instructional content and example-driven tutorials.

### Project Size
- **175 hours (Medium):** Unified documentation template, audit, migration of selected subpackages, and several tutorial notebooks.
- **350 hours (Large):** Broader ecosystem migration, expanded tutorials, multi-version documentation deployment, and a comprehensive contribution guide.

### Mentors
- [Serge Rey](http://github.com/sjsrey)
- [Martin Fleischmann](http://github.com/martinfleis)

### Notes
This project can be adapted based on the contributor’s interests, for example emphasizing interactive notebooks and teaching materials or focusing more heavily on documentation tooling and automation. Early engagement with mentors and initial documentation contributions are strongly encouraged.

---

## Implementation of geographically weighted matrix decomposition algorithms



### Short Description 
Implement geographically weighted matrix decomposition algorithms like Geographically Weighted Principal Component Analysis (GWPCA) on top of `libpysal.graph.Graph` to be included in the `gwlearn` sub-package of the PySAL federation, with scikit-learn compatible API.

### Motivation
PySAL has a long tradition in geographically explicit modelling. Recently, a new subproject named `gwlearn`, made use of the reimplementation of spatial weights matrices and built a suite of geographically weighted extensions of scikit-learn estimators for regression and classification problems. We would like to offer more of the functionality following the same design principles, making it easier to do spatially explicit modelling in Python.

### Project Scope  
A contributor will design and implement geographically weighted matrix decomposition algorithms on top of scikit-learn and libpysal:

- Implementation of the framework for geographically weighted matrix decomposition
- Implementation of GWPCA on top of the framework, including testing and documentation.
- Exploration of implementation of other algorithms, as GW Factor Analysis

### Expected Deliverables
- Implementation of fully typed code
- Documentation, including user guide extension
- Test coverage

### Skills Required
- Proficiency in Python and familiarity with the scientific Python ecosystem.
- Familiarity with scikit-learn
- Background in spatial analysis or machine learning is expected.

### Project Size
- **175 hours (Medium):** Core implementation and GWPCA.
- **350 hours (Large):** Extension to other decomposition algorithms.

### Mentors
- [Martin Fleischmann](http://github.com/martinfleis)




[PySAL](https://github.com/pysal/pysal) is inviting students to join in PySAL's development by applying for
[Google Summer of Code 2026](https://summerofcode.withgoogle.com).
This is the ninth year PySAL will be seeking to participate.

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



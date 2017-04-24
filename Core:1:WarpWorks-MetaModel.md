At the heart of WarpWorks is the WarpWorks Meta-Model (W2MM). The W2MM is used to instantiate new models, which are the foundation for your application projects.

The W2MM is divided into two parts:
* Model: Contains elements to manage enties (more strictly speaking entity definitions), the properties of entities, as well as the relationships between entities
* View: Contains elements which are needed to defined views, including table views and pages views

The W2MM is implemented in the [Core Library](https://github.com/WarpWorks/core/tree/master/lib). It is also formally defined [here](https://github.com/WarpWorks/core/blob/master/mda/WarpWorks.smn) (using [SMN](https://github.com/WarpWorks/wiki/wiki/Core:2:Simple-Model-Notation)).

# Overview
The following diagram provides an overview of all of the elements of the W2MM, using UML.
![WarpWorks MetaModel](https://github.com/WarpWorks/wiki/blob/master/images/Core_MetaModel.png)
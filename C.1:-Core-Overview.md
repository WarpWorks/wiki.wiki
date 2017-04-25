Domain models are the core of each WarpWorks project. Business analysts and subject-matter experts collaborate with solution architects to define the data structures, using the WarpWorks studio. This section describes the structure of WarpWorks data models and views from a user perspective. For a more formal definition, click [here](https://github.com/WarpWorks/wiki/wiki/C.2:-WarpWorks-MetaModel).

# Data Models
Data models in WarpWorks are designed to leverage existing best-practices from Object Oriented Modeling and Design, combining them with the needs of modern architectures like REST and No-SQL/Document DBMS. As a result, WarpWorks data models are structured arround the following 3 key concepts:
* Graph-based: All data structures in WarpWorks form a basic graph structure, allowing linking of and navigation between linked data entities
* Aggregation-Hierarchy: In order to better manage complex data structures, each relationship in a WarpWorks data model is either an aggregation or an association. Associations allow for logical linking between entities (similiar to a hyper-link). Aggregations allow operations on clusters of entities, e.g. moving or deleting a sub-tree of the graph. Each entity type in a WarpWorks domain model must be part of an aggregation hierarchy, starting with a designated "root entity" at the top. This "root entity" usually also provides the entry point for WarpWorks-based applications. 
* Document-oriented: Management of complex data graphs in distributed systems usually requires efficient clustering of data for storage (e.g. in a No-SQL DBMS) and for transportation (e.g. in a REST request). Consequently, WarpWorks is supporting clustering within the aggregation hierarchies introduced before: An aggregation hierarchy forms a "large tree", which can be subdivided into "smaller trees" called "documents".

The following diagrams illustrates these three key concepts:

![Core Overview](https://github.com/WarpWorks/wiki/blob/master/images/Core_Overview.png)

Notice that we are using a simplified UML notation here. A solid like with a "diamond" shape indicates an aggregation relationship (i.e. the entity with the diamond-shape aggregates the other entity). Associations are shown using a dashed line. For example, A aggregates B, while B is referencing C via an association. A and C are documents, aggregating the other elements. If A is deleted, all "embedded" entities (i.e. all entities in the same document) are deleted, as well as all aggregated documents - in this case all documents of type C.

The analysis and design phase in a WarpWorks-based project usually looks like this:
* Analysts and subject-matter experts provide input focusing on identifying key entities and their relationships, not worrying about entity clustering initially.
* Solution architects can then add clustering information in a second design stage - this can be seen as a technical refinement of the original business design, which does not necessarily have to change the original design.
* The clustering of entities into documents is usually based on assumptions about the quantitative model, i.e. how many instances of which entity types will populate the solution.
* Again, the quantitative model is something provided by business analysts and subject-matter experts. It plays a key role in clustering the data model, as well as generating test data, etc.
* WarpWorks Studio provides tools that can help automate the model clustering process, using the "Quantity Model" feature in WarpWorks Studio.

# Views
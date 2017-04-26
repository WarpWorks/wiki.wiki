Domain models are the foundation of each WarpWorks project. They include data models and view definitions:
* **Data Models** are definig the entity types used in a project, e.g. `Customer`, `Account` or `Order`. Data models include properties, associations, aggregations, and inheritance.
* **View Definitions** are used to automatically create application components, which can be used to browse and edit instances of the data models. If using the WarpWorks code generation framework, views are generated and can be later modified. Views can als be accessed through the generic WarpWorks core API, in order to implement dynamic applications.

Business analysts and subject-matter experts collaborate with solution architects to create domain models, using the WarpWorks studio. This section describes the structure of WarpWorks domain models from a user perspective. For a more formal definition, click [here](https://github.com/WarpWorks/wiki/wiki/C.2:-WarpWorks-MetaModel).

# Data Models
Data models in WarpWorks are designed to leverage best-practices from Object Oriented Modeling and Design, combining them with the needs of modern architectures like REST and No-SQL/Document DBMS. As a result, WarpWorks data models are structured arround the following 3 key concepts:
* Graph-based: All data structures in WarpWorks form a basic graph structure, allowing linking of and navigation between linked data entities
* Aggregation-Hierarchy: Each relationship in a WarpWorks data model is either an aggregation or an association. Associations allow for logical linking between entities (similiar to a hyper-link). Aggregations allow operations on clusters of entities, e.g. moving or deleting a sub-tree of the graph. In order to better manage complex data structures, each entity type in a WarpWorks domain model must be part of an aggregation hierarchy, starting with a designated "root entity" at the top. This "root entity" usually also provides the entry point for WarpWorks-based applications. 
* Document-oriented: Management of complex data graphs in distributed systems usually requires efficient clustering of data for storage (e.g. in a No-SQL DBMS) and for transportation (e.g. in a REST request). Consequently, WarpWorks is supporting clustering within the aggregation hierarchies introduced before: An aggregation hierarchy forms a "large tree", which can be subdivided into hierarchies of "smaller trees" called "documents".

The following diagrams illustrates these three key concepts:

![Core Overview](https://github.com/WarpWorks/wiki/blob/master/images/Core_Overview.png)

We are using a simplified UML notation here. A solid line with a "diamond" shape indicates an aggregation relationship (i.e. the entity with the diamond-shape aggregates the other entity). Associations are shown using a dashed line. For example, A aggregates B, while B is referencing C via an association. A and C are documents, aggregating the other elements. If A is deleted, all "embedded" entities (i.e. all entities in the same document) are deleted, as well as all aggregated documents - in this case all documents of type C.

The analysis and design phase in a WarpWorks-based project usually looks like this:
* Analysts and subject-matter experts provide input to identify key entities and their relationships. During this initial design phase, they would not worry about clustering of entites.
* Solution architects will then add clustering information during a design refinement stage. It is important that the original business-oriented design remains intact: **this is not like the normalization process in relational database design**, which often results in very technical models which are not recoginzable to business analysts anymore!
* The clustering of entities into documents is usually based on assumptions about the quantitative model, i.e. how many instances of which particular entity types will populate the solution.
* The quantitative model is usually provided by business analysts and subject-matter experts - since they have the know-how to determine the expected averate volumes of specific data types, e.g. based on predicted business volumes.
* The quantitative models can then be used by the solution architects to identify scalable cluster structures. Also, the quantitative models are used for generating realistic test data, as we will see later.
* Finally, WarpWorks Studio provides tools that can help automate the model clustering process, using the "Quantity Model" feature in WarpWorks Studio.

## Example
Let`s assume we want to create a new Solution "MyShop", which manages customer data and orders.
For each customer, we want to manage a number of addresses, e.g. delivery address and invoice address. Each address can have multiple phone numbers. We also want to have a designated "default" number which should be called first, if needed. 
Customer can create orders, each order can have multiple order items. An order item has a quantity and a reference to a product. Products can come from different suppliers.

With this information at hand, it is relatively straight forward to create an initial data model. 

We are making the following assumptions about the quantitative model: 
* A customer usually has 1-3 (average=2) active addresses (home, office, etc), and maybe 2-4 (average=4) new addresses over his lifetime.
* An address usually has 1-3 (average=3) phone numbers (land line, fax, etc.)

So the average total number of addresses is likely to be something like 2 active addresses * 3 addresses over time = 6 address entities / customer. Adding 3 phone numbers per address (6 * 3 = 18), this would result in 24 (6+18) entities in average for the address data for one customer over his lifetime.

What we actually just did was to create a quantitative model for our 


This kind of "average" distribute
Actually, "average" is a key information that we are looking for in WarpWorks data models, since 

# Views
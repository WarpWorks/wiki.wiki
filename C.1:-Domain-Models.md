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

With this information at hand, it is relatively straight forward to create an initial data model. Focusing on the customer entity initially, this might look like the following:

![MyShop](https://github.com/WarpWorks/wiki/blob/master/images/Core_MyShopSimple.png)

This initial model defines an aggregation hierarchy with `Customer` at the top, aggregating entities like `Order` and `Address`. Orders have `OrderItem`s, Addresses have `PhoneNumber`s. So far, so good.

### Quantitative Model

In the next step, we now want to refine this model to also define a clustering structure - effectively clustering entities into documents for storage in a DB or transfer via REST. For this, we first of all have to understand the quantitative model of our solution. 

For our example, let`s make the following assumptions about the quantitative model: 
* A customer usually has 1-3 (average=2) active addresses (home, office, etc), and maybe 2-4 (average=3) new addresses over his lifetime (let`s assume we want to keep old addresses and only mark them as "removed").
* An address usually has 1-3 (average=2) phone numbers (land line, fax, etc.)

So the average total number of addresses is likely to be something like 2 active addresses * 3 addresses over time = 6 address entities / customer. Adding 2 phone numbers per address (6 * 2 = 12), this would result in 18 (6+12) entities in average for the address data for one customer over his lifetime.

For orders, the quantitative model looks something like the following:
* A customer makes 10 orders / year. Over an estimated customer lifetime of 10 years, this makes 100 orders / customer
* Each order has between 1-10 items, let`s assume 5 in average

This means there will be 100 + 100 * 5 = 600 order-related entities per customer.
![Quantitative Model](https://github.com/WarpWorks/wiki/blob/master/images/Core_MyShopQM.png)
### Clustering / Document Structure
Our simple quantitative model is a good starting point for our clustering exercise: 18 address entities seem like few, while 600 order related entities seem like many. In fact, WarpWorks defines a global constant called `Many` per domain, which helps the system making suggestions for tasks like clustering. Let´s assume that in our case, `Many=100` (which is the default). 
So in this example:
* Order Data: 600>100 => Many
* Address Data: 18<100 => Few
Consequently, address data seems like a good candidate to be part of the document cluster `Customer`, while order data seems like an entity that should be treated as a first class document on its own. The figure below shows the result.

![Model with Clustering](https://github.com/WarpWorks/wiki/blob/master/images/Core_MyShopWithDocStructure.png)

WarpWorks Studio will use the definition of `Many`, as well as the `Average` information attached to the model elements, and automatically make suggestions for a suitable clustering structure in data models. However, notice that this is not an exact science:
* Different entity types are likely to include different amounts of data - from a single boolean to properties with long texts or even BLOBs (binary large object).
* Different implementations might add different amounts of meta-data to each entity (e.g. type information, etc).
* The data storage mechanism used might have different requirements on clustering than, for example, the APIs used to access and manage the data remotely (e.g. REST)

Nevertheless, we found that working along the lines discussed here is usually a very good starting point for optimizing your data models. Having direct tool support like in WarpWorks Studio for these kinds of heuristics is also often very valuable. And finally, being able to use these heuristics to automatically generate realistic test data will help you finding our where the heuristics are working in the real work, and where they are breaking. Identifying bottlenecks early in the design phase help optimizing your data schema early, which in turn helps minimizing costs for changes further down the line.

### Inheritance

Inheritance is one of the most powerful features of modern, object-oriented systems. WarpWorks supports single inheritance. This means each entity type can be a specialization of exactly one other entity type. In effect, a derived entity type inherits all properties, associations and aggregations of the base type.

Inheritance is a powerful feature, but it also makes working with heuristics and quantitative models more difficult. WarpWorks Studio will fully support the management of quantitative models in combination with inheritance.

### Complete Data Model
A more complete data model for our simple MyStore application could look like in the diagram below. 

![Final Model](https://github.com/WarpWorks/wiki/blob/master/images/Core_MyShopDetailed.png)

A couple of things can be noticed here:
* The model also contains the mandatory root entity, in this case `#MyShop`
* `Address`es can either be part of `Customer`s or of `Supplier`s
* Associations can cross document boundaries (e.g. `invoiceAddress` refers from a document of type `Order` to an `Address`, which is part of `Customer`)

### Cross-Document References

As we could see from the MyShop example above, understanding exactly how document-level entities and embedded entities can be linked accross document boundaries is important. The following table shows which combinations are supported in WarpWorks:

![Compatibility Table](https://github.com/WarpWorks/wiki/blob/master/images/Core_Table.png)

### Implementation of Document Clustering in WarpWorks

In a WarpWorks data model, each entity type can be declared either as a `Document` or as an `Embedded Entity`.
In many respects, both types are treated as equal: both can have properties, associations and aggregations. Also, both can be referred to by view definitions. There are only some limitations with respect to cross-document references, as discussed in the previous section.

The qualification of an entity type as either `Document` or `Embedded Entity` is a powerful mechanism for implementations based on WarpWorks domain models. For example, an implementation will most likely use this information to determine how best to store data, and how to expose data via APIs most efficiently.

Instead of making the differentiation between document and embedded on the entity type level, this differentiation could also have been made as part of the definition of aggregation relationships. This way, for example, an `Address` could be embedded into a `Customer`, but could also be a self-contained document in an address database. However, we found that the additional flexibility won by this approach would be bought at the cost of significantly increased complexity when dealing with domain models. Hence, the decision was made to make this differentiation on the entity level.

## Example DB Mapping
The following shows a mapping of a domain model - including document and embedded entity - to MongoDB (from the WarpJS implementation)
![Mongo Example](https://github.com/WarpWorks/wiki/blob/master/images/Core_MongoSchema.png)


# Views
TBD
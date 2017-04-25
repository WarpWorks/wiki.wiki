The Simple Model Notation (SMN) has been created to allow very rapid creation of WarpWorks domain models.
SMN represents a text-based alternative to visual modeling environments, ideally suited for code-centric development.
SMN files are usually translated into full WarpWorks models, e.g. using the WarpWorks Suite (via the Model Wizard).

Please notice that SMN only represents a **sub-set** of WarpWorks Domain Models. For example, SMN makes no assumptions about cardinality, averages, views, and other peoperties of full WarpWorks Domain Models. Hence, **SMN is usually used to bootstrap projects**, but not as the central model representation.

A new domain can be declared as follows:

    // Domain:
    #MyShop: {Customer*, Product*}

This defines a new domain `MyShop`, with two root entities `Customer` and `Product`. The prefix `#` is used to identify the domain.

New entities and their properties can be declared as follows:

    // Basic Entity Definitions:
    Customer: DoB:date, FirstName, LastName
    Product: productID:string, stock:number, isOnSale:boolean
    Order: quantity:number, payment:[PayPal|CreditCard]

Notice that `string` is the default attribute type. Enums are defined using `[...|...]`.

Aggregations can be added using the `{}`-notation:

    // Aggregation Hierarchy:
    Customer: {myOrders:Order*}

Notice that `myOrders` will be the new name of this association. If the name is omitted, by default WarpWorks will use the name of the target class, plus `s`. This works in many cases, but not in all.

Associations are declared as follows:

    // Associations:
    Order: products=>Product

Inheritance can be declared by referencing the parent class in `()`-brackets

    Enterprise(Customer): VATID

In this example, a new class Enterprise is defined, which inherits all characteristics of Customer, plus the VATID.

Using the prefix `%`, an entity can be declared as abstract (i.e. it can not be instantiated):

    %AbstractEntity

Notice that the definition of an entity can span multiple lines, each line starting with the entity name. 
Alternatively, the declarations of properties, aggregations and associations can be mixed in the same line.
Finally, if `-` is the first character in a line, this line will be treated as a continuation of the previous line.
This allows for more compact entity definitions, like this:
 
    Order: 
    - quantity:number, payment:[PayPal|CreditCard]
    - products=>Product

The WarpJSClient is a dynamic client that is using WarpWorks models and views to render and edit content, using the CRUD interfaces from the WarpJS Server. The WarpJSClient is based on the following object model:

![WarpJSClient Model.](https://github.com/WarpWorks/wiki/blob/master/images/WarpJSClient_Model.png)

Key classes from this model include:

Widget: 
* The base-class for all widgets (Client, Breadcrumb, PageView, Panel and all PanelItems)
* Defines a set of interfaces for creating views from model data, and vice versa

Client:
* The toplevel widget of each page
* Used to build and manage the widget tree
* Provides a set of shared APIs, e.g. for CRUD operations

PageView:
* A view used to render a complete entity - including properties and relationships - on a number of specialized child-widgets
* A page view is assigned an EntityProxy, which it uses to get all relevant data (via `UseEntityProxy(callback)`)

EntityProxy
* Encapsulates documents form the database
* Provides a `useData(callback)` API, which can be used to access the encapsulated data in a safe way

RelationshipProxy
* Encapsulates a relationship between entities
* Supports filtering and paging
* Used by the special widget `RelationshipPanelItem` to render the content of the given relationship

## Example

An example for an instance in the WarpJSClient is shown in the diagram below. In this example, a `Customer` (document) has a relationship `addresses` to an embedded entity `Address`. `Address` in turn is embedding phone numbers (not shown in detail here).

![WarpJS ClientModelExample](https://github.com/WarpWorks/wiki/blob/master/images/WarpJS_ClientModelExample.png)

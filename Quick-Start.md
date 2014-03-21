
## Graph

The library supports the most common graph paradigm and include the following features:
* Directed: Edges can have a direction. Graphs can be directed, undirected or mixed.
* Weighted: Edges can have a weight.
* Self-loops: Nodes can have self-loops.
* Labelled edges: Edges can have a label.
* Properties: Each element in the graph can have properties associated to it. 

This representation is compatible with the [Property Graph Model](https://github.com/tinkerpop/blueprints/wiki/Property-Graph-Model) introduced by the Blueprints API.

## Fundamentals

This section explains the fundamental concepts to get started using the library.

### Graph

The graph is the representation of the graph structure and is essentially a list of nodes and a list of edges. 

### Element

An element is either a node or an edge and is part of the graph. Elements can have attributes associated to them such as 'age' or 'gender'. In the library, the element concept is useful to provide a common set of features for both nodes and edges.

### Attribute

An attribute is a specific piece of information associated to an element. It has a type and is identified by a key. 

### Column

A column defines an attribute key and type. This concept is similar to what a column is in a spreadsheet. In addition of the type and the name, a column can also have a title or a default value.

### Table

A table is the container for columns. Each graph has two tables: a node table and an edge table.

### Index

An index is a structure that holds the list of element that have a specific attribute value. For instance, if nodes have a 'gender' column the index can be queried to retrieve the list of 'male' nodes.

### Edge Label

An edge label characterize the type of relationship between the two nodes.

### View

A view is a mask on the graph structure and represents a subgraph. The user controls the set of nodes and edges in the view.

### Timestamp

The timestamp is an instant in time and can be associated with elements and attributes to represents graphs over time.
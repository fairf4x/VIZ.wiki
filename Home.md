# VIZ documentation

The main class is called `VIZ_mainWindow`. In the picture below you can see names of its components. Class of each component is indicated in the legend on the right side. Only class not covered here is `QDomDocument` since it is part of `Qt` library (version 4.4.3).

![Main class schema](https://github.com/fairf4x/VIZ/blob/master/doc/images/technical/VIZ_mainWindow_schema.png)

## Convertor class

This class handles all the input/output from/to files. Only output is supported for the PDDL format through methods:
``
writeDomainToPDDL
writeProblemsToPDDL
``
In the case of XML both input and output is supported using methods:
``
readFromXML
writeToXML
``
The XML format is described (as BNF) in appendix A of the [original thesis](https://github.com/fairf4x/VIZ/blob/master/doc/original_czech_thesis.pdf).
The program does not check XML document semantics.

## Edit Widget classes
The `EditWidget` class is inherited from the `QGraphicsView` class. Three specialized versions are inherited as indicated in the picture.
 ![Edit Widget inheritance](https://github.com/fairf4x/VIZ/blob/master/doc/images/technical/EditWidget_Inheritance.png)
* `DefinitionEdit` - is specialized to allow design of _domain classes_ and _predicate symbols_ (`definitionEdit` component is instance of this class)
* `ActionEdit` - enables design of _planning operators_ (instantiated as `actionEdit` component)
* `TaskEdit` - enables design of _planning tasks_ (instantiated as `taskEdit` component)

The three classes `EditWidget`, `DataWidget` and `DiagramWidget` are providing core functionality. They are designed to follow [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) pattern.

![MVC](https://github.com/fairf4x/VIZ/blob/master/doc/images/technical/MVC_schema.png)
Interfaces are denoted arrows in the picture. Numbers are used in the following text for reference.

### Interface 1: EditWidget -> DiagramWidget
This interface is realized through Qt based _event mechanism_. An event class `DiagramEvent` is declared in `CustomEvents.h`. It is based on `QEvent` class and allows to carry an aditional pieces of information. In particular the `DiagramEvent` object can provide:

* **object ID** (graph/edge identification number) through the method `int DiagramEvent::itemID()`
* **event specific data** accessible through the method `QVariant DiagramEvent::data()`

The brief description of the events is in the folloving table:

| event name        | description                            | event specific data                                      |
|-------------------|----------------------------------------|----------------------------------------------------------|
| NodeDrag          | node is being moved                    | movement vector                                          |
| NodeMoved         | node move finished                     | movement vector                                          |
| EdgeMoved         | edge end move finished                 | end spec, movement vector                                |
| EdgeDefined       | new edge defined                       | start node ID, end node ID, start position, end position |
| NodeReshaped      | node shape changed (e.g. when renamed) | -                                                        |
| NodeLeftClick     | node deleted                           | -                                                        |
| NodeRightClick    | node info request                      | -                                                        |
| EdgeLeftClick     | edge deleted                           | -                                                        |
| EdgeRightClick    | not used                               | -                                                        |
| DiagramLeftClick  | node defined                           | position                                                 |
| DiagramRightClick | not used                               | -                                                        |

## Data Widget class

This class manages data manipulation and serves as _Model_. It manipulates content of associated `QDomDocument` instance. That is `definitionDocument`, `actionDocument` or `taskDocument` - depending on the context.

### Interface 2: EditWidget -> DataWidget

Methods of `DataWidget` called from `EditWidget` are listed in the following table:

| method name            | description                                                      |
|------------------------|------------------------------------------------------------------|
| addDataNode            | create new node                                                  |
| addDataEdge            | create new edge                                                  |
| delDataNode            | delete existing node                                             |
| delDataEdge            | delete existing edge                                             |
| changeNodePos          | change node position coordinates                                 |
| changeEdgePos          | change edge position coordinates                                 |
| changeEdgeAssociation  | change ID of node associated with given edge                     |
| connectEdgeToNode      | add edge ID in the list of edges associated with given node      |
| disconnectEdgeFromNode | remove edge ID from the list of edges associated with given node |

All the changes should be propagated in the associated _View_ instance which is accessible through private pointer `DataWidget::diagramScene`.

## Diagram Widget class

This class inherits from `QGraphicsScene` and it is an implementation of the _View_. It draws diagrams and allows to export them as `.png` images.
The diagrams are composed from objects which are instances of classes `Node` (declared in `Node.h`) or `Edge` (declared in `Edge.h`).

Each displayed object has its _unique identifier_ (unique in scope of the diagram) that serves as key in `QHash` containers that store all the nodes and edges in the diagram:

* `QHash<int,Node*> DiagramWidget::dgwNodes`
* `QHash<int,Edge*> DiagramWidget::dgwEdges`

### Interface 3: DiagramWidget <- EditWidget
Methods are summarized in the table:

| method name     | description                                                                                                                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| setDiagramMode  | set mode (InsertLine/DetectClick/MoveItems) * InsertLine - process mouse events to add an edge * DetectClick - process just mouse clicks * MoveItems - process mouse events to move nodes/edges |
| setNodeVisible  | show/hide node with given ID                                                                                                                                                                    |
| setEdgeVisible  | show/hide edge with given ID                                                                                                                                                                    |
| translateEdge   | move start/end of the edge by given vector                                                                                                                                                      |
| stickEdgeToNode | move start/end of an edge towards given node                                                                                                                                                    |
| collidingNodeID | returns ID of node that is colliding with given edge start/end                                                                                                                                  |

### Interface 4: DiagramWidget <- DataWidget


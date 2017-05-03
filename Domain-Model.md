# Conceptual Class Diagrams

Due to the large number of Java packages and classes, we decided to split the conceptual class diagram into smaller conceptual class diagrams to reduce its size and to make it more readable.

- [Conceptual Class Diagram: Views](#conceptual-class-diagram-views)
- [Conceptual Class Diagram: Domains](#conceptual-class-diagram-domains)
- [Conceptual Class Diagram: Controllers](#conceptual-class-diagram-controllers)
- [Conceptual Class Diagram: Logic](#conceptual-class-diagram-logic)
- [Conceptual Class Diagram: Persistence](#conceptual-class-diagram-persistence)
- [Conceptual Class Diagram: Utilities](#conceptual-class-diagram-utilities)

## Conceptual Class Diagram: Views

![Conceptual Class Diagram Views](https://github.com/team-bayou/UNO-Shareboard/blob/dev/src/main/resources/uml/domain-models/views.png)

## Conceptual Class Diagram: Controllers

![Conceptual Class Diagram Controllers](https://github.com/team-bayou/UNO-Shareboard/blob/dev/src/main/resources/uml/domain-models/controllers.png)

## Conceptual Class Diagram: Domains

![Conceptual Class Diagram Domains](https://github.com/team-bayou/UNO-Shareboard/blob/dev/src/main/resources/uml/domain-models/domains.png)

## Conceptual Class Diagram: Logic

This class diagram consists of several types of classes such as *Manager*, *Engine* and *Converter* which represent the logic of the application.

![Conceptual Class Diagram Logic](https://github.com/team-bayou/UNO-Shareboard/blob/dev/src/main/resources/uml/domain-models/logic.png)

## Conceptual Class Diagram: Persistence

This class diagram consists of the two types of classes *ResourceAccessor* and *Repository* which are responsible for exchanging data between the database and the logic.

![Conceptual Class Diagram Persistence](https://github.com/team-bayou/UNO-Shareboard/blob/dev/src/main/resources/uml/domain-models/persistence.png)

## Conceptual Class Diagram: Utilities

This class diagram consists of one configuration class *Security*, further helper and utility classes such as *Validator*, *Exception* and user-defined *Enum* classes.

![Conceptual Class Diagram Utils](https://github.com/team-bayou/UNO-Shareboard/blob/dev/src/main/resources/uml/domain-models/utils.png)

# Interaction Diagrams

The following System Sequence Diagram (SSD) shows the workflow and dataflow of the use case "View Listings".

![SSD getAdList](https://github.com/team-bayou/UNO-Shareboard/blob/dev/doc/ssd_getAdList.png)

The following (SSD) shows the workflow and dataflow of the use case "Give Review".

![SSD giveReview](https://github.com/team-bayou/UNO-Shareboard/blob/dev/doc/ssd_giveReview.png)

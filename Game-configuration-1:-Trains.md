## 1. Configuration of Trains

### 1.1. Introduction

The trains of an 18xx game are configured in file `Game.xml` within the tag `<Component name="TrainManager">`.

The details have considerably been changed in June 2020 with the introduction of "dual trains", i.e. train cards with a different train type on each side. However, the original way of describing one-sided train cards only, still works.

_Note (to be moved to the main page): I'm using_ `monospace` _font for XML code snippets, and_ **bold** _font for relevant entity names, which usually are also Java class names._

### 1.2. Train types

The new style train definition distinguishes between **TrainCardType** and **TrainType**. 

**TrainCardType** refers to the train card as it is usually described in the rules by names such as `5` (1830) or `6H` (1826) for single-sided train cards, and `4/3+3` (18Scan) or `3/2G` (18VA) for double-sided train cards. These names are defined in `<TrainType>` XML tags, in which the attributes `name` and also `quantity`, specifying the number of cards of that type, must always be present. For instance (18Scan): 

    <TrainType name="2/1+1" quantity="6">

**TrainType** refers to the single train type as it is used during play. When buying a two-sided train card, the buyer usually must decide which side to use as an actual train. To specify the properties of each such train type, the inner tag `<Train>` must be used. This tag should then specify the properties of that train type, such as cost, and number and type of its allowed stops. For instance (18Scan):

    <Train name="2" majorStops="2" cost="100"/>

A complete description of a dual train card may therefore look like (18Scan):

    <TrainType name="2/1+1" quantity="6">
        <Train name="2" majorStops="2" cost="100"/>
        <Train name="1+1" majorStops="1" minorStops="1" cost="80"/>
    </TrainType>

A single-sided train card can also be described that way, but for simplicity (and backwards compatibility) the per-train properties can equally well be described in the `<TrainType>` tag, for example (1830):

    <TrainType name="2" majorStops="2" cost="80" quantity="6"/>

### 1.3. The gory details

_To describe all required and optional attributes of the_ `<TrainType>` _and_ `<Train>` _tags_.

### 1.4. Background

To achieve the dual train card functionality, the implicit data model (or class diagram) needed an update. 

The current implementation is based upon the following model:

![Trains data model](https://user-images.githubusercontent.com/13908049/83131087-99667000-a0df-11ea-8f45-69cae44a460f.jpg)

The two boxes at the left-hand side refer to the **TrainCardType** and **TrainType** described before. 
These classes are defined by the `<TrainType>` and `<Train>` XML tags. These tag names should perhaps have been made equal to the class names, but for now I have left `<TrainType>` as is, and consequently needed `<Train>`. 

The **TrainCard** and **Train** boxes at the right-hand side refer to the individual cards and trains, as these are bought and used. Their number is here denoted by `(q)` and equal to the value of the `quantity` attribute.

Each **TrainCardType** may be related to 1 or 2 **TrainType** instances, and similarly **TrainCard** and **Train**, but **TrainCard** also knows which **Train** has actually been chosen once the card has been bought.

The **TrainManager** knows all these instances, and each company **Portfolio** knows which train cards it owns, and, as said, each card knows the actual train once it is chosen.




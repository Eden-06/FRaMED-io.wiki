In the package `io.framed.exporter` you'll find a CromExporter that exports a FRaMED.io project to [CROM](https://github.com/Eden-06/CROM).
Here, [crossecore](https://github.com/crossecore/ecore-typescript) is used as the Ecore TypeScript/JavaScript library. Also, CROM code has been generated with the [crossecore-generator](https://github.com/crossecore/crossecore-generator) and has been transpiled to JavaScript, bundled and released [here](https://github.com/redalertexpert/CROM.js).

## Functionality

The CromExporter works in a way, that the FRaMED.io project tree is traversed, while equivalent CROM ModelElements are created. 

Some ModelElements either have a Type or use ModelElements that have Types, so those Types have to be initialized beforehand. The CromExporter ensures exactly that by splitting traversal in three phases. Below, there is a table that shows the mapping of the ModelElements to the traversal phases.

| Phase            | Traversed Elements       |
|------------------|--------------------------|
| 1: Types         | - Compartment <br>- Class <br>- Connections<br>- Event<br>- Package<br>- ReturnEvent<br>- RoleType<br>- Scene |
| 2: TypedElements | - Attribute<br>- Method<br>- Parameter<br>|
| 3: Connections | - Aggregation<br>- Composition<br>- CreateRelationship<br>- DestroyRelationship<br>- Fulfillment<br>- Inheritance<br>- Relationship|

Therefore, the three of the ModelElements will be traversed two times and afterwards all Relations are traversed.

## Model Transformation

Each FRaMED.io ModelElement is transformed into a CROM ModelElement. However, the model of FRaMED.io and plain CROM are different. The following table compares both models and show the differences.

| FRaMED.io    | CROM            | Comment                                                                                                                           |
|--------------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Compartment  | CompartmentType |                                                                                                                                   |
| Scene        | CompartmentType |                                                                                                                                   |
| Attribute    | Attribute       |                                                                                                                                   |
| Method       | Operation       |                                                                                                                                   |
| Parameter    | Parameter       |                                                                                                                                   |
| Class        | NaturalType     |                                                                                                                                   |
| RoleType     | RoleType        |                                                                                                                                   |
| Event        | -               |                                                                                                                                   |
| ReturnEvent  | -               |                                                                                                                                   |
| Package      | Group           |                                                                                                                                   |
| Inheritance  | Inheritance     | In CROM, there are several types of Inheritance: DataInheritance, NaturalInheritance, RoleInheritance and CompartmentInheritance  |
| Relationship | Relationship    | In CROM, only within CompartmentTypes allowed. In FRaMED.io, this is not enforced, so incompatibilities may occur.                                                                                                                                  |
| Aggregation  | Relationship    | In Addition, a ParthoodConstraint is added to the Relationship with kind = Parthood.SharablePart. In CROM, only within CompartmentTypes allowed. In FRaMED.io, this is not enforced, so incompatibilities may occur.                                  |
| Composition  | Relationship    | In Addition, a ParthoodConstraint is added to the Relationship with kind = Parthood.ExclusivePart. In CROM, only within CompartmentTypes allowed. In FRaMED.io, this is not enforced, so incompatibilities may occur.                                 |
| CreateRelationship  | -           |                                                                                                                                                                 |
| DestroyRelationship | -           |                                                                                                                                                                 |
| Fulfillment         | Fulfillment | In CROM: only between RoleTypes and RigidTypes (DataType, CompartmentType, NaturalType). In FRaMED.io, this is not enforced, so incompatibilities may occur. |
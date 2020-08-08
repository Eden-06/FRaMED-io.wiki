In the package `io.framed.exporter` you'll find a CromExporter that exports a FRaMED.io project to [CROM](https://github.com/Eden-06/CROM).
Here, [crossecore](https://github.com/crossecore/ecore-typescript) is used as the Ecore TypeScript/JavaScript library. Also, CROM code has been generated with the [crossecore-generator](https://github.com/crossecore/crossecore-generator) and has been transpiled to JavaScript, bundled and released [here](https://github.com/redalertexpert/CROM.js).

## Functionality

The CromExporter works in a way, that the FRaMED.io project tree is traversed, while equivalent CROM ModelElements are created. 

Some ModelElements either have a Type or go between ModelElements which are Types, so those Types have to be initialized beforehand. The CromExporter ensures exactly that by splitting traversal in two phases. Below, there is a table that shows the mapping of the ModelElements to the traversal phases.

| Phase            | Traversed Elements       |
|------------------|--------------------------|
| 1: Types         | - Compartment <br>- Class <br>- Connections<br>- Event<br>- Package<br>- ReturnEvent<br>- RoleType<br>- Scene |
| 2: TypedElements and Relations | - Aggregation<br>- Attribute<br>- Composition<br>- CreateRelationship<br>- DestroyRelationship<br>- Fulfillment<br>- Inheritance<br>- Method<br>- Parameter<br>- Relationship|
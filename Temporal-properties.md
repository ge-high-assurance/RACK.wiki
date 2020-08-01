# Temporal properties

The ontology has been expanded with temporal properties on *entities* and *activities*. These properties are optional. Entities now support a `generatedAtTime` and `invalidatedAtTime`. Activities now support `startedAtTime` and `endedAtTime`.

It is important to note that these temporal properties are not metadata. They record information about the world being modeled. These properties do not tell us when data was added or removed from the database itself.

It will depend on the particular data to understand what these properties mean and which of them will be used. If an object file is created by a compile activity it might be the case that only the object file has a `generatedAtTime` while the compile activity might have no temporal properties recorded.

## Examples

1. A file might have a `generatedAtTime` to track its creation.
2. A requirement might have an `invalidatedAtTime` when a project's requirements were revised.
3. A requirement development activity might have a `startedAtTime` and `endedAtTime` spanning its lifetime.

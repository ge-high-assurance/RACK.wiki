<!-- markdownlint-disable line-length -->

# Populating `dataInsertedby`

`dataInsertedBy` is a property that is on all `ENTITY`s, `ACTIVITY`s, and `AGENT`s (`THING`s within the ontology).  It is intended for the capturing of how the item was collected for insertion into RACK.  This differs from the the more standard relationship to `ACTIVITY`s as it not related to the create of the data, rather to the collecting of the data.

As an example the extraction of `ENTITY`s from a pdf, the extraction processes should be captured by the `dataInsertedBy` activity, while the creation of the originating `ENTITY`s would be captured by `wasGeneratedBy` or some sub-property of `wasGeneratedBy`.

The best practice for RACK is that all items should have a `dataInsertedBy` relationship to an `ACTIVITY`. This `ACTIVTIY` should have at a minimum:

1. `identifier`
1. `endedAtTime`
1. `wasAssociatedWith`
1. `description`

the `AGENT` that is the target of  `wasAssoicatedWith` should have at a minimum:

1. `identifier`
1. `description`

A single `THING` may have multiple `dataInsertedBy` relationships, if the item was identified in multiple sources. For example a `REQUIREMENT` may be identified as part of a extracting from a Requirements Specification, as well as it my be found as trace data in the extraction of `TEST`s from a test procedure. In This case both the requirement should have a `dataInsertedBy` relationship to both `ACTIVITY`s (extraction from Requirements Specification and extraction from the Test Procedure).

# Searching for `dataInsertedBy` information

Given the usefulness of this `dataInsertedby` information there is a predefined nodegroup, **query Get DataInsertedBy From Guid**, is preloaded into RACK that allows one to find this information for a given guid. To run the query in SemTK simply load the nodegroup and select run, a dialog will be presented that will allow you to select the guid for which you wish to get the 'dataInsertedBy'. This nodegroup can also be run programmatically just as any other runtime constrained nodegroup can be.

An important thing to note, especially while running this query programmatically, is that as described above a single `THING` can and often will have multiple `dataInsertedBy` `ACTIVITY`s that will be returned, so any handling of the resultant data should account for the multiple rows of data.

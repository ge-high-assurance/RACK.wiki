<!-- markdownlint-disable line-length -->

# Problem

When ingesting data into RACK we want to be able to process data in an order that is independent of the dependencies of that data. This allows us to process incomplete data and to process data in the order most relevant to us without first resolving dependency order. This independence will also be useful for data with circular references.

# Approach

In order to capture relationships to data that has yet to be ingested, we create placeholder objects in the data. By consistently selecting identifiers we can ensure the placeholder objects will coincide with actual ingestion of that data.

The RACK ontology is quite flexible and many relationships use a very generic range type. The SemTK system expects to know the *type* of instance data when it is created. This means when we create the placeholders we might create them at the correct type.

# Encoding type information in CSV files

In order to capture the type information of relationships in CSV files we create type-specific columns for each variant of a relationship used.

Consider the example of a `HAZARD` which can have `source` relationships with both `HAZARD` and `SYSTEM`.

## SADL representation

```text
somesystem is a SYSTEM.
hazard1 is a HAZARD.
hazard2 is a HAZARD
 has source hazard1
 has source somesystem.
```

## CSV representation

This table in CSV format could represent the `HAZARD` portion of the example

| identifier | hazardSourceId | systemSourceId |
| ---------- | -------------- | -------------- |
| `hazard1`  | _null_         | _null_         |
| `hazard2`  | `hazard1`      | _null_         |
| `hazard2`  | _null_         | `somesystem`   |

Note that we can provide information about `hazard2` across multiple CSV rows. All of the rows will be _combined_ in the final dataset.

# Creating ingestion nodegroups

When we create nodegroups for ingesting this CSV data, we use one copy of each relationship for each domain type. We mark all of these nodegroup edges as _optional_ in order to support _null_ values in that column.

# Current ingestion node groups

The current ingestion nodegroups have type-specific columns for all of the varieties of data exercised in the Turnstile example. This allows the Turnstile data to be ingested in an arbitrary order. There are columns in the ingestion queries that are not type specific, and there are domain types that are not yet represented. As the needs of the ingestion queries grow we will grow the nodegroups and CSV format.

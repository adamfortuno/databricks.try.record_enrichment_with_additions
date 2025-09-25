# Denormalizing and Enriching a Subset of Records in a Table

A job appends records to a table each day. The job needs to perform several transformations.

1. For a subset of new records, denormalize data in a single field, which will create several records from a single source record.
2. Update several fields in all records.
3. Insert the new data set into the source table.

This repository explores different solutions to this problem.
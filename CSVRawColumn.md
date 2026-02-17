`CSVRawColumn` is a class totally similar to [CSVColumn](https://github.com/do-/node-csv-events/wiki/CSVColumn) with one exception: its `value` property represents the original, unprocessed content of the current cell, so:
* it may appear to be quoted;
* zero length strings are not replaced by the `empty` option value.

The reason behind this is to minimize the overhead when transforming CSV to CSV, say:
* filtering incoming lines based on some criteria;
* pumping selected columns from a huge file into a relational table;

and so on.
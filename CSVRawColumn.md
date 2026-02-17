`CSVRawColumn` is a class totally similar to [CSVColumn](https://github.com/do-/node-csv-events/wiki/CSVColumn) with one exception: its `value` property represents the original, unprocessed content of the current cell, so:
* it may appear to be quoted;
* zero length strings are not replaced with the `empty` option value.

The reason behind this is to minimize the overhead when transforming CSV to CSV, say:
* filling up a relational table with a few selected columns from a huge source file;
* filtering incoming lines based on some simple criteria;

and so on.

In such cases, only line breaks and commas are subject to parsing, but cells' inner texts can be recycled as is, quotes included.
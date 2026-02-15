`CSVColumn` is a class representing a table column. It is used internally by [CSVReader](https://github.com/do-/node-csv-events/wiki/CSVReader) and can be superclassed with overloaded `value` getters to implement specific data conversions: parsing etc., e. g. based on the 2nd and further options.

# Constructor Options
|Name|Type|Description|
|-|-|-|
|`reader`|[`CSVReader`](https://github.com/do-/node-csv-events/wiki/CSVReader)| The parent instance |
|`options`|`Array`| `[name, ...]` |

# Properties
|Name|Value|Note|
|-|-|-|
|`name`|Copy of the 1st option|The key to use when writing the value into a record (redundant for Array records)
|`value`|`reader.csv.value`| The value read from CSV ready to be written into a record

# Methods
## `copyValue ()`
This method (normally, not to be overloaded) writes `this.value` into `this.reader.record`:
* for an `Array` record, it `push()`es the `value`;
* otherwise, it sets it as a property with `[this.name]`.
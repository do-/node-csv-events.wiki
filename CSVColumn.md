`CSVColumn` is a class representing a table column. It is used internally by [CSVReader](https://github.com/do-/node-csv-events/wiki/CSVReader) and can be superclassed to implement specific value conversions: parsing etc.

# Constructor Options
|Name|Type|Description|
|-|-|-|
|`reader`|[`CSVReader`](https://github.com/do-/node-csv-events/wiki/CSVReader)| The parent instance |
|`options`|`Array`| `[name, ...]` |

# Properties
|Name|Type|Description|
|-|-|-|
|`name`|Copy of the 1st option
|`value`|`reader.csv.value`

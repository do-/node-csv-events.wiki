`CSVReader` is an asynchronous [CSV](https://datatracker.ietf.org/doc/html/rfc4180) parser implemented as an object mode [stream.Transform](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform).

```js
const {CSVReader, CSVColumn} = require ('csv-events')

const csv = CSVReader ({
//  delimiter: ',',
//  skip: 0,             // header lines
//  rowNumField: '#',    // how to name the line # property
//  rowNumBase: 1,       // what # has the 1st not skipped line
//  empty: null,         // how to interpret empty values (`''`)

//  recordClass: Array   // to get [id, name] instead of {id, name}

//  columnClass: class extends CSVColumn {...}
    columns: [
      'id',              // 1st column: read as `id`, unquote
      null,              // 2nd column: to ignore
      [
        'name',          // 3rd column: read as `name`
//      'VARCHAR2',      // may be used by the custom `columnClass`
//      ...
      ]

//    header: 2,         // to read `columns` from first two CSV lines 
//    mask: 0b101,       // only the 1st and 3rd column 
//    maxColumns: 16384, // leak protection: 16384 is the Excel limit

})

myReadUtf8CsvTextStream.pipe (csv)

for await (const {id, name} of csv) {
// do something with `id` and `name` 
}
```

# Description

The input stream must be a utf-8 encoded CSV text with either `CRLF` (`'\r\n'`) or `LF` (`'\n'`) line breaks.

In general, this text may contain:
* first, `${skip} >= 0` totally ignored lines (the margin);
* then, `${header} >= 0` lines describing the column model (e. g. one line with column names, but maybe more to specify types etc.);
* finally, the body: a sequence of uniformly formatted lines.

`CSVReader` skips the margin, reads the header and then yields one record object for each line of the body. The one exception is for a source consisting of a single line break (this is how MS Excel saves empty sheets) — in this case, no record is yielded at all.

Records may represent lines as plain `Array`s of values or as key-value dictionary objects: it's configurable via the `recordClass` option. Custom classes are allowed.

Each record may be augmented with an extra property containing the row number: this is configured via `rowNumField` and `rowNumBase` options.

It's presumed that all body lines have the same structure: at least, the same number of cells. The data model is either provided as the `columns` option, or is read from the first `${header}` lines (only `${mask}`ed columns, when set). In all cases, for each definition provided, a [CSVColumn](https://github.com/do-/node-csv-events/wiki/CSVColumn) or its descendant instance is created.

# Constructor Options
## Low Level 
These options are passed to the internal [CSVEventEmitter](https://github.com/do-/node-csv-events/wiki/CSVEventEmitter) instance:
|Name|Default value|Description|
|-|-|-|
|`delimiter`|`','`|Column delimiter|
|`empty`|`null`|The `value` corresponding to zero length cell content|
|`maxLength`|1e6|The maximum cell length allowed (to prevent a memory overflow)|

## Row Selection and Numbering
|Name|Default value|Description|
|-|-|-|
|`recordClass`|`Object`|May be set as `Array`|
|`rowNumBase`|`1`|The 1st output record line # |
|`rowNumField`|`null`|The name of the line # property (`null` for no numbering)|
|`skip`|`0`|Number of top lines to ignore (before `header`, if any)|

## Column Definitions
|Name|Default value|Description|
|-|-|-|
|`columnClass`|[CSVColumn](https://github.com/do-/node-csv-events/wiki/CSVColumn)||
|`columns`||Explicit column definitions|
|`mask`|`0`|Unless `0` with `header` set, only `mask`ed columns will be read|
|`maxColumns`|`16384`|Maximum # of columns in the `header` (to prevent a memory overflow)|
|`header`|`0`|Number of lines to gather `columns` definition|

Specifying columns is mandatory: either explicitly (as the `columns` option) or via the first `header` text lines. 

The `columns` option, is set. must be an array which every element is:
* either `null` (for columns to bypass)
* or a `[name, ...]` array (2nd element and so on are ignored by [CSVColumn](https://github.com/do-/node-csv-events/wiki/CSVColumn) but may be used in derived classes)
  * that can be shortened to a string `name`.

`name`s are used as keys when constructing output objects (unless `recordClass === Array` in which case column `names` are ignored).

Corresponding values are `string`s, except for the zero length case when the `empty` option value is used instead, `null` by default.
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
//  recordClass: class {
//    valueOf () {       // skip records with _error set
//      return this._error ? null : this
//    }
//  }

//  columnClassSelector: (name, ...) => {/* some CSVColumn descendants */}
//  ...or...
//  columnClass: class extends CSVColumn {...} // one custom for all

    columns: [
      'id',              // 1st column: read as `id`
      null,              // 2nd column: to ignore
      [
        'name',          // 3rd column: read as `name`
//      'VARCHAR2',      // may be used by the custom `columnClass`
//      ...
      ]

//    header: 2,         // to read `columns` from first two CSV lines 
//    mask: 0b101,       // only the 1st and 3rd column will be read
//    maxColumns: 16384, // leak protection: 16384 is the Excel limit

})

const note = err => csv.record._error ??= err

csv
  .on ('c-error', note)
  .on ('r-error', note)

myReadUtf8CsvTextStream.pipe (csv)

for await (const {id, name} of csv) {
// do something with `id` and `name` 
}
```

# Description
## General Structure

The input stream must be a CSV text.

The encoding is determined by the first bytes:
* `FE FF` is recognized as the `utf-16le` [BOM](https://en.wikipedia.org/wiki/Byte_order_mark);
* `EF BB BF` — as the `utf-8` BOM;
* any text starting otherwise is considered BOMless `utf-8`.

When the BOM is present, it must entirely fit in the first chunk fed to the reader.

For line breaks, both `CRLF` (`'\r\n'`) and `LF` (`'\n'`) work. They can even coexist in one stream.

In general, the text may contain:
* first, `${skip} >= 0` totally ignored lines (the margin);
* then, `${header} >= 0` lines describing the column model (e. g. one line with column names, but maybe more to specify types etc.);
* finally, the body: a sequence of uniformly formatted lines.

`CSVReader` skips the margin, reads the header and then yields one record object for each line of the body. The one exception is for a source consisting of a single line break (this is how MS Excel saves empty sheets) — in this case, no record is yielded at all.

## Columns

It's presumed that all body lines have the same structure: at least, the same number of cells. The data model is either provided as the `columns` option, or is read from the first `${header}` lines (only `${mask}`ed columns, when set). In all cases, for each definition provided, a [CSVColumn](https://github.com/do-/node-csv-events/wiki/CSVColumn) or its descendant instance is created.

Custom `columnClass`es may carry extra metainformation (e. g. column type, default value etc.) and use it to alter output records content by overloading the `value` property getter. 

Different columns may be represented by different classes: this is determined by a function set as the `columnClassSelector`.

## Records

By default, each incoming CSV line is transformed into a plain object with properties corresponding to `CSVReader's` columns.

Alternatively, you can have records in form of `Array`s of values (again, one element per column) by setting `recordClass: Array`.

More flexibility is available by using a custom `recordClass`. It can:
* implement specific setters for individual fields (bound by name to corresponding columns);
* override the [`valueOf()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/valueOf), which result is passed to [`push`](https://nodejs.org/docs/latest/api/stream.html#readablepushchunk-encoding) and so goes into the stream;
  * except for [nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) values that are silently ignored.

Custom classes are too allowed as `recordClass` values. This is the way to add some final formatting by implementing the [`valueOf()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/valueOf) method since these are its results that are utimately [`push`](https://nodejs.org/docs/latest/api/stream.html#readablepushchunk-encoding)ed into the stream instead of raw records. [Nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) `valueOf()` results are silently skipped.

Each record may be augmented with an extra property containing the row number: this is configured via `rowNumField` and `rowNumBase` options.

## Error handling
With `CSVReader`, developers may (relatively) safely perform all necessary data validations by throwing errors from custom constructors, `value` getters, `valueOf()` etc.

All errors thrown from within `'c'` event handlers (that is, at the end of a cell) are emitted as `'c-error'` events.

All errors thrown from within `'r'` event handlers (that is, at the end of a line) are emitted as `'r-error'` events.

In both cases, unless a custom handler is installed, the `CSVReader` instance is [destroy](https://nodejs.org/docs/latest/api/stream.html#readabledestroyerror)ed with the incoming error.

# Constructor Options
## Low Level 
These options are passed to the internal [CSVEventEmitter](https://github.com/do-/node-csv-events/wiki/CSVEventEmitter) instance:
|Name|Default value|Description|
|-|-|-|
|`delimiter`|`','`|Column delimiter|
|`empty`|`null`|The `value` corresponding to zero length cell content|
|`maxLength`|1e6|The maximum cell length allowed (to prevent a memory overflow)|

## Column Definitions
|Name|Default value|Description|
|-|-|-|
|`columnClass`|[CSVColumn](https://github.com/do-/node-csv-events/wiki/CSVColumn)|the class of column definition objects (if one for all)|
|`columnClassSelector`|`(name,...) => this.columnClass`| column definition class selector |
|`columns`||Explicit column definitions|
|`mask`|`0`|Unless `0` with `header` set, only `mask`ed columns will be read|
|`maxColumns`|`16384`|Maximum # of columns in the `header` (to prevent a memory overflow)|
|`header`|`0`|Number of lines to gather `columns` definition|

## Row Selection and Numbering
|Name|Default value|Description|
|-|-|-|
|`recordClass`|`Object`|May be set as `Array`|
|`rowNumBase`|`1`|The 1st output record line # |
|`rowNumField`|`null`|The name of the line # property (`null` for no numbering)|
|`skip`|`0`|Number of top lines to ignore (before `header`, if any)|

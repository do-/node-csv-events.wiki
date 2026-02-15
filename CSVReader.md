`CSVReader` is an asynchronous [CSV](https://datatracker.ietf.org/doc/html/rfc4180) parser implemented as a [stream.Transform](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform) from a binary readable stream representing utf-8 encoded input into a readable object stream.

Each CSV line read produces one output object. The mapping is defined when creating the `CSVReader` instance.

```js
const {CSVReader} = require ('csv-events')

const csv = CSVReader ({
//  delimiter: ',',
//  skip: 0,           // header lines
//  rowNumField: '#',  // how to name the line # property
//  rowNumBase: 1,     // what # has the 1st not skipped line
//  empty: null,       // how to interpret empty values (`''`)
    columns: [
      'id',            // 1st column: read as `id`, unquote
      null,            // 2nd column: to ignore
      {
        name: 'name',  // 3rd column: read as `name`
//      raw: true      // if you prefer to leave it quoted
      }, 
    ]
})

myReadUtf8CsvTextStream.pipe (csv)

for await (const {id, name} of csv) {
// do something with `id` and `name` 
}
```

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
|`header`|`0`|Number of lines to gather `columns` definition|
|`rowNumBase`|`1`|The 1st output record line # |
|`rowNumField`|`null`|The name of the line # property (`null` for no numbering)|
|`skip`|`0`|Number of top lines to ignore (before `header`, if any)|

## Column Definitions
|Name|Default value|Description|
|-|-|-|
|`columns`||See below|

### More on `columns`
Specifying `columns` is mandatory to create a `CSVReader`. It must be an array which every element is:
* either `null` (for columns to bypass)
* or a `{name, raw}` object
  * that can be shortened to a string `name`.

`name`s are used as keys when constructing output objects.)|

## Column Definitions
|Name|Default value|Description|
|-|-|-|
|`columns`||See below|

### More on `columns`
Specifying `columns` is mandatory to create a `CSVReader`. It must be an array which every element is:
* either `null` (for columns to bypass)
* or a `{name, raw}` object
  * that can be shortened to a string `name`.

`name`s are used as keys when constructing output objects.

Corresponding values are `string`s, except for the zero length case when the `empty` option value is used instead, `null` by default.

Normally, those string values come unquoted, but by using the `raw` option, one can turn off this processing. This may have sense in two cases:
* the values read are immediately printed into another CSV stream, so quotes are reused;
* for data guaranteed to be printed as is, reading raw cells content is slightly faster.

For CSV rows with less cells than `columns.length`, properties my be missing. The `\n` CSV will be read as a single `{}` object.
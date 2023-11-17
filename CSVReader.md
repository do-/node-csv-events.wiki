`CSVReader` is an asynchronous [CSV](https://datatracker.ietf.org/doc/html/rfc4180) parser implemented as a [stream.Transform](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform) from a binary readable stream representing utf-8 encoded input into a readable object stream.

Each CSV line read produces one output object. The mapping is defined when creating the `CSVReader` instance.

```js
const {CSVReader} = require ('csv-events')

const csv = CSVReader ({
//  delimiter: ',',
//  empty: null,
    columns: [
      'id',            // 1st column: read as `id`, unquote
      null,            // 2nd column: to ignore
      {
        name: 'name',  // 3rd column: read as `name`
//      raw: true      // leave it quoted, e. g. to print in CSV
      }, 
    ]
})

myReadUtf8CsvTextStream.pipe (csv)

for await (const {id, name} of csv) {
// do something with `id` and `name` 
}
```

# Constructor Options
|Name|Default value|Description|
|-|-|-|
|`columns`| |Array of column definitions (see below)|
|`delimiter`|`','`|Column delimiter|
|`empty`|`null`|The `value` corresponding to zero length cell content|
|`maxLength`|1e6|The maximum `buf.length` allowed (inherently, the maximum length of `write` and `end` arguments)|
## More on `columns`
Specifying `columns` is mandatory to create a `CSVReader`. It must be an array which every element is:
* either `null` (for columns to bypass)
* or a `{name, raw}` object
  * that can be shortened to a string `name`.
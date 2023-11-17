`CSVEventEmitter` is an asynchronous [CSV](https://datatracker.ietf.org/doc/html/rfc4180) parser implemented as a [stream.Transform](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform)

```js
const {CSVReader} = require ('csv-events')
```

# Constructor Options
|Name|Default value|Description|
|-|-|-|
|`columns`| |Array of column definitions: strings or `{name, raw}` objects|
|`delimiter`|`','`|Column delimiter|
|`empty`|`null`|The `value` corresponding to zero length cell content|
|`maxLength`|1e6|The maximum `buf.length` allowed (inherently, the maximum length of `write` and `end` arguments)|

`CSVEventEmitter` is an [events](https://nodejs.org/dist/latest/docs/api/events.html) based synchronous [CSV](https://datatracker.ietf.org/doc/html/rfc4180) parser.

```js
const {CSVEventEmitter} = require ('csv-events')

const ee = new CSVEventEmitter ({
   mask: 0b101 // only 1st and 3rd column will be signaled
// delimiter: ',',
// empty: null,
// maxLength: 1e6,
})

const names = []; ee.on ('c', () => {
  if (ee.row !== 0n && ee.column === 1) names.push (ee.value)
})

const callback = err => console.log (err ?? 'OK')

ee.write ('ID,NAME\r\n', callback)
ee.write ('1,admin\n',   callback)
ee.end   ('2,user\n',    callback) // `names` will be ['admin', 'user']
```

Incoming data are supplied as [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) arguments to `write ()` and `end ()` methods. Errors are reported via a callback, in a [Writable](https://nodejs.org/dist/latest/docs/api/stream.html#class-streamwritable)-like manner.

During each of that calls, a series of `'c'` (_"cell"_) and `'r'` (_[end of] "row"_) events is emitted.

No event carries any payload. Subscribers have access to the current cell's `value` along with its `row` and `column` number via the emitter's properties.

So, each one chunk of a CSV source is processed synchronously. Parsing huge strings at once may lead to a considerable performance degradation. In applications, using [CSVReader](https://github.com/do-/node-csv-events/wiki/CSVReader) or a similar streaming wrapper is strongly encouraged.

# Installation
```
npm install csv-events
```

# Constructor Options
|Name|Default value|Description|
|-|-|-|
|`mask`|`0`|Bit mask of required fields, `0` means 'all'|
|`delimiter`|`','`|Column delimiter|
|`empty`|`null`|The `value` corresponding to zero length cell content|
|`emptyDoc`|`\r\n`|If this equals the complete CSV text, no event is emitted at all|
|`maxLength`|1e6|The maximum `buf.length` allowed (inherently, the maximum length of `write` and `end` arguments)|

# Events
|Name|Payload|Description|
|-|-|-|
|`c`|`column`| Emitted for each cell which number satisfies `mask` when its content is available (via `value` and `raw` properties, see below)|
|`r`| | Emitted for each row completed|

# Properties
|Name|Type|Description|
|-|-|-|
|`unit`|Number or Bigint|`1` corresponding to `mask` by type|
|`row`|BigInt|Number of the current row: `0n` for the CSV header, if present|
|`column`|Number|Number of the current column, `0` based|
|`index`|Number or Bigint|Single bit mask corresponding to `column` (2**column)|
|`buf`|String|The internal buffer containing unparsed portion of the text gathered from `write` arguments|
|`from`|Number|Starting position of the current cell in `buf`|
|`to`|Number|Ending position of the current cell in `buf`|
|`raw`|String|Verbatim copy of `buf` between `from` and `to`, except row delimiters (computed property)|
|`value`|String|Unquoted `raw`, replaced with `empty` for an unquoted zero length string (computed property)|

# Methods
## `end (s, cb)`
A wrapper for `write (s, cb)` (see below) called for the last text portion `s`. Guarantees that the last CSV line is `'\n'` terminated.

## `write (s, cb)`
Appends `s` to the internal buffer and emits all events for its parseable part.

Calls `cb ()` afterwards. If an error is occured (which can only be a `maxLength` overfolw), it's passed as an argument: `cb (err)`.

The unparsed text is keept buffered.

# Limitations
## Line Breaks
`CSVEventEmitter` always recognizes both:
* `CRLF` (`'\r\n'`, RFC 4180, Windows style) and
* `LF`  (`'\n'`, UNIX style)
as line breaks without explicit option setting.

There is no way to apply `CSVEventEmitter` directly to texts generated with MacOS pre-X, Commodore, Amiga etc. neither any plans to implement such compatibility features.

## CSV Validity
`CSVEventEmitter` doesn't make any attempt to restore data from broken CSV source. So, a single unbalanced double quote will make all the rest of file lost.

The best `CSVEventEmitter` can do in such case is not to waste too much memory keeping its internal buffer not bigger than `maxLength` characters.
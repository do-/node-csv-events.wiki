# Static methods
## `unquote`
For any correctly escaped CSV cell string content, this method returns its unquoted value:
* empty strings and strings starting with any character but `"` are returned unchanged;
* from `"`-quoted strings, first and last chars are trimmed, the rest is returned with all double quote pairs (`""`) replaced with single `"` occurences.

For any argument not being a valid CSV cell content (e. g. non-string arguments), the behavior is not defined.
> just the quick facts, clean up l8r

## `${__NAILS_PATH}`
- defaults to `~/.nails:/usr/lib/nails:/usr/local/lib/nails`
- breaks on colon, just like `$PATH`
- if exists and ends with a colon, is concatenated with the default value

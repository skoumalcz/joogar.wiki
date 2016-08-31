# v0.1.9 alpha

_Released: 2016-08-31_

JoogarCursor does not return true in isClosed() method after close() was called. 

# v0.1.8 alpha

_Released: 2016-07-29_

Implemented WAL mode for API 11 - 15, so now it is enabled by default for API >= 11. 

# v0.1.7 alpha

_Released: 2016-06-18_

Small select optimization.

# v0.1.6 alpha

_Released: 2016-06-08_

Support for WAL mode and making it default for API >=16. Thanks to WAL you can read from database in parallel with currently running transaction. When WAL mode is enabled all transactions are in IMMEDIATE mode.

# v0.1.3 alpha

_Released: 2016-01-19_

More descriptive exception for uninitialized entity manipulation. 

# v0.1.2 alpha

_Released: 2016-01-17_

Better API for JoogarCursor. Use `JoogarCursor.size()` for row count, `JoogarCursor.current()` for current row. Published `JoogarCursor.hashNext()` method. 

# v0.1.1 alpha

_Released: 2016-01-10_

Added support for bulk save without transaction or in your own transaction. See methods `JoogarRecord.save(Collection<T> gCollection);` and `JoogarRecord.save(T... gArray);`
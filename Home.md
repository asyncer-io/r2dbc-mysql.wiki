The `r2dbc-mysql` is a [MySQL][mysql] implementation of the [R2DBC SPI](https://github.com/r2dbc/r2dbc-spi).
This implementation is not intended to be used directly, but rather to be
used as the backing implementation for a humane client library to
delegate to. See [R2DBC Homepage](https://r2dbc.io).

Let's [Getting Started](/asyncer-io/r2dbc-mysql/wiki/getting-started)!

# Our goals

- Based on [R2DBC Spec](https://r2dbc.io/spec/)
- Implement with NIO and full stack reactive streaming
- Provide features similar to [mysql-connector-j](https://github.com/mysql/mysql-connector-j)
- Full support for [MySQL][mysql] 5.5 and above, compatible with earlier versions
- Extended support for MariaDB and other distributions
- Open source under the Apache license

# Not our goal

- Old Java Date/Time API. e.g. `java.sql.Timestamp`, `java.sql.Date`
- JSON/Geometry/UUID serialization/deserialization. They can be extended by users with [`CodecRegistrar`](/asyncer-io/r2dbc-mysql/wiki/extensions#codecregistrar)

[mysql]: https://www.mysql.com
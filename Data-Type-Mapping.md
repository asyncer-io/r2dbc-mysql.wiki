# INT UNSIGNED

Default: [`Long`][java-Long-ref]

Others: [`BigInteger`][java-BigInteger-ref], [`Float`][java-Float-ref], [`Double`][java-Double-ref], [`BigDecimal`][java-BigDecimal-ref]

# INT SIGNED

Default: [`Integer`][java-Integer-ref]

Others: [`Long`][java-Long-ref], [`BigInteger`][java-BigInteger-ref], [`Float`][java-Float-ref], [`Double`][java-Double-ref], [`BigDecimal`][java-BigDecimal-ref]

# TINYINT UNSIGNED

Default: [`Short`][java-Short-ref]

Others: [`Integer`][java-Integer-ref], [`Long`][java-Long-ref], [`BigInteger`][java-BigInteger-ref], [`Float`][java-Float-ref], [`Double`][java-Double-ref], [`BigDecimal`][java-BigDecimal-ref]

Specials: [`Boolean`][java-Boolean-ref] if it is `TINYINT(1) UNSIGNED`

# TINYINT SIGNED

Default: [`Byte`][java-Byte-ref]

Others: [`Short`][java-Short-ref], [`Integer`][java-Integer-ref], [`Long`][java-Long-ref], [`BigInteger`][java-BigInteger-ref], [`Float`][java-Float-ref], [`Double`][java-Double-ref], [`BigDecimal`][java-BigDecimal-ref]

Specials: [`Boolean`][java-Boolean-ref] if it is `TINYINT(1) SIGNED`

# BOOLEAN

It is an alias of `TINYINT(1) SIGNED` in MySQL.

# SMALLINT UNSIGNED

Default: [`Integer`][java-Integer-ref]

Others: [`Long`][java-Long-ref], [`BigInteger`][java-BigInteger-ref], [`Float`][java-Float-ref], [`Double`][java-Double-ref], [`BigDecimal`][java-BigDecimal-ref]

# SMALLINT SIGNED

Default: [`Short`][java-Short-ref]

Others: [`Integer`][java-Integer-ref], [`Long`][java-Long-ref], [`BigInteger`][java-BigInteger-ref], [`Float`][java-Float-ref], [`Double`][java-Double-ref], [`BigDecimal`][java-BigDecimal-ref]

# MEDIUMINT SIGNED/UNSIGNED

Default: [`Integer`][java-Integer-ref]

Others: [`Long`][java-Long-ref], [`BigInteger`][java-BigInteger-ref], [`Float`][java-Float-ref], [`Double`][java-Double-ref], [`BigDecimal`][java-BigDecimal-ref]

# BIGINT UNSIGNED

Default: [`BigInteger`][java-BigInteger-ref]

Others: [`Long`][java-Long-ref], [`Float`][java-Float-ref], [`Double`][java-Double-ref], [`BigDecimal`][java-BigDecimal-ref]

# BIGINT SIGNED

Default: [`Long`][java-Long-ref]

Others: [`BigInteger`][java-BigInteger-ref], [`Float`][java-Float-ref], [`Double`][java-Double-ref], [`BigDecimal`][java-BigDecimal-ref]

# FLOAT SIGNED/UNSIGNED

Default: [`Float`][java-Float-ref]

Others: [`Double`][java-Double-ref], [`BigDecimal`][java-BigDecimal-ref]

# DOUBLE SIGNED/UNSIGNED

Default: [`Double`][java-Double-ref]

Others: [`Float`][java-Float-ref], [`BigDecimal`][java-BigDecimal-ref]

# DECIMAL SIGNED/UNSIGNED

Default: [`BigDecimal`][java-BigDecimal-ref]

Others: [`Float`][java-Float-ref], [`Double`][java-Double-ref]

# BIT

Default: [`ByteBuffer`][java-ByteBuffer-ref]

Others: [`BitSet`][java-BitSet-ref], `byte[]`

Specials: [`Boolean`][java-Boolean-ref] if it is `BIT(1)`

# DATETIME

Default: [`LocalDateTime`][java-LocalDateTime-ref]

Others: [`ZonedDateTime`][java-ZonedDateTime-ref], [`OffsetDateTime`][java-OffsetDateTime-ref], [`Instant`][java-Instant-ref]

# TIMESTAMP

Default: [`ZonedDateTime`][java-ZonedDateTime-ref]

Others: [`LocalDateTime`][java-LocalDateTime-ref], [`OffsetDateTime`][java-OffsetDateTime-ref], [`Instant`][java-Instant-ref]

# DATE

Default: [`LocalDate`][java-LocalDate-ref]

# TIME

Default: [`LocalTime`][java-LocalTime-ref]

Others: [`Duration`][java-Duration-ref], [`OffsetTime`][java-OffsetTime-ref]

# YEAR

Default: [`Short`][java-Short-ref]

Others: [`Integer`][java-Integer-ref], [`Long`][java-Long-ref], [`BigInteger`][java-BigInteger-ref], [`Year`][java-Year-ref], [`Float`][java-Float-ref], [`Double`][java-Double-ref], [`BigDecimal`][java-BigDecimal-ref]

# VARCHAR / NVARCHAR / CHAR / NCHAR

Default: [`String`][java-String-ref]

# VARBINARY

Default: [`ByteBuffer`][java-ByteBuffer-ref]

Others: `byte[]`

# ENUM

Default: [`String`][java-String-ref]

Others: `enum` class

# SET

Default: `String[]`

Others: [`String`][java-String-ref]

Specials: [`Set<T>`][java-Set-ref], require getting it with a [`ParameterizedType`][java-ParameterizedType-ref], `T` should be [`String`][java-String-ref] or an `enum` class

# BLOB / LONGBLOB / MEDIUMBLOB / TINYBLOB

Default: [`ByteBuffer`][java-ByteBuffer-ref]

Others: [`Blob`][r2dbc-Blob-ref], `byte[]`

# TEXT / LONGTEXT / MEDIUMTEXT / TINYTEXT / JSON

Default: [`String`][java-String-ref]

Others: [`Clob`][r2dbc-Clob-ref]

The `JSON` in some distributions is an alias for `TEXT`.

# GEOMETRY

Default: `byte[]`

Others: [`Blob`][r2dbc-Blob-ref]

[java-BigDecimal-ref]: https://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html
[java-BigInteger-ref]: https://docs.oracle.com/javase/8/docs/api/java/math/BigInteger.html
[java-BitSet-ref]: https://docs.oracle.com/javase/8/docs/api/java/util/BitSet.html
[java-Boolean-ref]: https://docs.oracle.com/javase/8/docs/api/java/lang/Boolean.html
[java-Byte-ref]: https://docs.oracle.com/javase/8/docs/api/java/lang/Byte.html
[java-ByteBuffer-ref]: https://docs.oracle.com/javase/8/docs/api/java/nio/ByteBuffer.html
[java-Double-ref]: https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html
[java-Float-ref]: https://docs.oracle.com/javase/8/docs/api/java/lang/Float.html
[java-Integer-ref]: https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html
[java-Long-ref]: https://docs.oracle.com/javase/8/docs/api/java/lang/Long.html
[java-LocalDateTime-ref]: https://docs.oracle.com/javase/8/docs/api/java/time/LocalDateTime.html
[java-ZonedDateTime-ref]: https://docs.oracle.com/javase/8/docs/api/java/time/ZonedDateTime.html
[java-OffsetDateTime-ref]: https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html
[java-Instant-ref]: https://docs.oracle.com/javase/8/docs/api/java/time/Instant.html
[java-LocalDate-ref]: https://docs.oracle.com/javase/8/docs/api/java/time/LocalDate.html
[java-Duration-ref]: https://docs.oracle.com/javase/8/docs/api/java/time/Duration.html
[java-LocalTime-ref]: https://docs.oracle.com/javase/8/docs/api/java/time/LocalTime.html
[java-OffsetTime-ref]: https://docs.oracle.com/javase/8/docs/api/java/time/OffsetTime.html
[java-Year-ref]: https://docs.oracle.com/javase/8/docs/api/java/time/Year.html
[java-Short-ref]: https://docs.oracle.com/javase/8/docs/api/java/lang/Short.html
[java-String-ref]: https://docs.oracle.com/javase/8/docs/api/java/lang/String.html
[java-Set-ref]: https://docs.oracle.com/javase/8/docs/api/java/util/Set.html
[java-ParameterizedType-ref]: https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/ParameterizedType.html
[r2dbc-Blob-ref]: https://javadoc.io/static/io.r2dbc/r2dbc-spi/1.0.0.RELEASE/io/r2dbc/spi/Blob.html
[r2dbc-Clob-ref]: https://javadoc.io/static/io.r2dbc/r2dbc-spi/1.0.0.RELEASE/io/r2dbc/spi/Clob.html

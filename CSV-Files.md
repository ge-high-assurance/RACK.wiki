# CSV File Format

The Comma-Separated Values format is one of the formats used by SemTK for both ingestion of data and for query responses.

This file format is defined by [RFC 4180](https://datatracker.ietf.org/doc/html/rfc4180), and enjoys wide support in tools like Microsoft Excel and libraries like Python's [csv](https://docs.python.org/3/library/csv.html) package and Apache's [commons-csv](https://commons.apache.org/proper/commons-csv/) Java library.

While RFC 4180 describes the format in detail, there are some highlights to be aware of when reading or writing raw CSV files:

1. Fields containing line breaks (CRLF), double quotes, and commas should be enclosed in double-quotes.
2. If double-quotes are used to enclose fields, then a double-quote appearing inside a field must be escaped by preceding it with another double quote.

## Text encoding

The RACK CLI is programmed to expect files encoded in UTF-8. It will tolerate a UTF-8 signature at the beginning of a file, but does not require one. The RACK CLI will always emit UTF-8 encoded files.
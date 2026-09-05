Contains the specification for parsing or rendering a text string using the [Parse Text](https://github.com/dotxyteam/JEnterpriseServiceBus/wiki/%22Parse-Text%22-Operation) and [Render Text](https://github.com/dotxyteam/JEnterpriseServiceBus/wiki/%22Render-Text%22-Operation) operations.

# General

## Name
The text format name.

## Kind
The Type of formatting for the text. It can be either Delimited or Fixed.

### Delimited kind
The text in each column is separated by a delimiter character, specified in the column separator field. Each record is separated by the character specified in the Record Delimiter field. You must define a custom schema (list of columns) in the Columns table.

### Fixed Kind
The text in each column occupies a fixed position on the record. You must specify the fill character, and the schema (list of columns). Each column has a fixed size.

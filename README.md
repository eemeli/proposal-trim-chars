# Trim Specific Characters

- Stage: **1**
- Champion: [Eemeli Aro](https://github.com/eemeli)
- Presentations:
  - 2026.11: For Stage 1 or 2 ([slides](https://docs.google.com/presentation/d/1W81uPDm-GSq0we1wA3xnDYsR9kqV4-gVTn8VgB0tScg/edit))

When processing String values from user input or otherwise,
needing to trim the String of its outer whitespace or other characters is a very common need.
JavaScript supports this with the
[String.prototype.trim](https://tc39.es/ecma262/#sec-string.prototype.trim),
[.trimStart](https://tc39.es/ecma262/#sec-string.prototype.trimstart), and
[.trimEnd](https://tc39.es/ecma262/#sec-string.prototype.trimend) functions.

However, currently String trimming is restricted to only trimming white space,
which is defined as:

> The definition of white space is the union of _WhiteSpace_ and _LineTerminator_.

where the _WhiteSpace_ [definition](https://tc39.es/ecma262/#table-white-space-code-points) includes

> any code point in general category “Space_Separator”

This is somewhat problematic for at least two reasons:

1. The set of trimmed characters may change when the Unicode standard is updated.
   This is rare, but does happen; the most recent such change was made in Unicode 6.3 (2013),
   when MONGOLIAN VOWEL SEPARATOR U+180E was re-classified as a formatting character instead of a space character.

2. The set of trimmed characters may not match user expectations,
   in particular when parsing syntax that has a different definition for "white space".
   For example, [JSONWhiteSpace](https://tc39.es/ecma404/#prod-JSONWhiteSpace) only allows for
   `\r`, `\n`, `\t`, and space characters as white space.
   Using String.prototype.trim when parsing JSON would lead to treating additional characters as white space.

We should allow for the set of trimmed characters to be user-customizable.

## Use Cases

Whitespace trimming is a very common operation when parsing a value from a string.
All well-defined syntaxes for formats used for interchange are explicit about their definitions of whitespace,
for example:
- HTML: `\r`, `\n`, `\f`, `\t`, and space
- JSON and XML: `\r`, `\n`, `\t`, and space
- Java Properties: `\f`, `\t`, and space
- YAML and TOML: `\t` and space

When parsing these formats with JavaScript,
using `.trim()` for string trimming is currently not possible.

Beyond whitespace, strings that are processed in JavaScript
often contain outer characters that need to be trimmed.
This is needed for the normalization of string values,
such as removing trailing slashes from a URL path, or, as requested in
[proposal-string-left-right-trim#22](https://github.com/tc39/proposal-string-left-right-trim/issues/22),
trimming a leading `?`.

## Customizable Trimming Elsewhere

At least the following languages' standard libraries allow for string trimming to be customized:

| Language    | Function                                                                                 | Argument type                                                                             |
| ----------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Common Lisp | [string-trim](https://novaspec.org/cl/f_string-trim)                                     | sequence of characters                                                                    |
| C#          | [String.Trim](https://learn.microsoft.com/en-us/dotnet/api/system.string.trim)           | character or array of characters                                                          |
| Go          | [strings.Trim](https://pkg.go.dev/strings#Trim)                                          | string of characters                                                                      |
| PHP         | [trim](https://www.php.net/manual/en/function.trim.php)                                  | string of characters                                                                      |
| Python      | [str.strip](https://docs.python.org/3/builtins/stdtypes.html#str.strip)                  | string of characters                                                                      |
| Rust        | [str.trim_matches](https://doc.rust-lang.org/std/primitive.str.html#method.trim_matches) | a char, a slice of chars, or a function or closure that determines if a character matches |

## Proposed Solution

Add an optional _trimStrings_ argument to the
[String.prototype.trim](https://tc39.es/ecma262/#sec-string.prototype.trim),
[.trimStart](https://tc39.es/ecma262/#sec-string.prototype.trimstart), and
[.trimEnd](https://tc39.es/ecma262/#sec-string.prototype.trimend) functions.
If present, this would be required to be a non-String iterable of Strings
that would be trimmed from the start and/or end of the string:

```js
"\n\n foo".trim(["\r", "\n"]); // ' foo'
"bar:: ".trimEnd([": "]); // 'bar:'
"💙💚🧡💙".trimStart(["💙"]); // '💚🧡💙'

"\n\n foo".trim([]); // "\n\n foo"
"\n\n foo".trim("\r\n"); // TypeError
```

## Alternatives

It is already now possible to trim strings using regular expressions,
but this is not very ergonomic. For example, compare:

```js
jsonValue.replace(/^[\r\n\t ]+|[\r\n\t ]+$/g, "");
jsonValue.trim(["\r", "\n", "\t", " "]);
```

The `.trim()` argument could accept a String,
which would allow for e.g. `"\r\n\t "` to be used as a value
instead of `["\r", "\n", "\t", " "]`.
This would be potentially confusing for users who could presume that
this would trim the exact sequence of characters only,
as well as making it more challenging to trim emoji and other sequences
that consist of more than one Unicode code point.

Rather than adding an argument to the existing functions,
we could add new String functions like
`.trimMatches()`,  `.trimStartMatches()`, and `.trimEndMatches()`
which would require the argument.
However, this seems quite unnecessary unless adding the argument turns out to be web-incompatible.

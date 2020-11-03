According to the official [YAML website](https://yaml.org/), YAML is *"a human friendly data serialization standard for all programming languages"*. The Cac Yaml Parser implements a subset of the [YAML specification](https://www.yaml.org/spec/1.2/spec.html). Specifically, it implements the minimum set of features needed to use YAML as a Configuration AS Code file format.

## Scalars
The syntax for scalars is similar to the C# syntax.

### Strings
Strings in YAML can be wrapped both in single and double quotes. In some cases, they can also be unquoted:

```yaml
A string in YAML
'A singled-quoted string in YAML'
"A double-quoted string in YAML"
```

Quoted styles are useful when a string starts or end with one or more relevant spaces, because unquoted strings are trimmed on both end when parsing their contents. Quotes are required when the string contains special or reserved characters.

When using single-quoted strings, any single quote ' inside its contents must be doubled to escape it:

```yaml
'A single quote '' inside a single-quoted string'
```

Strings containing any of the following characters must be quoted. Although you can use double quotes, for these characters it is more convenient to use single quotes, which avoids having to escape any backslash \:

- `:`, `{`, `}`, `[`, `]`, `,`, `&`, `*`, `#`, `?`, `|`, `-`, `<`, `>`, `=`, `!`, `%`, `@`

The double-quoted style provides a way to express arbitrary strings, by using \ to escape characters and sequences. For instance, it is very useful when you need to embed a \n or a Unicode character in a string.

```yaml
"A double-quoted string in YAML\n"
```

If the string contains any of the following control characters, it must be escaped with double quotes:

- `\0`, `\a`, `\b`, `\t`, `\n`, `\v`, `\f`, `\r` and `\x01` to `\x1f`

Finally, there are other cases when the strings must be quoted, no matter if you're using single or double quotes:

 - When the string is `true` or `false` (otherwise, it would be treated as a boolean value);
 - When the string is `null` or `~` (otherwise, it would be considered as a `null` value);
 - When the string looks like a number, such as integers (e.g. `2`, `14`, etc.), floats (e.g. `2.6`, `14.9`) and hexadecimal numbers (e.g. `0xFF`, etc.) (otherwise, it would be treated as a numeric value);
 - When the string looks like a date (e.g. 2014-12-31) (otherwise it would be automatically converted into a Unix timestamp).
 
When a string contains line breaks, you can use the literal style, indicated by the pipe (|), to indicate that the string will span several lines. In literals, newlines are preserved:

```yaml
|
  \/ /| |\/| |
  / / | |  | |__
```

Alternatively, strings can be written with the folded style, denoted by >, where each line break is replaced by a space:

 ```yaml
>
  This is a very long sentence
  that spans several lines in the YAML.

# This will be parsed as follows: (notice the trailing \n)

>-
  This is a very long sentence
  that spans several lines in the YAML.

# "This is a very long sentence that spans several lines in the YAML."
```

> Notice the two spaces before each line in the previous examples. They won't appear in the resulting strings.

### Numbers
 
```yaml
# an integer
12
 ```

```yaml
# an hexadecimal
0xC
```

```yaml
# a float
13.4
```

### Nulls

Nulls in YAML can be expressed with `null` or `~`.

### Booleans

Booleans in YAML are expressed with `true` and `false`.

### Dates

YAML uses the [ISO-8601](https://www.iso.org/iso-8601-date-and-time-format.html) standard to express dates:

```yaml
2001-12-14T21:59:43.10-05:00
```

```yaml
# simple date
2002-12-14
```

## Collections

A YAML file is rarely used to describe a simple scalar. Most of the time, it describes a collection. YAML collections can be a sequence (arrays in JSON) or a mapping of elements (objects in JSON).

Sequences use a dash followed by a space:

```yaml
- CSharp
- Vb
- Ecmascript
```

The previous YAML file is equivalent to the following JSON code:

```json
["CSharp", "Vb", "Ecmascript"]
```

Mappings use a colon followed by a space (: ) to mark each key/value pair:

```yaml
CSharp: 5.2
MsSql: 5.1
Apache: 2.2.20
```

which is equivalent to this JSON code:

```json
{ "CSharp": 5.2, "MsSql": 5.1, "Apache": "2.2.20" }
```

> In a mapping, a key can be any valid scalar.

The number of spaces between the colon and the value does not matter:

```yaml
CSharp: 5.2
MsSql:  5.1
Apache: 2.2.20
```

YAML uses indentation with one or more spaces to describe nested collections:

```yaml
'package 1.0':
  CSharp:    5.0
  Nuget: 1.2
'package 1.2':
  CSharp:    5.2
  Nuget: 1.3
```

The above YAML is equivalent to the following CSharp code:

```json
{
    "package 1.0": {
        "CSharp": 5.0,
        "Nuget": 1.2
    },
    "package 1.2": {
        "CSharp": 5.2,
        "Nuget": 1.3
    }
}
```

There is one important thing you need to remember when using indentation in a YAML file: Indentation must be done with one or more spaces, but never with tabulators.

You can nest sequences and mappings as you like:

```yaml
'Chapter 1':
  - Introduction
  - Event Types
'Chapter 2':
  - Introduction
  - Helpers
```

YAML can also use flow styles for collections, using explicit indicators rather than indentation to denote scope.

A sequence can be written as a comma separated list within square brackets (`[]`):

```yaml
[CSharp, Vb, Ecmascript]
```

A mapping can be written as a comma separated list of key/values within curly braces (`{}`):

```yaml
{ CSharp: 5.2, MsSql: 5.1, Apache: 2.2.20 }
```

You can mix and match styles to achieve a better readability:

```yaml
'Chapter 1': [Introduction, Event Types]
'Chapter 2': [Introduction, Helpers]
```

```yaml
'package 1.0': { CSharp: 5.0, Nuget: 1.2 }
'package 1.2': { CSharp: 5.2, Nuget: 1.3 }
```

## Comments

Comments can be added in YAML by prefixing them with a hash mark (`#`):

```yaml
# Comment on a line
"package 1.0": { CSharp: 5.0, Nuget: 1.2 } # Comment at the end of a line
"package 1.2": { CSharp: 5.2, Nuget: 1.3 }
```

> Comments are ignored by the YAML parser and do not need to be indented according to the current level of nesting in a collection.

## Unsupported YAML Features

The following YAML features are not supported by the package Yaml component:

- Multi-documents (`---` and `...` markers);
- Complex mapping keys and complex values starting with `?`;
- Tagged values as keys;
- Explicit Typing: `!!str`, `!!float`, `!!binary`, `!!set`, `!!omap`, `!!pairs`, `!!seq`, `!!bool`, `!!int`, `!!merge`, `!!null`, `!!timestamp`, `!!value`, `!!yaml`;
- Tags (`TAG` directive; example: `%TAG ! tag:example.com,2000:app/`) and tag references (example: `!<tag:example.com,2000:app/foo>`);
- Using sequence-like syntax for mapping elements (example: `{foo, bar}`; use `{foo: ~, bar: ~}` instead).

This work, including the code samples, is licensed under a Creative Commons BY-SA 3.0 license.

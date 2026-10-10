Tag mapping lets you create **new virtual tags** derived from tags that CTI has already scanned from your music files. These virtual tags are stored in the CTI database exactly like regular scanned tags and can be used in all the same places — Custom Browse Menus, CustomSkip filters, dynamic playlists, title formats, the Song Details menu...

> **Important:** Source tags referenced in a mapping do **not** need to be listed in *Names of custom tags to scan*. CTI detects them automatically and reads them during the scan as internal source tags. They are not stored in the CTI database by themselves — only the resulting mapped tag is stored.

<br><br>

## General syntax

```
NEW_TAG = TYPE SOURCE1|SOURCE2|SOURCE3
```

| Part | Description |
|---|---|
| `NEW_TAG` | Name of the new virtual tag to create. Tag names are case-insensitive. CTI stores them in uppercase. |
| `TYPE` | One of: `oneof`, `as`, `combine` (lowercase) |
| `SOURCE1\|SOURCE2\|...` | One or more source tags or expressions, separated by `\|` |

Spaces around the = after NEW_TAG are optional (`NEW_TAG = oneof A|B` and `NEW_TAG=oneof A|B` are equivalent).<br>
**Multiple mappings** are separated by a **comma**. If a mapping definition itself needs to contain a literal comma, escape it as `\,`.

**Source parts** can be plain tag names or tag names with a **modifier** in parentheses:

| Modifier | Syntax | Description |
|---|---|---|
| Regex extract | `TAGNAME(exp = REGEX)` | Applies the regex to the tag value and uses the first capture group `$1` as the result. The regex must contain a capture group `(...)`. Spaces around `=` are optional (`exp = REGEX` and `exp=REGEX` are equivalent). |
| Fixed text | `TAGNAME(text=STRING)` | Appends the literal string `STRING` — but only if `TAGNAME` exists and has a value. The tag's actual value is ignored. |

<br><br>

## Reference example file

The examples below all refer to a track file with these tags:

```
ARTIST      = Lisa Stansfield
ALBUMARTIST = Whitney Houston
DATE        = 1992-01-01
COMMENT     = Songs-DB_Custom1: Soundtrack
GENRE       = Pop
```

<br><br>

## Mapping type: `oneof`

Uses the value of the **first source tag that exists and has a value**. As soon as a matching tag is found, the remaining sources are skipped. Useful for fallback chains.

If a source tag has multiple values (e.g. multiple artists), all values are added to the new tag.

**Example 1 — Fallback to ARTIST if COMPOSER is absent**

```
COMPOSER = oneof COMPOSER|ARTIST
```

With our example file, COMPOSER is not present, so the result is: **COMPOSER = "Lisa Stansfield"**

<br>

**Example 2 — Fallback chain across three tags**

```
GROUPING_VIRTUAL = oneof GROUPING|CONTENTGROUP|TIT1
```

Tries `GROUPING` first, then `CONTENTGROUP`, then `TIT1`. Covers files tagged with different conventions for the grouping field.

<br>

**Example 3 — Preferred performer field with fallback**

```
WORK_COMPOSER = oneof COMPOSER|ALBUMARTIST|ARTIST
```

With our example file, COMPOSER is absent but ALBUMARTIST exists, so the result is: **WORK_COMPOSER = "Whitney Houston"**

<br><br>

## Mapping type: `as`

Functionally identical to `oneof` — uses the first source that produces a value and stops. The distinction is purely conventional: `as` is typically used together with an `(exp = REGEX)` modifier to **extract and transform** a value, while `oneof` is used for plain fallback chains without transformation.

**Example 1 — Extract year from a full date**

```
YEAR = as DATE(exp = ^(\d\d\d\d))
```

The regex `^(\d\d\d\d)` captures the first four digits of DATE. Result: **YEAR = "1992"**

<br>

**Example 2 — Extract month from a full date**

```
MONTH = as DATE(exp = ^\d\d\d\d-(\d\d))
```

The regex skips the year and captures the two-digit month. Result: **MONTH = "01"**

<br>

**Example 3 — Extract a custom tag value embedded in the COMMENT field**

Some taggers (e.g. MediaMonkey) store custom data inside the COMMENT tag using a `Key: Value` format. This mapping extracts just the value:

```
CUSTOM1 = as COMMENT(exp = ^Songs-DB_Custom1:\s*(.+)$)
```

Result: **CUSTOM1 = "Soundtrack"**

<br><br>

## Mapping type: `combine`

**Concatenates** values from multiple source parts into a single string. Unlike `oneof`/`as`, it processes **all** parts in order and appends each result to what has already been accumulated.

Key points:
- Parts are processed left to right.
- Values are concatenated directly with **no automatic separator**. Use `(text= )` to insert a space, comma, or any other separator between parts.
- `(text=STRING)` only appends if the referenced tag exists — use a tag that is guaranteed to be present.
- `(exp = REGEX)` appends only the capture group `$1`, not the full tag value.
- If a source tag has multiple values, CTI attempts to pair them positionally with values already accumulated.

**Example 1 — Derive decade from year**

```
DECADE = combine DATE(exp = ^(\d\d\d))|DATE(text=0)
```

Step by step:
- `DATE(exp = ^(\d\d\d))` captures the first three digits of DATE → `199`
- `DATE(text=0)` appends the literal `0` because DATE exists → `1990`

Result: **DECADE = "1990"**

<br>

**Example 2 — Combine all artists into one tag**

```
ALLARTISTS = combine ALBUMARTIST|ARTIST(text= and )|ARTIST
```

Step by step:
- `ALBUMARTIST` → `Whitney Houston`
- `ARTIST(text= and )` appends the literal ` and ` because ARTIST exists → `Whitney Houston and `
- `ARTIST` appends the actual ARTIST value → `Whitney Houston and Lisa Stansfield`

Result: **ALLARTISTS = "Whitney Houston and Lisa Stansfield"**

<br>

**Example 3 — Combine release year and genre into one tag**

```
YEAR_GENRE = combine DATE(exp = ^(\d\d\d\d))|DATE(text= )|GENRE
```

Step by step:
- `DATE(exp = ^(\d\d\d\d))` captures the four-digit year → `1992`
- `DATE(text= )` appends a literal space → `1992 `
- `GENRE` appends the genre value → `1992 Pop`

Result: **YEAR_GENRE = "1992 Pop"**

<br><br>

## Important notes

- **Mappings are processed after the regular tag scan, in the order in which they are listed.** Source tags normally come from the actual tags in the file. A mapped tag can also be used as the source of another mapping, but only if the mapping that creates it is listed before the mapping that uses it.
- **The new tag name must not already be a tag you scan directly** (i.e. not in your `Names of custom tags to scan` list). Otherwise the tag is stored twice: once with the scanned value and once with the mapped value.
- **Case:** Tag names in mapping definitions (the new tag and the source tags) are case-insensitive. CTI converts them to uppercase internally. The mapping types `oneof`, `as` and `combine` must be written in lowercase.
- **No automatic separator in `combine`:** Values are concatenated directly. Always use a `(text=...)` part to insert spaces or other separators between meaningful parts.
- **`(exp = REGEX)` syntax:** Spaces around `=` are optional. If the regex contains no capture group `(...)`, no value is extracted and the part produces no result. In a `combine` mapping only the remaining parts contribute: `DECADE = combine DATE(exp = ^\d\d\d\d)|DATE(text=0)` results in `0`, not `1990`.
- **`(text=STRING)` is conditional:** The fixed string is only appended if the referenced tag exists in the file. If the tag is absent, the entire part is skipped.
- **Multi-value tags:** When a source tag has multiple values (e.g. a track with two featured artists), CTI processes them positionally in `combine` mappings, pairing accumulated values with incoming values by index.
- Leading and trailing spaces in `STRING` are kept (see the `combine` examples with `text= and` ).
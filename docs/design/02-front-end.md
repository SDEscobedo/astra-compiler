# 2. Front end

The front end turns text into a syntax tree and reports every syntax error in one run. It follows the grammar exactly; this part says how.

## 1. Lexer

The lexer reads one line at a time (LF or CRLF, spec 11.2) and produces tokens, each with its line, column and length.

| Token | Rule | Examples |
| --- | --- | --- |
| `word` | a letter, then letters, digits, `_`, and `-` between letters or digits (spec 11.6) | `Venus`, `point_3`, `Earth-Moon`, `gamma-rays` |
| `number` | digits, optional fraction, optional exponent | `3`, `0.5`, `1.5e8` |
| `date` | a number-like token of the form `YYYY-MM-DD`, with optional time, `Z` | `2030-06-01T12:00Z` |
| `resolution` | digits, `x`, digits, with no space | `1920x1080` |
| `string` | text between double quotes on one line | `"venus.png"` |
| `symbol` | `:=`, `{`, `}`, `[`, `]`, `(`, `)`, `,`, `+`, `-`, `*`, `/`, `^`, `=`, `!=`, `<`, `>`, `<=`, `>=` | |
| `end of line` | the line end | |

Rules:

- Spaces and tabs separate tokens and are dropped. A `#` outside a string drops the rest of the line (spec 11.4).
- The lexer keeps each word as written and adds its lower-case form. Keywords are compared in lower case; names and constants keep their case (spec 11.5).
- A word is a **keyword** if its lower-case form is in the keyword list of spec 11.5, otherwise a **name**. Multi-word keywords (`jump to`, `in front of`, `black hole`) are matched by the parser from single words, so the lexer stays simple.
- A date is recognized before a number: four or more digits followed by `-` and two digits. A leading sign on a year is accepted only where a date is expected.
- A lexical error (an unclosed string, a character that starts no token) is reported and the lexer goes on with the next line.

## 2. Parser

A hand-written recursive-descent parser, one function per grammar rule. Hand-written, rather than generated, so that messages can be written for people and so that the parser can recover after an error.

### 2.1 Lines and blocks

The parser is line-oriented. It keeps a small state:

- **outside a block:** a line is the version line (only first), a definition, a `Start` line, or empty;
- **inside a block of type T, with or without statements:** a line is a statement of T, a `Step` line, the `End T` line, or a new `Start` line.

A `Start` line inside a block ends that block if it has no statements (C2); otherwise the block is missing its `End`, which is reported at the block's `Start` line, and the new block begins. An `End` line that names another type is an error.

### 2.2 Statements

The first word, or first two words, of a line choose the rule:

| Block | First words | Rule |
| --- | --- | --- |
| space | an object type, then a name | declaration |
| space | `set`, `orbit … around`, `move`, `gravitate`, `create`, `destroy` | universe action |
| space | a name followed by `:=` | definition |
| space | any other word | declaration of a reference (a constant such as `Venus`) |
| observer | `set` | setting (before the first position or action, C4) or action |
| observer | `in front of`, `behind`, `above`, `below` | position |
| observer | `goto`, `jump to`, `show`, `hide`, `around`, `zoom` | action |
| output | `set` | product setting |
| any | `Step` | starts a step |

`orbit` starts both a declaration (`orbit o1`) and an action (`orbit Io around Jupiter`); the parser looks for `around` on the line to choose.

### 2.3 References

A reference is a run of words that ends before the first connective of the statement it is in (C5): `to`, `of`, `around`, `in`, `on`, `at`, `by`, `for`, `such`, `and`, `or`. Each statement rule passes the parser the connectives it expects next, so `move Io in path_4` stops `Io` at `in`. The parser stores the words; which object they name is decided later (Internal model, section 2), because it depends on declarations anywhere in the script.

`System[ … ]` is parsed as a reference of its own.

### 2.4 Expressions

Expressions follow the grammar's precedence: `or`, `and`, `not`, comparisons, `+ -`, `* /`, `^`, unary `-`. A number followed by a unit word is a quantity; units combine with `/`, `*` and `^` inside the quantity (`9.8 m/s^2`). Function calls are a name followed by `(`.

## 3. The syntax tree

Every node has its kind, its source range and, for words, the text as written. The main kinds:

| Kind | Fields |
| --- | --- |
| `Script` | version, definitions, blocks |
| `SpaceBlock` | attributes, statements, processes, has `End` |
| `ObserverBlock` | frame words, settings, positions, actions, sequence |
| `OutputBlock` | product type, settings |
| `Declaration` | object type, name, owner reference, or a reference alone |
| `UniverseAction` | verb (`set`, `orbit`, `move`, `gravitate`, `create`, `destroy`) and its parts |
| `ObserverSetting`, `Position`, `ObserverAction` | verb and parts |
| `Step` | label, duration, actions |
| `Definition` | name, parameters, value (set, system or expression) |
| `Reference` | words, or a system |
| `Expression` nodes | binary, unary, call, name, quantity |
| `Date`, `Resolution`, `String` | value as written |

The tree keeps comments and blank lines out, but keeps every range, so a later tool (a formatter, an editor) can map back to the text.

## 4. Diagnostics

A diagnostic has a code, a severity (error or warning), a range and a message in plain English, often with a suggestion.

```
venus.astra:4:3 error AS2004: "End space" is missing. The space block that starts on line 1 has statements, so it needs an End line.
```

- Codes: `AS1xxx` lexical, `AS2xxx` syntax, `AS3xxx` resolution and meaning, `AS4xxx` data, `AS5xxx` output stages. Each code has a page in the documentation.
- **Recovery:** after a syntax error the parser skips to the next line, so one run reports every line in error. After a block error it resumes at the next `Start` or `End` line.
- **Constraints checked in the front end:** C2 (`End` markers), C3 (number of blocks), C4 (settings before actions), C8 (space attributes, processes only in a dynamic space), C9 (step numbers increase). The others need resolution and are checked in the model.
- **Near misses:** an unknown word close to a keyword or constant gets a suggestion ("Did you mean `Jupiter`?").

## Open questions

1. Should the front end also offer a formatter (`astra format`), since the tree keeps ranges?

# functional-regex-rust

A Rust regular-expression builder with type-safe construction, typed state transitions, reusable compiled patterns, hierarchical captures, alternatives, and recursive expressions.

Patterns are assembled through a fluent `RegexBuilder`, validated while being finalized, and matched only against the **entire input**. The library does not expose a Rust regex-string syntax. Instead, you compose literals, character classes, groups, alternatives, repetition, nested regexes, and recursive references using Rust types and closures.

## Highlights

- **Typestate builder:** the compiler prevents quantifying before an atom exists and prevents quantifiers from being quantified twice.
- **Full-string matching:** `Regex::full_match` succeeds only when the complete input is consumed.
- **Hierarchical captures:** repeated, named, and unnamed captures retain every occurrence.
- **Typed capture results:** inspect literal captures, nested groups, and alternatives through convenience accessors.
- **Reusable regexes:** compile one pattern and embed it in another without losing nested capture information.
- **Recursive patterns:** define self-references or mutually recursive patterns, including left recursion.
- **Unicode by character:** inputs are converted to `char` values, and ranges/classes operate on characters.
- **Build-time validation:** invalid ranges, quantifiers, duplicate names, empty alternatives, and undefined recursion are reported as `BuildError` values.

## Installation

Clone or add this repository to a Rust project, then run it as a library or add the repository as a local Cargo dependency:

```toml
[dependencies]
functional-regex-rust = { git = "https://github.com/Julex2706/functional-regex-rust.git" }
```

Import the public types and build a pattern:

```rust
use functional_regex_rust::{RegexBuilder, Regex};
``>

## Quick start

```rust
use functional_regex_rust::RegexBuilder;

let identifier = RegexBuilder::new()
    .any_letter()
    .any_word()
    .zero_or_more()
    .build()?;

assert!(identifier.full_match("Rust")?.is_some());
assert!(identifier.full_match("2Rust")?.is_none());
# Ok::<(), functional_regex_rust::BuildError>(())
```

`full_match` returns `Result<Option<Captures>, BuildError>`:

- `Ok(Some(captures))` — the whole input matched.
- `Ok(None)` — the pattern did not consume the whole input.
- `Err(BuildError)` — the compiled pattern has a construction or recursion error.

## Builder flow

The builder is a small typestate machine:

| State | Meaning | Typical methods |
|---|---|---|
| `AppendOnly` | Initial state; append expressions; borders return here | `literal`, `any_digit`, `word_border`, `group`, `capture`, `or` |
| `Quantifiable` | The latest atom is ready for repetition | `optional`, `zero_or_more`, `one_or_more`, `exactly`, `at_least`, `at_most`, `between`, `lazy` |
| `Quantified` | A quantifier was just added | `lazy` |

This is what the typestate API looks like in practice:

```rust
let pattern = RegexBuilder::new()
    .literal("a")
    .exactly(3)
    .lazy()
    .literal("b")
    .build()?;
```

Invalid quantifier or character-range data is nevertheless retained and reported through `build` or `define`, so malformed builder state can be handled instead of panicking.

## Literals and character classes

### Literal text

`literal` appends text exactly as provided:

```rust
let pattern = RegexBuilder::new()
    .literal("hello")
    .literal(" ")
    .literal("world")
    .build()?;

assert!(pattern.full_match("hello world")?.is_some());
```

### Character shortcuts

Available character shortcuts include:

- `any_char`
- `any_digit` / `any_non_digit`
- `any_word` / `any_non_word`
- `any_whitespace` / `any_non_whitespace`
- `any_hex_digit` / `any_non_hex_digit`
- `any_letter`
- `any_lowercase`
- `any_uppercase`
- `range(from, to)`

```rust
let pattern = RegexBuilder::new()
    .any_uppercase()
    .any_digit()
    .one_or_more()
    .build()?;

assert!(pattern.full_match("A12")?.is_some());
```

The word-character set is ASCII-oriented: `A-Z`, `a-z`, `0-9`, and `_`.

Whitespace is matched by the set for space, tab, carriage return, newline, vertical tab, and form feed.

### Custom character sets

Use `any_char_of` for a positive set or `any_except` for a negated set:

```rust
let vowels = RegexBuilder::new()
    .any_char_of(|set| set.literal("aeiouAEIOU"))
    .build()?;

let not_digits = RegexBuilder::new()
    .any_except(|set| set.range('0', '9'))
    .build()?;

assert!(vowels.full_match("A")?.is_some());
assert!(not_digits.full_match("x")?.is_some());
assert!(not_digits.full_match("7")?.is_none());
```

`CharSetBuilder::literal` and `CharSetBuilder::range` can be combined. An invalid range, for example `'z'..'a'`, produces `BuildError::InvalidRange` instead of silently creating a bad set.

### Borders

Borders examine a character-set boundary without consuming input:

```rust
let pattern = RegexBuilder::new()
    .word_border()
    .literal("hello")
    .word_border()
    .build()?;

assert!(pattern.full_match("hello")?.is_some());
```

Use `non_word_border` for the opposite border behavior. `border_of` and `non_border_of` can define custom character classes.

## Repetition

Quantifiers apply only to the most recently added expression.

```rust
let optional = RegexBuilder::new().literal("-").optional().literal("7").build()?;
let many = RegexBuilder::new().any_digit().one_or_more().build()?;
let exact = RegexBuilder::new().any_letter().exactly(3).build()?;
let range = RegexBuilder::new().any_digit().between(2, 4).build()?;
```

Convenience methods:

- `optional()` — zero or one
- `zero_or_more()` — zero or more
- `one_or_more()` — one or more
- `exactly(count)` — exactly `count`
- `at_least(count)` — at least `count`
- `at_most(count)` — at most `count`
- `between(min, max)` — between `min` and `max`
- `quantify(min, max)` — an explicit range

Quantifier matching is greedy by default. Apply `lazy()` immediately after quantifying:

```rust
let pattern = RegexBuilder::new()
    .any_char()
    .one_or_more()
    .lazy()
    .literal("!")
    .build()?;
```

If `min > max`, the regex stores `BuildError::InvalidQuantifier` and returns it from `build` or `define`.

## Captures

Groups and captures are capture scopes. Captures preserve all repeated occurrences and nested capture structure.

### Unnamed groups

```rust
let pattern = RegexBuilder::new()
    .capture("ignored example")
    .literal("")
    .build()?;
```

Use `group` for an unnamed capture:

```rust
let pattern = RegexBuilder::new()
    .group(|inner| inner
        .capture("word", |word| word.any_letter().one_or_more())
        .literal(":")
        .capture("number", |number| number.any_digit().one_or_more()))
    .build()?;

let captures = pattern.full_match("item:42")?.unwrap();
let group = captures.at_index(0).unwrap();
let nested = group[0].expect_group();

assert_eq!(nested.with_name("word").unwrap()[0].matched_text(), "item");
assert_eq!(nested.with_name("number").unwrap()[0].matched_text(), "42");
```

The outer call to `at_index(0)` is the unnamed group. Named captures inside that group are isolated in the group's nested scope.

### Named captures

```rust
let pattern = RegexBuilder::new()
    .capture("year", |b| b.exactly(4).any_digit())
    .literal("-")
    .capture("month", |b| b.exactly(2).any_digit())
    .build()?;

let captures = pattern.full_match("2026-11")?.unwrap();
assert_eq!(captures.with_name("year").unwrap()[0].matched_text(), "2026");
assert_eq!(captures.with_name("month").unwrap()[0].matched_text(), "11");
```

Named and unnamed locations each have an independent namespace. Duplicate names in the same scope return `BuildError::DuplicateName`; names may be reused in separate nested scopes.

### Repeated captures

Every iteration has its own occurrence:

```rust
let pattern = RegexBuilder::new()
    .capture("digit", |b| b.any_digit())
    .zero_or_more()
    .build()?;

let captures = pattern.full_match("123")?.unwrap();
let digits = captures.with_name("digit").unwrap();

assert_eq!(digits.len(), 3);
assert_eq!(digits[0].matched_text(), "1");
assert_eq!(digits[1].matched_text(), "2");
assert_eq!(digits[2].matched_text(), "3");
```

Untaken locations are represented differently from nonexistent locations:

- `at_index(index)` / `with_name(name)` returns `None` if the location does not exist in the scope.
- It returns `Some(&[])` if the location exists but was not taken.
- It returns `Some(&[..])` for matched occurrences.

## Alternatives

### Literal alternatives

`any_of` is a convenience for literal string options:

```rust
let pattern = RegexBuilder::new()
    .any_of(vec!["GET", "POST", "DELETE"])
    .build()?;

let captures = pattern.full_match("POST")?.unwrap();
let branch = captures.at_index(0).unwrap();
assert_eq!(branch[0].taken_branch(), Some(1));
assert_eq!(branch[0].matched_text(), "POST");
```

Branches are zero-based and numbered in insertion order.

### Complex alternatives

Use `or` to give each branch a complete pattern:

```rust
let pattern = RegexBuilder::new()
    .or_named("token", |alternatives| alternatives
        .branch(|b| b.literal("#")
            .capture("hex", |hex| hex.any_hex_digit().one_or_more()))
        .branch(|b| b.literal("word:")
            .capture("word", |word| word.any_word().one_or_more())))
    .build()?;

let captures = pattern.full_match("#abc1")?.unwrap();
let selected = captures.with_name("token").unwrap();
let (branch, nested) = selected[0].expect_alternative();

assert_eq!(branch, 0);
assert_eq!(nested.with_name("hex").unwrap()[0].matched_text(), "abc1");
```

For unnamed alternatives, use `or`; for named alternatives, use `or_named`. The named shorthand is `any_of_named(name, options)`.

Each branch has a separate capture scope. Captures from branches that were not taken do not leak into the winning result.

An alternative with no branches produces `BuildError::EmptyAlternative`.

## Reusing compiled regexes

A compiled `Regex` can be embedded in another pattern:

```rust
let username = RegexBuilder::new()
    .any_letter()
    .any_word()
    .zero_or_more()
    .build()?;

let line = RegexBuilder::new()
    .literal("user=")
    .named_regex("user", &username)
    .literal(";")
    .build()?;

let captures = line.full_match("user=alice;")?.unwrap();
let user = captures.with_name("user").unwrap();
assert_eq!(user[0].matched_text(), "alice");
```

Use `regex(&username)` for an unnamed nested regex or `named_regex(name, &username)` for a named nested regex. The nested regex's captures remain isolated inside the occurrence.

## Recursive regexes

Create a reference with `RegexBuilder::recursive()`, embed it with `recurse` or `named_recurse`, and define it exactly once with `RecursiveRegex::define`.

### Balanced parentheses

```rust
let expr = RegexBuilder::recursive();

let balanced = expr.define(
    RegexBuilder::new()
        .literal("(")
        .recurse(&expr)
        .zero_or_more()
        .literal(")")
)?;

assert!(balanced.full_match("(()())")?.is_some());
assert!(balanced.full_match("(()")?.is_none());
```

In this example, the recursive occurrence is always exposed as a capture group. Repeating it returns one nested group for each matched recursive occurrence.

### Named recursive references

```rust
let expr = RegexBuilder::recursive();

let balanced = expr.define(
    RegexBuilder::new()
        .literal("(")
        .named_recurse("nested", &expr)
        .literal(")")
)?;

let captures = balanced.full_match("(( ))")?;
```

### Left recursion

Recursive evaluation supports left recursion by re-evaluating until no new end positions are found:

```rust
let sum = RegexBuilder::recursive();

let sum_regex = sum.define(
    RegexBuilder::new().or(|alternatives| alternatives
        .branch(|b| b.recurse(&sum).literal("+").any_digit())
        .branch(|b| b.any_digit()))
)?;

assert!(sum_regex.full_match("1+2+3")?.is_some());
assert!(sum_regex.full_match("1+")?.is_none());
```

### Indirect recursion

References may be defined in stages. This can be useful for mutually recursive grammars:

```rust
let even = RegexBuilder::recursive();
let odd = RegexBuilder::recursive();

let odd_regex = odd.define(
    RegexBuilder::new()
        .literal("a")
        .recurse(&even)
)?;

let even_regex = even.define(
    RegexBuilder::new().or(|alternatives| alternatives
        .branch(|b| b.literal(""))
        .branch(|b| b.literal("a").regex(&odd_regex)))
)?;

assert!(even_regex.full_match("aaaa")?.is_some());
assert!(even_regex.full_match("aaa")?.is_none());
```

Building or matching a pattern that depends on an undefined recursive reference returns `BuildError::UndefinedRecursion`.

## Inspecting captures

`Captures` provides two lookup methods:

```rust
pub fn at_index(&self, index: usize) -> Option<&[CaptureOccurrence]>
pub fn with_name(&self, name: impl AsRef<str>) -> Option<&[CaptureOccurrence]>
```

`CaptureOccurrence` provides kind-independent and kind-specific access:

```rust
matched_text()       // text matched by any occurrence
try_group()          // Option<&Captures>
try_literal()        // Option<&str>
try_alternative()    // Option<(usize, &Captures)>
taken_branch()       // Option<usize>
expect_group()       // panics if not a group
expect_literal()     // panics if not literal
expect_alternative() // panics if not alternative
```

The display implementation renders a human-readable capture tree:

```rust
println!("{}", captures);
println!("{:#}", captures); // do not shorten matched text longer than 40 characters
```

A standard `Display` call shortens text longer than 40 characters; alternate formatting (`{:#}`) prints it in full. Indexed locations appear in order, then named locations alphabetically. Untaken locations print as `not taken`.

## Complete use-case examples

### Email-like address parser

```rust
let address = RegexBuilder::new()
    .capture("local", |b| b.any_word().one_or_more())
    .literal("@")
    .capture("domain", |b| b
        .any_word().one_or_more()
        .literal(".")
        .any_letter().between(2, 6))
    .build()?;

let captures = address.full_match("alice@example.com")?.unwrap();
assert_eq!(captures.with_name("local").unwrap()[0].matched_text(), "alice");
assert_eq!(captures.with_name("domain").unwrap()[0].matched_text(), "example.com");
```

This is illustrative: the character-set builder is intentionally broader and simpler than a standards-compliant email parser.

### HTTP method parser

```rust
let request = RegexBuilder::new()
    .capture("method", |b| b
        .any_of_named("method", vec!["GET", "POST", "PUT", "DELETE"]))
    .literal(" ")
    .capture("path", |b| b.literal("/").any_word().zero_or_more())
    .build()?;

let captures = request.full_match("GET /users")?.unwrap();
assert_eq!(captures.with_name("method").unwrap()[0].matched_text(), "GET");
assert_eq!(captures.with_name("path").unwrap()[0].matched_text(), "/users");
```

### Hexadecimal color

```rust
let hex_color = RegexBuilder::new()
    .literal("#")
    .capture("color", |b| b.any_hex_digit().exactly(6))
    .build()?;

let captures = hex_color.full_match("#2F80ED")?.unwrap();
assert_eq!(captures.with_name("color").unwrap()[0].matched_text(), "2F80ED");
```

### Integer or decimal

```rust
let number = RegexBuilder::new()
    .or_named("number", |alternatives| alternatives
        .branch(|b| b
            .capture("integer", |integer| integer.literal("-").optional().any_digit().one_or_more()))
        .branch(|b| b
            .capture("integer", |integer| integer.literal("-").optional().any_digit().one_or_more())
            .literal(".")
            .capture("fraction", |fraction| fraction.any_digit().one_or_more())))
    .build()?;

assert!(number.full_match("42")?.is_some());
assert!(number.full_match("-3.14")?.is_some());
```

## Build errors

`BuildError` implements `Display` and `std::error::Error`.

| Variant | Cause |
|---|---|
| `DuplicateName(name)` | The same capture, alternative, or regex name is declared more than once in a scope |
| `InvalidQuantifier { min, max }` | A quantifier has `min > max` |
| `InvalidRange { from, to }` | A character range starts after it ends |
| `EmptyAlternative` | `or`, `or_named`, or the `any_of` helpers receive no branches |
| `UndefinedRecursion` | A recursive reference is used before it is defined |

The builder records the first construction error and returns it from `build` or `define`; scope compilation then assigns capture indexes and validates names.

## Architecture

The source is organized around the regex lifecycle:

- `builder` — typestate construction API, atoms, character sets, groups, alternatives, quantifiers, and shortcuts
- `built` — compiled regexes and capture-scope layouts
- `captures` — public capture and occurrence types plus display formatting
- `matching` — full-match execution, recursive matching records, and capture-result conversion
- `recursion` — recursive references, definitions, left-recursion memoization, and cycle detection
- `pattern` — internal pattern tree and capture-slot representation
- `error` — public build and validation errors

The public exports are:

- `RegexBuilder`
- `Regex`
- `Captures`
- `CaptureOccurrence`
- `RecursiveRegex`
- `BuildError`
- `AppendOnly`, `Quantifiable`, `Quantified`, and `BuilderState`
- `AlternativesBuilder`
- `CharSetBuilder`

## Limitations

- Matching is whole-input only; there is no public substring/search API.
- The character set is character-based, not byte-based.
- The word shortcut is ASCII: letters, digits, and `_`.
- Whitespace is a fixed set rather than locale or Unicode whitespace classification.
- The main public API is a functional builder, not a parser for regex syntax strings.
- Recursive matching depends on a write-once shared definition and supports only definitions that are finished through `RecursiveRegex::define`.

## Testing

Run the project test suite with:

```bash
cargo test
```

The recursive test module covers balanced parentheses, left recursion, indirect recursion, and undefined references.

## License

MIT. See [LICENSE](LICENSE).

---

**README written by GitHub Copilot (@copilot).**

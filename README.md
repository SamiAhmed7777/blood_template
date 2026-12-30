# blood_template

A small mustache-shaped template engine for Blood: HTML-escaped interpolation, raw
interpolation, sections (lists, maps, truthy scalars), comments, and dotted-free
scope resolution from the innermost pushed scope outward.

Pre-alpha, unaudited. Built and tested against Blood toolchain 0.0.27 (#b574eb11).

## Install

```sh
blood pkg add github:SamiAhmed7777/blood_template@v0.1.0
```

```blood
import blood_template

let vars = Map.new<str, blood_template.Value>()
vars.insert("name", blood_template.Value.Str("World"))
let out = blood_template.render("Hello, {{name}}!", vars)?
```

## Syntax

```
{{name}}                  interpolate, HTML-escaped
{{& name}} / {{{name}}}   interpolate, raw (no escaping)
{{#name}}...{{/name}}     section
{{.}}                     current item (innermost pushed scope)
{{! comment }}            dropped
```

- A **list** section repeats its body once per element with `{{.}}` bound to the element.
- A **map** section pushes the map as a new scope, so `{{field}}` resolves against it.
- A **truthy scalar** (non-zero number, `true`, non-empty string) renders the body once
  with `{{.}}` bound to the value; falsy values (`false`, `0`, `""`, empty list/map)
  skip the body.
- Names resolve from the innermost pushed scope outward, then the root map.
- Value rendering: `Str` as-is, `Bool` as `"true"`/`"false"`, `Num` via Show (whole
  numbers print as `42.0`). Interpolating a `List` or `Map` directly fails `Malformed`;
  use a section instead.

## API

| Item | Signature | Notes |
|---|---|---|
| `render` | `render(tpl: str, vars: Map<str, Value>) -> str fails { Error }` | Parses and renders one template. |
| `escape_html` | `escape_html(s: str) -> str` | Escapes `& < > " '`; used for every escaped interpolation. |
| `Value` | `Str(str)`, `Num(f64)`, `Bool(bool)`, `List(Vec<Value>)`, `Map(Map<str, Value>)` | Template data model. |
| `Error` | `UnknownVar { name }`, `Malformed { at }`, `UnclosedSection { name }` | There are no silent-missing variables: an unknown name fails. |

## Testing

```sh
blood check && blood lint && blood test
```

17 tests covering interpolation, escaping, raw toggles, truthy/falsy sections, nested
list/map scopes, comments, `{{.}}`, and every error variant.

## What it does not do yet

- No dotted paths (`{{user.name}}`), no parent-scope escape (`{{../x}}`), no partials or
  template includes, no lambdas/blocks, and no inheritance.
- No whitespace control (`{{~ ~}}`), no standalone-line trimming; the output keeps every
  literal byte between tags.
- `{{! comment }}` is dropped only when it is a well-formed tag; there is no multi-line
  comment form and no `{{!-- --}}` variant.
- No filters/pipes, no formatting directives, no i18n, and no way to distinguish a
  missing key from a present falsy value (both are `UnknownVar` only if absent — a
  present falsy value simply renders/skips as described).
- Sections are not re-entrant across recursive data: `Value` is a tree, and a value
  cannot reference itself, so recursive templates are not expressible.
- Only `str` templates are supported — no file loading, no streaming renderer, and the
  whole token/AST is built in memory on every `render` call (no compiled-template cache).

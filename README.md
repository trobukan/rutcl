# rutcl

[![Language](https://img.shields.io/github/languages/top/trobukan/rutcl?style=flat-square&color=7985D2)](https://vlang.io/)
[![License](https://img.shields.io/github/license/trobukan/rutcl?style=flat-square&color=7985D2)](LICENSE)

Validate, format and mask Chilean tax identifiers (*Rol Único Tributario*, or
RUT) in [V](https://vlang.io/). The library uses only the V standard library
and works offline.

## Installation

```sh
v install --git https://github.com/trobukan/rutcl
```

## Quick start

Save this example as `demo.v` outside the library directory and run `v run demo.v`.

```v
import rutcl

fn main() {
	println(rutcl.is_valid('12.345.678-5'))
	println(rutcl.is_valid('12.345.678-4'))

	r := rutcl.parse('123456785') or { panic(err) }
	println(r.format())
	println(r.format(dots: false))
	println(r.mask())
}
```

![Example output: true, false, 12.345.678-5, 12345678-5 and **.***.678-5](docs/demo.png)

## How validation works

A RUT consists of a number and a check digit (*dígito verificador*, or DV).
`parse` accepts `12.345.678-5`, `12345678-5` and `123456785`. It ignores
spaces, dots and hyphens, strips leading zeros from the number and treats
`k` and `K` as the same check digit.

The number must be between 1 and 99,999,999. The library calculates the
expected DV using modulo 11 and compares it with the supplied character.
`parse` returns `InvalidFormatError` for malformed input and `InvalidDvError`
for a mismatched check digit.

## API

| Call | Result |
|---|---|
| `rutcl.is_valid(input)` | Returns a boolean for a quick validation check. |
| `rutcl.parse(input)` | Returns a `Rut` with `number` and `dv`, or an error. |
| `rutcl.clean(input)` | Keeps digits and `K`, normalizing lowercase `k`. Skips validation. |
| `rutcl.from_number(n)` | Builds a `Rut` from a number in the supported range, or returns an error. |
| `rutcl.calculate_dv(n)` | Returns the check digit as an ASCII byte (`0`–`9` or `K`). |
| `rutcl.format(input, dots: false)` | Validates and formats a string, or returns an error. |
| `r.format(dots: false, hyphen: false)` | Formats a parsed `Rut` without separators. Both options default to `true`. |
| `r.mask()` | Keeps the last three digits of the number and the DV visible. |
| `r.is_company()` | Checks whether the number is at least 50,000,000. |
| `rutcl.random()` / `rutcl.random_company()` | Generates test values in the ranges 1,000,000–49,999,999 and 50,000,000–99,999,999 respectively. |

## Limits and privacy

- A correct DV does not establish that a RUT was issued or belongs to a particular person. `is_company()` is a numeric heuristic.
- Validate the original input. Calling `clean` first can discard characters that `parse` would reject.
- Masking still exposes part of the identifier. Numbers with three digits or fewer remain fully visible.
- Generated values can coincide with real identifiers. Use them only as test data.

## Development

```sh
git clone https://github.com/trobukan/rutcl.git
cd rutcl
v test .
```

## License

[MIT](LICENSE) © 2026 trobukan


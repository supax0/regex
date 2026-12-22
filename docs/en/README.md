<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# regex

**Regular expressions with guaranteed linear time**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Searches, splits and replaces text by pattern. Matching never backtracks, so no pattern or input can make a search take exponential time.

## Features

- Search, full match, all matches, replacement and splitting
- Numbered and named groups
- Greedy, lazy and counted repetition
- Works on Unicode text: `\d` and `\w` match Arabic digits and letters
- Flags for case, lines and dot
- Errors in a pattern report their kind and position

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add regex
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `regex.pattern` | `تعبيرات_نمطية.نمط` | Compiling and matching patterns |

## Notes

- Backreferences and look-around are not supported; they cannot be matched in linear time.
- Unicode property classes such as `\p{L}` are not supported.

## License

[MIT](../../LICENSE)

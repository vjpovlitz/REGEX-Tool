# REGEX Expression Generator (.NET)

A web-based tool for generating .NET-compatible regular expressions with an interactive interface.

## Features

- **Visual text selection and pattern creation** - Select text or set bounds with right-click
- **Multiple capture types** including:
  - Literal text, Email, Phone, Number, Date, URL, IP Address
  - Word Boundary (\b) and Non-Word Boundary (\B)
  - Start/End of String (^, $) and Start/End of Line
  - **Lookahead patterns**: Positive (?=...) and Negative (?!...)
  - **Lookbehind patterns**: Positive (?<=...) and Negative (?<!...)
  - Custom .NET regex patterns
- **Live preview** of regex matches with highlighting
- **Export and copy functionality** for generated regex
- **Enhanced interactive regex keyboard** with:
  - Character classes (\w, \W, \d, \D, \s, \S)
  - Anchors and boundaries (\b, \B, ^, $)
  - Lookahead and lookbehind shortcuts
  - Quantifiers and grouping operators
- **Quick Reference Guide** with comprehensive regex pattern documentation
- **Context menu** for text selection
- **Modern UI** with responsive design

## Usage

Simply visit the deployed website to:
1. Enter your sample text
2. Select text or set bounds using right-click
3. Add captures with predefined or custom patterns
4. View live preview of matches
5. Export or copy your generated regex

## Examples

### Using Lookahead
**Positive Lookahead** - Match "hello" only if followed by "world":
- Capture type: Positive Lookahead (?=...)
- Capture text: "world"
- Combined with another capture for "hello"

**Negative Lookahead** - Match "hello" only if NOT followed by "world":
- Capture type: Negative Lookahead (?!...)
- Capture text: "world"

### Using Lookbehind
**Positive Lookbehind** - Match "world" only if preceded by "hello":
- Capture type: Positive Lookbehind (?<=...)
- Capture text: "hello"

**Negative Lookbehind** - Match "world" only if NOT preceded by "hello":
- Capture type: Negative Lookbehind (?<!...)
- Capture text: "hello"

### Using Anchors
**Word Boundaries** - Match whole words only:
- Capture type: Word Boundary (\b)
- Useful for matching "cat" but not "cat" in "category"

**Start/End of String** - Match at specific positions:
- Start of String (^) - Match only at the beginning
- End of String ($) - Match only at the end

## Development

This project uses vanilla JavaScript, HTML, and CSS with no external dependencies.

## License

MIT License
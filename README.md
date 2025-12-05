# SHACL 1.2 Rules Language Support

> Language support for SHACL Rules Language (SRL) in Visual Studio Code

A Visual Studio Code extension that provides comprehensive language support for the SHACL 1.2 Rules Language, including syntax highlighting, intelligent bracket matching, and smart indentation for writing SHACL rules.

## Overview

The SHACL Rules Language (SRL) is part of the SHACL 1.2 specification that enables expressing rules for inferencing and data transformations in RDF graphs. This extension brings full language support to VS Code, making it easier to write and maintain SHACL rule files.

The extension supports all three rule syntaxes defined in the SHACL 1.2 specification:

- **RULE/WHERE syntax**: `RULE ... WHERE { ... }`
- **IF/THEN syntax**: `IF { ... } THEN { ... }`
- **Prolog-style syntax**: `... :- ...`

## Features

### Syntax Highlighting

Full syntax highlighting for SHACL Rules Language including:

- **Keywords**: `RULE`, `WHERE`, `IF`, `THEN`, `FILTER`, `BIND`, `NOT`, etc.
- **Built-in functions**: String, numeric, datetime, hash, and RDF functions
- **RDF-star support**: `isTRIPLE`, `TRIPLE`, `SUBJECT`, `PREDICATE`, `OBJECT`
- **Variables**: `?var` and `$var` notation
- **IRIs and prefixed names**: Full URI and namespace support
- **Literals**: Strings (including triple-quoted), numbers, booleans, and language tags
- **Operators**: Logical, comparison, and arithmetic operators

### Intelligent Bracket Matching

Advanced bracket pair support for SHACL-specific constructs:

- Standard brackets: `{ }`, `[ ]`, `( )`
- **RDF-star reified triples**: `<< >>`
- **RDF-star triple terms**: `<<( )>>`
- **SHACL 1.2 annotations**: `{| |}`

Auto-closing and surrounding pairs work seamlessly with all bracket types, including multi-character pairs.

### Smart Indentation

Context-aware indentation rules:

- Auto-indent after `WHERE` and `THEN` keywords
- Auto-indent after opening braces `{`
- Auto-dedent on closing braces `}`
- Proper indentation for nested rule blocks

### Comment Support

Line comment support with continuation:

- Use `#` for line comments
- Pressing Enter after a comment automatically continues with `#` on the next line
- Region folding with `#region` and `#endregion` markers

### Language Tags with Direction

Full support for language tags with text direction (SHACL 1.2 feature):

```srl
"Hello"@en--ltr
"مرحبا"@ar--rtl
```

## Installation

### From VSIX (Local Installation)

1. Download or build the `.vsix` file
2. Open VS Code
3. Go to Extensions view (Ctrl+Shift+X)
4. Click the "..." menu → "Install from VSIX..."
5. Select the downloaded `.vsix` file

### Building from Source

```bash
# Install dependencies
npm install -g @vscode/vsce

# Package the extension
vsce package

# Install the generated .vsix file
code --install-extension srl-language-0.0.1.vsix
```

## Usage

Simply create or open a file with the `.srl` extension, and the extension will automatically activate, providing syntax highlighting and language features.

### Example SHACL Rule

```sparql
PREFIX ex: <http://example.org/>
PREFIX sh: <http://www.w3.org/ns/shacl#>

RULE ex:InferParentFromChild
WHERE {
  ?child ex:hasParent ?parent .
}
THEN {
  ?parent ex:hasChild ?child .
}
```

### RDF-star Support

```sparql
# Reified triples
<< :john :knows :jane >> :certainty 0.9 .

# Triple terms
<<( :john :knows :jane )>> ex:source :wikipedia .

# Annotations
:john :knows :jane {| :since 2020 |} .
```

## Supported Language Features

| Feature | Supported |
|---------|-----------|
| Syntax highlighting | ✅ |
| Bracket matching | ✅ |
| Auto-closing pairs | ✅ |
| Smart indentation | ✅ |
| Comment toggling | ✅ |
| Code folding | ✅ |
| RDF-star syntax | ✅ |
| SHACL 1.2 annotations | ✅ |

## File Naming

Files with the `.srl` extension are automatically recognized as SHACL Rules Language files.

## Contributing

Contributions are welcome! The extension source code includes:

- `language-configuration.json` - Language configuration (brackets, indentation, comments)
- `syntaxes/srl.tmLanguage.json` - TextMate grammar for syntax highlighting
- `package.json` - Extension manifest

## Development

To test changes during development:

1. Open this project in VS Code
2. Press F5 to launch an Extension Development Host
3. Open or create an `.srl` file to test the extension

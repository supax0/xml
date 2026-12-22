<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# xml

**Read XML as events or as a tree**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Two ways to read XML 1.0: one event at a time, without building a tree, or as a tree that can be searched and written back.

## Features

- Well-formedness is checked, with the kind and position of each error
- Elements, attributes, text, CDATA, comments and processing instructions
- Search by name, attribute access and collected text
- Safe with untrusted documents: entities declared in the document are never expanded or fetched

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add xml
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `xml.reader` | `إكس_إم_إل.قارئ` | Reading as events |
| `xml.document` | `إكس_إم_إل.وثيقة` | The tree, its queries and writing |

## Notes

- Documents are not validated against a schema or a document type.
- Namespace prefixes remain part of the name.

## License

[MIT](../../LICENSE)

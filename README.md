# TSZig for Zed

Zed editor extension for TSZig development.

## ⚠️ Status: Planned

This extension is currently in planning phase. See the [roadmap](https://github.com/TSZig/tszig/blob/main/ROADMAP.md) for details.

## Planned Features

- **Tree-sitter Grammar**: Syntax highlighting via tree-sitter
- **Language Server Integration**: LSP support for TSZig
- **Inline Transpilation**: View Zig output in split view
- **Error Diagnostics**: Real-time error highlighting
- **Code Actions**: Quick fixes and refactoring

## Installation (Future)

```bash
# Via Zed extension manager
zed extensions install tszig
```

## Features Preview

### Syntax Highlighting

TSZig files will be recognized and highlighted with full support for:
- TypeScript syntax
- TSZig-specific annotations (`@defer`)
- C-style extensions (`printf()`)

### Language Server

When available, the extension will provide:
- Auto-completion
- Go to definition
- Find references
- Hover documentation
- Error diagnostics

### Split View

View your TypeScript code alongside the generated Zig output in real-time.

## Requirements

- Zed editor (latest version)
- TSZig CLI installed

## Contributing

This extension is not yet available. If you'd like to contribute to its development, please see:
- [Contributing Guidelines](https://github.com/TSZig/.github/blob/main/CONTRIBUTING.md)
- [TSZig Main Repository](https://github.com/TSZig/tszig)

## License

MIT License - see [LICENSE](LICENSE) for details.

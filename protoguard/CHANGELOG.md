# Change Log

## [0.1.0] - 2026-12-30

- Initial release of **ProtoGuard** for VS Code, Cursor, Windsurf, and Open VSX compatible editors.
- Pure-TypeScript zero-`protoc` `.proto` (`proto3`, `proto2`, `edition 2023`) AST parser, semantic linter, formatter, DocumentSymbol outline, and cross-file Go-to-Definition.
- Git wire-level Breaking-Change Guard (`HEAD` vs `Working Tree` and `HEAD~1` vs `HEAD`) with Pull Request Markdown contract summary export.
- Raw Hex & Base64 Protobuf binary wire decoder (schema-less recursive + `.proto` message schema mapping).
- Native Node HTTP/2 Unary gRPC client & TypeScript SDK interface generator.

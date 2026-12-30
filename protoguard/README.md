# ProtoGuard — Protobuf (`.proto`) Linter, Git Breaking-Change Guard, Wire Decoder & gRPC Studio

**Zero `protoc` installation required.** Open any `.proto` file in VS Code, Cursor, or Windsurf and get instant semantic linting, outline navigation, **wire-level Git breaking-change protection**, a **raw Hex/Base64 binary packet decoder**, and a **built-in HTTP/2 gRPC Unary test client**.

![ProtoGuard Git Breaking-Change Guard](./media/hero-breaking.png)

---

## Why Backend & Game Server Engineers Use ProtoGuard

- **Zero-`protoc` Real-Time Semantic Linter & Formatter (100% Free Forever)**: Never get spammed by *"protoc executable not found"* popups again. ProtoGuard's pure-TypeScript AST engine highlights `proto3`, `proto2`, and `edition 2023`, formats with `Shift+Alt+F`, provides `F12` Go-to-Definition across imported `.proto` files, and catches **duplicate field numbers (`= 1;`)**, **reserved tag collisions**, and **invalid non-zero `proto3` enums** as you type.
- **Git Wire-Level Breaking-Change Guard**: Click the shield icon on any modified `.proto` file in Git Source Control. Instantly catches production-crashing mistakes before `git push`:
  - Wire-incompatible type mutations (`int64` → `string` on the same tag `#2`)
  - Field tag renumbering (`user_id = 2` → `user_id = 5`)
  - Deleting fields without adding `reserved <tag>;`
  - Broken gRPC service/method request, response, or streaming signatures
  - One-click **GitHub / GitLab Pull Request Markdown Contract Report**
- **Raw Hex / Base64 Protobuf Binary Wire Decoder**: Paste raw hexadecimal (`0a 0b 4f 52 44 ...`) or Base64 bytes captured from logs, Kafka, Redis, or Wireshark. Decodes `VARINT` (`uint64`, `int64`, ZigZag `sint64`), `LEN` (UTF-8 strings & recursive nested sub-messages), `I64`/`double`, and `I32`/`float` — either **schema-less** or **mapped live against your `.proto` messages**.
- **Built-in HTTP/2 Unary gRPC Client & TypeScript SDK Codegen**: Auto-generates sample request JSON from your `service` definitions, frames real 5-byte gRPC binary payloads over native HTTP/2 (`application/grpc+proto`), decodes response frames + `grpc-status` trailers, and generates clean `export interface` TypeScript definitions.

![ProtoGuard Binary Wire Decoder](./media/hero-wire.png)

---

## Free vs. ProtoGuard Pro

| Capability | Free Community | ProtoGuard Pro |
| :--- | :--- | :--- |
| `.proto` syntax highlighting, Outline tree, `F12` Go-to-Definition & Formatter | **Unlimited Free** | **Unlimited** |
| Zero-`protoc` real-time AST diagnostics (duplicate tags, reserved collisions) | **Unlimited Free** | **Unlimited** |
| Git Wire-Level Breaking-Change Guard & Two-File `.proto` Diff | **3 Full Runs Included** | **Unlimited** |
| Raw Hex / Base64 Binary Wire Decoder (Schema-less & Schema-Mapped) | Up to 6 Wire Tags | **Unlimited Deep Packets** |
| Native HTTP/2 Unary gRPC Test Client & TypeScript Contract Codegen | Trial Included | **Unlimited** |

---

## 100% Local Execution & Privacy

- All `.proto` parsing, Git contract comparison, binary wire decoding, and local gRPC requests execute 100% locally on your machine. Your schemas and payloads never leave your computer.
- Anonymous feature counters strictly respect VS Code's `telemetry.telemetryLevel` and `protoguard.telemetryEnabled`.

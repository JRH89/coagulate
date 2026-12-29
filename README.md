# coagulate

**Zod-Style Composable Runtime JSON Schema Validation & JSON Schema 2020-12 Generator + CLI + MCP Server** (*Zod for [Blood](https://github.com/anomalyco/blood)*) — written in pure, dependency-free Blood (`std` only, `535 KB` native binary, 0 external deps, 0 lint findings, 5/5 tests passing).

[![CI](https://github.com/JRH89/coagulate/actions/workflows/ci.yml/badge.svg)](https://github.com/JRH89/coagulate/actions/workflows/ci.yml)
[![Release](https://github.com/JRH89/coagulate/actions/workflows/release.yml/badge.svg)](https://github.com/JRH89/coagulate/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-dc2626.svg)](LICENSE)

🌐 **Live Site:** https://jrh89.github.io/coagulate/ · 📄 **Generated Schemas:** [`package.schema.json`](./docs/schemas/package.schema.json) · [`user.schema.json`](./docs/schemas/user.schema.json)

## Demo

<div align="center">
  <img src="docs/assets/coagulate-preview.gif" alt="coagulate Demo" width="840">
  <br>
  <sub>Full 1080p launch video with audio: <a href="docs/assets/coagulate-demo.mp4"><code>docs/assets/coagulate-demo.mp4</code></a> · Interactive site: <a href="https://jrh89.github.io/coagulate/">jrh89.github.io/coagulate</a> · Generated JSON Schema: <a href="./docs/schemas/package.schema.json"><code>docs/schemas/package.schema.json</code></a></sub>
</div>

## Features

- **All-Issues-In-One-Pass:** Collects every violation (`required`, `invalid_type`, `too_small`, `too_big`, `invalid_prefix`, `invalid_suffix`, `invalid_enum`, `invalid_format`, `unknown_field`) in a single pass with exact JSONPath locations (`$.author.email`, `$.extra_key`).
- **Nested Objects & Strict Mode:** Compose recursive `FieldRule { kind: .Object, nested: [...] }` definitions and toggle `strict: true` to reject unknown keys at any depth.
- **6 Zero-Regex Format Validators:** Pure-Blood deterministic byte validators for `email`, `url`, `uuid`, `date` (ISO-8601 `YYYY-MM-DD`), `slug`, and `semver` — plus string lengths, numeric/int bounds, prefixes, suffixes, and enums.
- **JSON Schema 2020-12 Generator:** Compile the exact same Blood `Schema` to a standards-compliant `$schema: "https://json-schema.org/draft/2020-12/schema"` document for OpenAPI 3.1 (`aorta`), IDE autocomplete, and MCP `inputSchema`.
- **Built-in MCP Server (`coagulate mcp`):** Exposes `coagulate_validate`, `coagulate_json_schema`, and `coagulate_check_format` over JSON-RPC 2.0 stdio for coding agents.
- **Zero Dependencies:** Pure Blood `v0.0.25+` using only `std` in a `535 KB` native binary.

## Quick Install

### Blood Library Dependency

```sh
blood pkg add github:JRH89/coagulate@v1.0.0
```

### Standalone CLI via `bloodbank`

```sh
bloodbank install coagulate
```

### Prebuilt Binary (`install.sh` — Linux x86_64 / Linux arm64 / macOS arm64)

```sh
curl -fsSL https://raw.githubusercontent.com/JRH89/coagulate/main/install.sh | sh
```

### Build from Source

```sh
git clone https://github.com/JRH89/coagulate.git
cd coagulate
blood test && blood check && blood lint && blood build -o coagulate
```

## Blood Library Usage

```blood
let schema = coagulate.Schema {
    title: "BloodPackage"
    description: "Validated Blood package entry"
    strict: true
    fields: [
        coagulate.FieldRule { name: "name", kind: .String, format: .Slug, has_min_len: true, min_len: 2, has_max_len: true, max_len: 48 }
        coagulate.FieldRule { name: "version", kind: .String, format: .Semver }
        coagulate.FieldRule { name: "repo_url", kind: .String, format: .Url, prefix: "https://github.com/" }
        coagulate.FieldRule { name: "category", kind: .Enum, enum_values: ["Libraries", "Developer Tools", "Command Line", "Media", "Games"] }
        coagulate.FieldRule {
            name: "author"
            kind: .Object
            nested: [
                coagulate.FieldRule { name: "handle", kind: .String, has_min_len: true, min_len: 2, has_max_len: true, max_len: 39 }
                coagulate.FieldRule { name: "email", kind: .String, format: .Email }
            ]
        }
    ]
}

let rep = coagulate.validate_json(schema, untrusted_json)
if !rep.valid {
    for iss in rep.issues {
        std.sys.Stdio.eprintln("${iss.path} [${iss.code}]: ${iss.message}")
    }
}

// Export JSON Schema 2020-12 from the exact same definition:
let schema_json = coagulate.to_json_schema(schema)
```

## Pairing with `aorta`

Validate incoming HTTP request bodies inside [`aorta`](https://github.com/JRH89/aorta) handlers and return structured `422 Unprocessable Entity` responses:

```blood
fn signup_handler(req: aorta.Request) -> aorta.Response {
    let rep = coagulate.validate_json(coagulate.user_signup_schema(), req.body)
    if !rep.valid {
        return aorta.json_response(422, std.json.encode(rep))
    }
    aorta.json_response(201, "{\"created\":true}")
}
```

## CLI Reference

| Command | Aliases | Description |
|---|---|---|
| `coagulate check <package\|user> <JSON\|FILE> [--json]` | `validate` | Validate a JSON string or file against a schema (exit `0` if valid, `1` if invalid). |
| `coagulate schema <package\|user> [-o schema.json]` | — | Emit a JSON Schema 2020-12 document to stdout or a file. |
| `coagulate format <FORMAT> <VALUE>` | `fmt` | Test a string against `email`, `url`, `uuid`, `date`, `slug`, or `semver`. |
| `coagulate mcp` | — | Start the JSON-RPC 2.0 stdio MCP server for coding agents. |

### Examples

```sh
# Validate a JSON payload (human-readable report)
coagulate check package '{"name":"coagulate","version":"1.0.0","repo_url":"https://github.com/JRH89/coagulate","category":"Libraries","author":{"handle":"JRH89","email":"jared@blood.dev"}}'

# Validate a file in CI with structured JSON output
coagulate check user signup.json --json

# Export JSON Schema 2020-12 documents
coagulate schema package -o docs/schemas/package.schema.json
coagulate schema user -o docs/schemas/user.schema.json

# Test built-in zero-regex format validators
coagulate format email jared@blood.dev
coagulate format uuid 550e8400-e29b-41d4-a716-446655440000
coagulate format semver 1.0.0
```

## MCP Configuration

Add `coagulate` to your MCP client (Claude Code, Cursor, Antigravity, etc.):

```json
{
  "mcpServers": {
    "coagulate": {
      "command": "coagulate",
      "args": ["mcp"]
    }
  }
}
```

### Exposed MCP Tools

| Tool | Description |
|---|---|
| `coagulate_validate` | Validate a JSON payload against a built-in schema (`package` or `user`) and return all field-level issues. |
| `coagulate_json_schema` | Export a JSON Schema 2020-12 document for a preset schema (`package` or `user`). |
| `coagulate_check_format` | Check a string against a built-in format validator (`email`, `url`, `uuid`, `date`, `slug`, `semver`). |

## Architecture

| File | Purpose |
|---|---|
| `types.blood` | `FieldType`, `StringFormat`, `FieldRule`, `Schema`, `ValidationIssue`, `ValidationReport`, `CoagulateError` |
| `validators.blood` | Zero-regex pure-Blood format validators (`email`, `url`, `uuid`, `iso_date`, `slug`, `semver`) |
| `engine.blood` | One-pass recursive JSON validator (`validate_json`) & JSON Schema 2020-12 compiler (`to_json_schema`) |
| `presets.blood` | Built-in `BloodPackage` (`package`) and `UserSignup` (`user`) schemas |
| `mcp.blood` | JSON-RPC 2.0 stdio MCP server (`coagulate_validate`, `coagulate_json_schema`, `coagulate_check_format`) |
| `main.blood` | CLI (`check`, `schema`, `format`, `mcp`, `--help`, `--version`) |
| `coagulate_tests.blood` | Unit & integration test suite (5/5 passing) |

## Blood DevTools Suite

Coagulate is part of a pure-Blood, zero-dependency developer tooling suite:

| Tool | Purpose | Links |
|---|---|---|
| **[plasma](https://jrh89.github.io/plasma/)** | Pure-Blood UI component kit & design system (`shadcn/ui` for Blood) | [GitHub](https://github.com/JRH89/plasma) · [Landing Page](https://jrh89.github.io/plasma/) |
| **[coagulate](https://jrh89.github.io/coagulate/)** | Zod-style runtime JSON schema validation & JSON Schema 2020-12 generator *(this repo)* | [GitHub](https://github.com/JRH89/coagulate) · [Landing Page](https://jrh89.github.io/coagulate/) · [Live Schema](./docs/schemas/package.schema.json) |
| **[aorta](https://jrh89.github.io/aorta/)** | Pure-Blood HTTP router, middleware pipeline & OpenAPI 3.1 framework | [GitHub](https://github.com/JRH89/aorta) · [Landing Page](https://jrh89.github.io/aorta/) · [Live `/docs`](https://jrh89.github.io/aorta/demo/) |
| **[ekg](https://jrh89.github.io/ekg/)** | Pure-Blood SVG & terminal charting library + CLI + MCP server | [GitHub](https://github.com/JRH89/ekg) · [Landing Page](https://jrh89.github.io/ekg/) |
| **[bloodbank](https://jrh89.github.io/bloodbank/)** | Zero-recipe CLI tool installer & manager (`cargo install` for Blood) | [GitHub](https://github.com/JRH89/bloodbank) · [Landing Page](https://jrh89.github.io/bloodbank/) |
| **[lancet](https://jrh89.github.io/lancet/)** | Incremental mutation testing, interactive TUI & MCP server | [GitHub](https://github.com/JRH89/lancet) · [Landing Page](https://jrh89.github.io/lancet/) · [blood.so](https://blood.so/project/jrh89--lancet/) |
| **[vein](https://jrh89.github.io/vein/)** | Semantic Git diff, typed `needs`/`fails` effect-drift auditor & MCP server | [GitHub](https://github.com/JRH89/vein) · [Landing Page](https://jrh89.github.io/vein/) · [blood.so](https://blood.so/project/jrh89--vein/) |
| **[serum](https://jrh89.github.io/serum/)** | Effect-aware static API docs, `llms.txt` exporter & MCP server | [GitHub](https://github.com/JRH89/serum) · [Landing Page](https://jrh89.github.io/serum/) · [blood.so](https://blood.so/project/jrh89--serum/) |

## License

MIT — Copyright (c) 2026 Jared Hooker.

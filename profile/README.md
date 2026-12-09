# no3ma

The exoskeleton for product people building with agents.

Agents already do a great deal of execution well; the harder part is keeping direction, architecture, and product judgment yours as autonomous runs grow. no3ma puts plain, git-owned files beside your code so any agent you already use can read and update the same record — paired with calm views where you drill in only where it matters.

[no3ma.com](https://no3ma.com) · [docs.no3ma.com](https://docs.no3ma.com)

## Open source

### [`artifacts`](https://github.com/no3ma-platform/artifacts)

Structured storage for living human-and-agent knowledge — typed, versioned, cross-linked records with lazy migration, search, branching, a built-in stdio MCP server, and replaceable backends (Git-friendly files, SQLite + FTS5, and a Web Fetch HTTP API for Cloudflare Durable Objects).

```bash
cargo install artifacts
```

- **Rust crate & CLI:** [`crates.io/crates/artifacts`](https://crates.io/crates/artifacts) · [`docs.rs/artifacts`](https://docs.rs/artifacts)
- **TypeScript runtime (`@no3ma/artifacts`):** zero runtime dependencies, ESM subpath exports for Cloudflare Workers, Node, Deno, and Bun (npm package publishing soon; source in [`ts/`](https://github.com/no3ma-platform/artifacts/tree/main/ts))
- **License:** Dual-licensed under `MIT OR Apache-2.0`

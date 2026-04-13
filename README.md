# Repolex Knowledge Graph of onehealth/grunt-open

RDF knowledge graph data for [onehealth/grunt-open](https://github.com/onehealth/grunt-open), parsed by [repolex](https://repolex.ai).

> **Note**: This data is experimental and subject to change without notice.

## How to use this data

The easiest way to get started is to install the [lexq](https://github.com/repolex-ai/lexq) query tool using [uv](https://docs.astral.sh/uv/getting-started/installation/).

If you have uv installed, just copy/paste this into your terminal:

```bash
uv tool install git+https://github.com/repolex-ai/lexq
```

This installs lexq onto your system, in your user context. Verify the install:

```bash
lexq --help
```

**lexq is designed to be used primarily by LLMs in a terminal.** Start up your favorite LLM and ask it to use the lexq tool. It's that easy!

To load this repo's data:

```bash
lexq download onehealth/grunt-open
```

This will automatically download essential data files from the last parsed commit. Consult `lexq --moreinfo` for other options, including downloading multiple commits, blobs, etc.

## Data structure

All data is stored as gzip-compressed [N-Quads](https://www.w3.org/TR/n-quads/) (`.nq.gz`), a standard RDF format that can be loaded into any triplestore or graph database.

```
.
├── aggregate
│   ├── ast
│   │   └── 08570ad796165dcdf4f92485b7b6bf37a2b0a8df
│   │       └── chunk-001.nq.gz
│   ├── lsp
│   │   └── 08570ad796165dcdf4f92485b7b6bf37a2b0a8df.nq.gz
│   └── repolex
│       └── 08570ad796165dcdf4f92485b7b6bf37a2b0a8df
│           └── chunk-001.nq.gz
├── blob
│   ├── 2ccbe4656c6078ded72491cf2ee9c5ec20219624.nq.gz
│   ├── 44771c77d5283842ed13c0d71dc109a191e11874.nq.gz
│   ├── 59c08186fd06d95b802d8a6ecbed5055e4d0ffda.nq.gz
│   ├── 68a63f45ad5500bb4355ce23475d196ba08cbdd1.nq.gz
│   ├── 7873d669f81ed36f303d192332fdc948d0c02e9f.nq.gz
│   ├── 79a52229621c5f37295d8c8bc18295e51065ec17.nq.gz
│   ├── 7a1537ba0648037662c0907a28ae2c8f5d7bca56.nq.gz
│   ├── 7ee57d24bc6995a0b66dc5a527e9fb8263764daa.nq.gz
│   ├── b0abe50e1793821e5d4a94ce005f5a07e761a778.nq.gz
│   └── cd02d0246ba3060da5ab9933e585935679a6d7d0.nq.gz
├── branch
│   └── branch.nq.gz
├── commit
│   └── commit.nq.gz
├── dep
│   └── 08570ad796165dcdf4f92485b7b6bf37a2b0a8df.nq.gz
├── filetree
│   └── 08570ad796165dcdf4f92485b7b6bf37a2b0a8df.nq.gz
├── issue
│   └── issue.nq.gz
├── pr
│   └── pr.nq.gz
└── tag
    └── tag.nq.gz

15 directories, 20 files
```

| Directory | What it contains |
|-----------|-----------------|
| `blob/` | Per-file AST graphs, content-addressed by git blob SHA. Each file in the source repo gets its own graph. |
| `aggregate/ast/` | Combined AST graph per parsed commit. Merges all blob graphs for a snapshot of the entire codebase at that point. |
| `aggregate/lsp/` | Language Server Protocol enrichment: resolved symbols, definitions, references, and type information. |
| `aggregate/dataflow/` | Interprocedural data flow edges between functions and modules. |
| `aggregate/repolex/` | Combined graph (AST + LSP + dataflow) per commit. |
| `commit/` | Git commit metadata (author, date, message, parent links). |
| `branch/` | Branch metadata. |
| `tag/` | Tag metadata. |
| `filetree/` | File tree snapshots per commit (which files existed and their blob SHAs). |

## Source repository

[onehealth/grunt-open](https://github.com/onehealth/grunt-open)

---
*Parsed on 2026-04-13 by [repolex](https://repolex.ai)*

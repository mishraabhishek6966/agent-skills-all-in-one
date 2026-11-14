---
name: graphify-guide
description: Turn any folder of code, docs, papers, images, or videos into a persistent, queryable knowledge graph — with community detection, an interactive HTML visualisation, GraphRAG-ready JSON, and a plain-language report. Use when the user wants to understand a codebase or corpus as a whole, trace relationships between files, or ask questions across a project instead of reading files one by one.
---

> **Guide — not the original project.** This file is an original guide written for this collection. It explains the upstream project named in the Skills catalog and links to it; it is not the upstream project's own skill, and no upstream files were copied into it. Upstream ships its skill definition as `graphify/skill.md` (not `SKILL.md`), with per-agent variants under `graphify/skills/` — see the project itself for those files.

# Graphify Guide

Graphify turns a folder of files into a navigable knowledge graph. It
extracts entities and relationships, detects communities, and writes three
outputs: an interactive HTML visualisation, GraphRAG-ready JSON, and a
plain-language `GRAPH_REPORT.md`. The graph persists in `graphify-out/`,
so later questions are answered from the graph first, not by re-reading
every file.

## 1 — What it is for

- **Understanding a codebase:** architecture, file relationships, call
  flows, and where a feature actually lives.
- **Answering questions across a corpus:** code, docs, papers, images,
  and videos in one graph, instead of one file at a time.
- **Keeping the graph honest:** an audit trail records what was
  extracted and what was inferred, so a claim can be traced back to its
  source file.

## 2 — The basic pipeline

1. Point it at a folder, a local path, or a repository URL
   (`/graphify <path>` or `/graphify https://github.com/<owner>/<repo>`).
   A specific branch can be given with `--branch <branch>`, and several
   URLs can be merged into one cross-repo graph.
2. It extracts, clusters into communities, and writes the outputs into
   `graphify-out/` (HTML visualisation, JSON, and the report).
3. Ask questions against the graph (`/graphify query "<question>"`):
   breadth-first traversal for broad context, `--dfs` to trace one
   specific path.

## 3 — Useful modes

- `--mode deep` — thorough extraction, richer inferred edges.
- `--update` — incremental rebuild, re-extracting only new or changed
  files; `--force` — full rebuild, allowing the graph to shrink.
- `--no-viz` — skip the visualisation, just the report and JSON.
- `--svg` / `--graphml` / `--neo4j` — also export SVG, GraphML (Gephi,
  yEd), or Cypher for Neo4j / FalkorDB, including `--neo4j-push` /
  `--falkordb-push` to push directly.
- `--watch` — watch a folder and rebuild on change (no LLM needed for
  the watch itself).
- `--wiki` — build an agent-crawlable wiki (an index plus one article
  per community); `--obsidian` writes an Obsidian vault instead.
- `--mcp` — start an MCP stdio server so an agent can access the graph.
- `/graphify add <url>` — fetch a URL, save it under `./raw`, and update
  the graph; `--author` / `--contributor` tag who added it.

## 4 — Working with the graph

- Treat a question as a graph query first whenever `graphify-out/`
  exists for the project — the graph is the index, the files are the
  evidence.
- When the graph says two things are connected, check the edge: the
  audit trail says whether the connection was extracted from the source
  or inferred, and inferred edges deserve a second look before they are
  reported as fact.
- Rebuild incrementally with `--update` as the project changes; a stale
  graph is worse than no graph, because it answers confidently about
  code that no longer exists.

## Rules

- Never present an inferred graph edge as a proven fact; say what was
  extracted and what was inferred.
- Check the project's current documentation for installation — the CLI,
  its Python package, and its model options change between versions.
- The upstream skill definition lives in the project's own repository
  (`graphify/skill.md`, with per-agent variants under
  `graphify/skills/`); this guide is only a summary for this collection.

# Agent instructions

This repository contains the **`dataspex`** skill — a structured set of Markdown files that teach an AI coding agent how to work with Dataspex, the point-and-click Clojure(Script) data browser by Christian Johansen.

**Any agent that understands this `AGENTS.md` convention should:**

1. Treat `dataspex/SKILL.md` as the entry point — it contains a decision table pointing to the right reference file for the task.
2. Load reference files on demand based on that table:
   - `setup-and-api.md` — dependencies, `inspect`, `uninspect`, `inspect` options, server management
   - `inspecting-data.md` — plain values, atoms/refs, taps, Datascript, Datomic, Datalevin, Datahike, JS objects, hiccup
   - `custom-rendering.md` — IRenderInline, IRenderDictionary, IRenderTable, IRenderSource, IRenderHiccup, IPrefersView, IDiffable, ICopy, INavigatable, metadata extension
   - `remote-and-server.md` — JVM HTTP server, browser extension, remote inspector, mobile/Safari, `inspect-remote`
   - `anti-patterns.md` — forgetting `uninspect`, label collisions, port conflicts, unbounded history, non-serializable values, production builds, wrong namespace
3. Always recommend `uninspect` when tearing down components or ending dev sessions to prevent stale watchers.
4. Always recommend keeping `inspect` calls in dev-only namespaces and out of production ClojureScript builds.
5. Recommend unique labels for every `inspect` call to avoid unintentional label collisions.

This file follows the [agents.md](https://agents.md/) convention and is honored by OpenAI Codex CLI, Cursor, Aider, Zed, Amp, Gemini CLI, Google Jules, Windsurf, Factory, RooCode, and many others.

For Claude Code, the richer native format is `.claude-plugin/` + `dataspex/SKILL.md`.

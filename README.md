# Claude Brain

A wiki about the Claude ecosystem that Claude writes and I only feed. I drop in a link or a note, and Claude files the source, writes or updates the pages it touches, and links them to the rest.

The idea is Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). This is my version of it, for someone who is not a developer.

![The wiki as a graph in Obsidian](assets/graph.png)

## How it is organised

| Folder | Who writes | What is in it |
|---|---|---|
| `inbox/` | me | Links and rough notes |
| `sources/` | Claude, append-only | The fetched article, transcript or doc, unchanged |
| `wiki/` | Claude | The pages: concepts, tools, people, workflows |

I do not edit `wiki/` by hand, and Claude does not rewrite `sources/`. That split is what stops the usual failure of an LLM-kept notebook, where the model quietly rewrites your notes.

The whole instruction set is one file, [CLAUDE.md](CLAUDE.md). It defines the page types, the link rules and four commands:

| Command | What it does |
|---|---|
| `/ingest <url>` | Fetch a source, file it, and write or update the pages it affects |
| `/inbox` | Sort everything in `inbox/` |
| `/lint` | Find orphan pages, broken links and gaps |
| `/explain` | Summarise what changed recently, in plain words |

Every action adds one line to a log, so I can always see what Claude did.

## Where it stands

79 pages from 80 sources: 35 concepts, 19 tools, 15 people and 10 workflows. I built it between April and June 2026, and the last page was written on 22 June 2026.

## What is in this repo

The instruction file and this write-up. The wiki pages are in a private Obsidian vault.

Built by [Marcin Kokott](https://linkedin.com/in/marcinkokott).

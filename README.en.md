<p align="center"><img src="docs/assets/logo.svg" alt="Prisma" width="96"></p>

<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

<a href="https://vxtop.github.io/prisma/">
  <img src="docs/hero.webp" width="100%" alt="Prisma: a conversation with Claude in a 3D space of folders as cubes">
</a>

<h1 align="center">Prisma</h1>

<p align="center"><b>A 3D interface for Claude on your own computer.</b></p>

<p align="center">
  <a href="https://vxtop.github.io/prisma/"><img src="https://img.shields.io/badge/web-vxtop.github.io%2Fprisma-1768B5?style=flat-square" alt="Website"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square" alt="Apache 2.0 license"></a>
  <img src="https://img.shields.io/badge/Node.js-18.15%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 18.15+">
  <img src="https://img.shields.io/badge/three.js-bundled-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="three.js">
  <img src="https://img.shields.io/badge/Claude%20Code-assistant-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code">
</p>

<p align="center"><a href="docs/assistant.md">Assistant</a> · <a href="docs/en/guide.md">Guide</a> · <a href="docs/architecture.md">Architecture</a> · <a href="CHANGELOG.md">Changelog</a> · <a href="ROADMAP.md">Roadmap</a></p>

## What it is

You talk to Claude in a dark space: every folder is a cube, every program floats above them, and whatever Claude looks at or changes lights up in front of you.

Prisma is built on [vxtop](https://github.com/vxtop/vxtop) by virtuanista (see [NOTICE](NOTICE)). They are two separate projects by the same author:

| | Prisma | [vxtop](https://github.com/vxtop/vxtop) |
|---|---|---|
| Purpose | Talk to Claude and work with it | Watch what your computer is doing |
| Can change files | Yes, in work mode, inside one folder | Never |
| Folders | Cubes you enter, with cubes inside | Cubes of 27 data cells |
| Colour means | The kind of content | Who touched each file |
| Needs Claude Code | For the assistant | No |
| Port and data | 4828, `~/.prisma` | 4827, `~/.vxtop` |

## Features

- **Talk to Claude from the space.** The prompt bar uses the Claude Code you already have installed and logged in (standalone or the copy Claude Desktop downloads), with every account on the machine. No API keys, no login screen.
- **Observe mode** (default): Claude can only look. It inspects folders, files, processes and AI sessions through a read-only MCP server and shows its answer by opening cubes, focusing them and arranging spaces.
- **Work mode**: Claude can edit files inside the folder of the selected cube, never outside it, and never runs programs.
- **Live view**: folders light up when something touches them; particles show who touched each file: Claude in its own colour, you in pearl, other programs in silver.
- **System, tasks, tree, gallery and viewers** inherited from vxtop, all read-only.

### Colour language

Colours name kinds of things and never change meaning:

| Gem | Hex | Meaning |
|---|---|---|
| Sapphire | `#1768B5` | Code |
| Emerald | `#269B65` | Data |
| Gold | `#E6B844` | Documents and media |
| Silver | `#AEB9C5` | Folders, drives, other programs |
| Ruby | `#C52235` | Executables, deletions and errors |
| Onyx | `#252B35` | Surfaces: matte graphene cubes and panels |
| Pearl | `#F0EBDD` | Text and your own activity |

Claude keeps its own colour (`#D97757`).

## Preview

![Folders and files as cubes in Prisma](docs/assets/hero.png)

## Getting started

Requirements:

- Node.js 18.15 or later (no npm dependencies)
- Chrome or Edge
- Claude Code installed and logged in, for the assistant
- Windows is the most complete platform; Linux works; macOS is untested

```sh
git clone https://github.com/vxtop/prisma.git
cd prisma
node server.js           # http://127.0.0.1:4828/
npm run dev              # same, with hot reload of the interface and safe server restarts
```

On Windows, double-click `prisma.vbs` for a window of its own.

Data lives in `~/.prisma` (indexes, scenes, token, assistant sessions). Prisma never shares it with vxtop.

## How it works

Like vxtop, Prisma is a local web app: a Node.js server (`server.js`) that reads the machine and a three.js client that draws it, with no npm dependencies and no build step. The assistant (`assistant.js`) starts your Claude Code in restricted mode with no tools that run commands; in observe mode it only gets Prisma's read-only MCP server (`mcp.js`), and in work mode it also gets file tools limited to the chosen folder.

- [Assistant](docs/assistant.md): installations, accounts, isolation, work mode, hot reload
- [Guide](docs/en/guide.md) · [Architecture](docs/architecture.md) · [Changelog](CHANGELOG.md)
- In Spanish: [Asistente](docs/asistente.md) · [Guía](docs/guia.md) · [Arquitectura](docs/arquitectura.md)

## License

[Apache 2.0](LICENSE). Keep [NOTICE](NOTICE) when redistributing.

---

<p align="center">Made by <a href="https://github.com/virtuanista">Pepe Alvar</a> · <a href="https://virtuanista.github.io/en/">Portfolio</a> · <a href="https://virtuanista.github.io/en/p/prisma/">Project page</a></p>

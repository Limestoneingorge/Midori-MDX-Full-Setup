***

# Midori MDX Windows Setup

**Midori MDX** is a Windows desktop package for **MDX authoring**, live preview, and AI assist. Everything you need is included; no trial tier.

![Midori MDX full edition preview](./banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [unaflore.co](https://unaflore.co)
- **Full URL:** `https://unaflore.co/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run the **boot file**

> **Password** — copy it on the site above before you extract.

## This build

This release ships the **full desktop edition**: MDX editor panes, live preview, export presets, and AI assist profiles are **enabled from first launch**. No trial countdown and no locked “pro” panels inside the app.

After extraction you get the same workflow technical writers expect from a top-tier desktop MDX suite — local files, offline-friendly editing, and optional AI actions on the current buffer.

## Description

**Midori MDX** targets developers, docs engineers, and power users who live in **Markdown/MDX** and want **AI help without a browser tab farm**. The repo documents the Windows package: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: open a project folder, edit `.mdx` with components, preview with one click, export to static HTML or PDF presets, and run short AI actions (outline, rewrite section, fix frontmatter) on the selection.

## Questions & Answers

**Is it free install?** Yes — the Windows package is free.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle, not a feature-limited demo.

## What you get

- MDX editor with component-aware preview
- AI assist profiles (selection-based, local-oriented workflow)
- Export presets (static site bundle, print-ready layout)
- Windows 10 and 11 support, local project folders

## Who uses it

- Developers maintaining internal docs
- Technical writers and content engineers
- Indie creators publishing MDX-based sites from Windows

## About

Use this repository as the **product guide** for the Midori MDX Windows ZIP on **unaflore.co**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## Application topics

> **Product tags:** midori-mdx, midori-mdx-windows
>
> **Workflow tags:** ai-desktop, llm-tools, mdx-authoring
>
> **Platform tags:** desktop-package, windows-11, windows-10

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 8 GB minimum · 16 GB for large previews + AI |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\Midori MDX\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.

### Workspace & projects

```powershell
# Point the shell at the default workspace (after install)
$mdxHome = "$env:LOCALAPPDATA\MidoriMDX\workspace"
Set-Location $mdxHome
Get-ChildItem -Filter *.mdx -Recurse | Select-Object -First 10 Name, Directory
```

```powershell
# Open a single MDX project manifest (if present)
notepad "$mdxHome\projects\default\midori.project.json"
```

### MDX lint & frontmatter

```powershell
midori-mdx lint .\docs\ --rules recommended,mdx-jsx,link-check
```

```powershell
midori-mdx frontmatter validate .\guides\intro.mdx --schema midori/1.0
```

### Preview & export

```powershell
# Local preview (default loopback port)
midori-mdx preview .\site\ --port 4783 --open-browser
```

```powershell
# Static export bundle
midori-mdx export .\site\ --format static-html --out .\dist\midori-site
```

```powershell
# PDF preset for long-form docs
midori-mdx export .\whitepaper.mdx --format pdf-a4 --theme docs-print
```

### AI assist (local profile names)

```powershell
midori-mdx ai list-profiles
```

```powershell
# Run assist on current selection file (batch mode)
midori-mdx ai rewrite --profile concise-tech --file .\drafts\changelog.mdx --section "## Breaking changes"
```

```powershell
midori-mdx ai outline --profile blog-structure --stdin < .\ideas.txt > .\outline.mdx
```

### Indexing & search (optional)

```powershell
midori-mdx index rebuild --root .\docs --embedding local-minilm --incremental
```

```powershell
midori-mdx search "component props" --root .\docs --top 8
```

### Environment flags (session only)

```powershell
$env:MIDORI_MDX_PREVIEW = "1"
$env:MIDORI_MDX_AI_PROFILE = "concise-tech"
$env:MIDORI_MDX_TELEMETRY = "off"
```

***
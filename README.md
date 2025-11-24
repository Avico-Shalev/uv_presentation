# uv: The Modern Python Package Manager

A Slidev presentation about migrating to uv for modern Python package management.

## Features

- 25 slides covering uv fundamentals, capabilities, comparisons, and migration strategies
- Focus on conda/miniforge users
- Includes practical examples, Docker/CI integration, and migration paths
- Code highlighting for Python, TOML, YAML, Shell, and Dockerfile

## Prerequisites

- Node.js (v18 or higher recommended)
- pnpm (recommended package manager for Slidev)

If you don't have pnpm installed:

```bash
npm install -g pnpm
```

Or use Corepack (included with Node.js 16+):

```bash
corepack enable
```

## Setup

1. Install dependencies:

```bash
pnpm install
```

## Usage

### Development Mode

Start the development server with hot reload:

```bash
pnpm dev
```

Then open your browser at `http://localhost:3030`

### Build for Production

Build the static site:

```bash
pnpm build
```

The output will be in the `dist/` directory.

### Export to PDF

Export the presentation to PDF:

```bash
pnpm export
```

The PDF will be generated in the project root.

## Project Structure

```
uv_presentation/
├── slides.md              # Main Slidev entry file
├── package.json           # Node.js dependencies
├── slides/                # Individual slide files
│   ├── 01-title.md
│   ├── 02-motivation.md
│   ├── ...
│   └── 25-qa.md
├── blueprint.md           # Full presentation blueprint
└── README.md              # This file
```

## Keyboard Shortcuts (During Presentation)

- `→` / `Space` - Next slide
- `←` - Previous slide
- `f` - Fullscreen
- `o` - Overview mode
- `d` - Dark mode toggle
- `g` - Go to slide (enter number)

## Customization

### Theme

The presentation uses the default Slidev theme. To change it, edit the `theme` field in `slides.md`:

```yaml
---
theme: seriph  # or apple-basic, etc.
---
```

### Fonts

Configured fonts:
- Sans: Roboto
- Serif: Roboto Slab
- Mono: Fira Code

### Code Highlighting

Using Shiki with line numbers enabled for all code blocks.

## Presentation Sections

1. **Opening** (Slides 1-5) - Introduction, motivation, mental model
2. **Core Capabilities** (Slides 6-13) - Speed, sources, workspaces, security
3. **Comparisons** (Slides 14-16) - vs pip, vs conda, hybrid approach
4. **Practical Usage** (Slides 17-20) - Workflow, examples, migration
5. **Deployment** (Slides 21-22) - Docker, GitHub Actions
6. **Optional** (Slide 23) - uv Tools
7. **Closing** (Slides 24-25) - Summary, Q&A

## Learn More

- [Slidev Documentation](https://sli.dev)
- [uv Documentation](https://docs.astral.sh/uv/)
- [uv GitHub Repository](https://github.com/astral-sh/uv)

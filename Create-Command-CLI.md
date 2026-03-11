# Create Command CLI

Scaffold a new modern-cmdk project instantly.

## Usage

```bash
npm create modern-cmdk
# or
pnpm create modern-cmdk
# or
yarn create modern-cmdk
```

## Templates

| Template | Description |
|---|---|
| `react-basic` | Inline command palette with search, groups, items |
| `react-dialog` | Dialog mode with Mod+K shortcut and overlay |
| `react-full` | Full-featured: frecency, WASM search, virtualization, shortcuts |

## What's Generated

```
my-command-palette/
  package.json          # modern-cmdk + command-react deps
  tsconfig.json         # ES2026 target, strict mode
  src/
    command-palette.tsx  # Ready-to-use component
```

## Options

```bash
npm create modern-cmdk -- --template react-dialog --name my-app
```

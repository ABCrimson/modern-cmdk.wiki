# Codemod API Reference

Complete API for `@crimson_dev/command-codemod` — automated migration from `cmdk` to `@crimson_dev/command`.

---

## Installation

```bash
pnpm add -D @crimson_dev/command-codemod
```

Or run directly:

```bash
npx @crimson_dev/command-codemod --help
```

---

## CLI Usage

```bash
command-codemod [options] [files...]
```

### Options

| Flag | Description | Default |
|------|-------------|---------|
| `--transform, -t` | Transform(s) to apply (comma-separated or `all`) | `all` |
| `--dry-run` | Preview changes without writing | `false` |
| `--extensions` | File extensions to process | `tsx,ts,jsx,js` |
| `--ignore` | Glob patterns to ignore | `node_modules,dist,.next` |

### Examples

```bash
# Run all transforms on src/ directory
command-codemod src/

# Dry run to preview changes
command-codemod --dry-run src/

# Run specific transforms
command-codemod -t import-rewrite,data-attrs src/

# Process specific files
command-codemod src/components/CommandPalette.tsx
```

---

## Transforms

### `import-rewrite`

Rewrites `cmdk` imports to `@crimson_dev/command-react`.

**Before:**
```tsx
import { Command } from 'cmdk';
import type { CommandProps } from 'cmdk';
const Cmd = await import('cmdk');
```

**After:**
```tsx
import { Command } from '@crimson_dev/command-react';
import type { CommandProps } from '@crimson_dev/command-react';
const Cmd = await import('@crimson_dev/command-react');
```

Handles:
- Named imports and re-exports
- Dynamic `import()` expressions
- `require()` calls
- Type-only imports
- Namespace imports (`import * as cmdk from 'cmdk'`)

### `data-attrs`

Rewrites `[cmdk-*]` data attributes to `[data-command-*]`.

**Before:**
```tsx
<div cmdk-root="">
<div cmdk-item="" cmdk-item-active="">
```

```css
[cmdk-root] { background: black; }
[cmdk-item][cmdk-item-active] { color: white; }
```

**After:**
```tsx
<div data-command-root="">
<div data-command-item="" data-command-item-active="">
```

```css
[data-command-root] { background: black; }
[data-command-item][data-command-item-active] { color: white; }
```

Handles:
- JSX attributes
- CSS selectors in `.css`, `.scss`, `.module.css` files
- CSS-in-JS template literals (styled-components, emotion)
- `querySelector` / `querySelectorAll` string arguments

### `forward-ref`

Removes `React.forwardRef()` wrappers and merges `ref` into the props parameter. React 19 accepts `ref` as a regular prop.

**Before:**
```tsx
const MyCommand = React.forwardRef<HTMLDivElement, Props>((props, ref) => {
  return <Command ref={ref} {...props} />;
});
```

**After:**
```tsx
const MyCommand = ({ ref, ...props }: Props & { ref?: React.Ref<HTMLDivElement> }) => {
  return <Command ref={ref} {...props} />;
};
```

### `should-filter`

Renames the `shouldFilter` prop to `filter`.

**Before:**
```tsx
<Command shouldFilter={false}>
```

**After:**
```tsx
<Command filter={false}>
```

---

## Programmatic API

Use transforms programmatically with jscodeshift:

```typescript
import { applyTransform } from 'jscodeshift/core';
import importRewrite from '@crimson_dev/command-codemod/transforms/import-rewrite';

const result = applyTransform(
  importRewrite,
  {},
  { source: fileContents, path: filePath },
);
```

---

## Migration Checklist

After running codemods, verify manually:

1. **Custom CSS** -- Check any hand-written selectors targeting `[cmdk-*]`
2. **Tests** -- Update test selectors and assertions
3. **Snapshots** -- Regenerate snapshot tests
4. **Type imports** -- Verify type names haven't changed in your usage
5. **Runtime** -- Test the app end-to-end

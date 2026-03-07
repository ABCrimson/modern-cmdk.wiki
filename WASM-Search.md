# WASM Search

Optional Rust-compiled trigram index for sub-millisecond fuzzy search on 100K+ items.

## Installation

```bash
pnpm add @crimson_dev/command-search-wasm
```

## Main Thread Mode

```typescript
import { createWasmSearchEngine } from '@crimson_dev/command-search-wasm';

// await using for automatic cleanup
await using engine = await createWasmSearchEngine();

engine.index(items);
const results = engine.search('query', items).toArray();
```

## Web Worker Mode

For non-blocking UI with large datasets:

```typescript
import { createWorkerWasmSearchEngine } from '@crimson_dev/command-search-wasm';

await using engine = await createWorkerWasmSearchEngine();

engine.index(items);
const results = engine.search('query', items).toArray();
```

### Cross-Origin Isolation

Worker mode with `SharedArrayBuffer` requires these HTTP headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Without these headers, the worker falls back to `postMessage` with structured cloning.

## Plugging into the State Machine

```typescript
import { createCommandMachine } from '@crimson_dev/command';
import { createWasmSearchEngine } from '@crimson_dev/command-search-wasm';

const wasmEngine = await createWasmSearchEngine();

using machine = createCommandMachine({
  items,
  search: wasmEngine,  // Pluggable search interface
});
```

## Rust Crate

The WASM module is built from a Rust crate at `packages/command-search-wasm/crate/`:

- `trigram.rs` — Trigram index construction and lookup
- `scorer.rs` — Fuzzy scoring algorithm
- `lib.rs` — wasm-bindgen bindings

## Performance Comparison

| Operation | JS Scorer | WASM (Main Thread) | WASM (Worker) |
|-----------|-----------|-------------------|---------------|
| Index 10K | ~5ms | ~2ms | ~2ms (off-thread) |
| Search 10K | ~5ms | ~0.8ms | ~0.8ms (off-thread) |
| Search 100K | ~50ms | ~3ms | ~3ms (off-thread) |

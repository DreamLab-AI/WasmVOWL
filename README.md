<div align="center">

# WasmVOWL

### Standalone React ontology viewer powered by Rust/WebAssembly

**React + TypeScript** · **MIT** · **Powered by [`@dreamlab-ai/vowl-wasm`](https://github.com/DreamLab-AI/vowl-wasm) `0.4.0` &amp; `ontomark-graph` `0.4.0`**

[Features](#key-features) · [Structure](#project-structure) · [Getting started](#getting-started) · [VisionFlow](#where-wasmvowl-sits-in-visionflow) · [Status](#verification-and-closeout--2026-09-07)

</div>

WasmVOWL pairs a modern React frontend (`modern/`) with the clean-room Rust/WASM force-layout engine [`vowl-wasm`](https://github.com/DreamLab-AI/vowl-wasm) (`0.4.0`) and [`@dreamlab-ai/ontomark-graph`](https://github.com/DreamLab-AI/ontomark/tree/main/packages/graph) (`0.4.0`), alongside the preserved original WebVOWL application (`legacy/`) for reference and comparison.

## Key Features

- **Local Rust/WASM force layout:** Runs `NggExplorer` in time-boxed animation-frame slices with node collision avoidance and component gravity — zero backend required.
- **Smart camera & label decluttering:** Automatically frames the settled graph inside the visible canvas area, supports step zoom/fit/reset, and hides overlapping low-priority labels while keeping selected/hovered nodes crisp.
- **Side-by-side lineage:** Compare the modern React + WASM viewer directly against the preserved WebVOWL reference in `legacy/`.

## Project Structure

- **/legacy**: The original WebVOWL codebase, preserved for reference and comparison.
- **/modern**: The new React-based frontend application.
- The Rust-powered WebAssembly backend for graph layout and rendering is no longer
  vendored here. It lives in its own MIT repo, [DreamLab-AI/vowl-wasm](https://github.com/DreamLab-AI/vowl-wasm),
  and is consumed as the pinned `@dreamlab-ai/vowl-wasm` package (crate `vowl-wasm` on crates.io).

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v22 or higher)

No Rust or wasm-pack toolchain is required: the WASM engine is installed as a
pinned, integrity-locked npm dependency.

### Installation and Setup

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/DreamLab-AI/WasmVOWL.git
    cd WasmVOWL
    ```

2.  **Install frontend dependencies** (this pulls the pinned WASM engine):

    ```bash
    cd modern
    npm ci
    ```

3.  **Run the development server:**

    ```bash
    npm run dev
    ```

The application will be available at `http://localhost:5173`. (A shell that exports `NODE_ENV=production` makes Vite serve a production-mode dev build; start it with `NODE_ENV=development npm run dev` there.)

4.  **Check a change** the way CI does:

    ```bash
    npm run lint && npm run type-check && npm test && npm run build
    node --test ../checks/root-surface.test.mjs
    ```

### Continuous integration

`.github/workflows/ci.yml` runs on every push to `master` and every pull request: `npm ci`, lint, type-check, test and build in `modern/` (Node 22), plus the root-surface guards in `checks/`. Actions are pinned by commit SHA. It replaced the retired `.travis.yml` (Node 4-6, `grunt jshint` against a Gruntfile that no longer exists). There is no deploy or Pages workflow; that is a separate decision.

### Viewing a graph

The layout is `createLayout(vowlEngine(mod), { params })` from `@dreamlab-ai/ontomark-graph/layout`, driving vowl-wasm's `NggExplorer` in time-boxed animation-frame slices. Each opened file is loaded once, cold; every node is a layout node and every edge an undirected spring (`modern/src/lib/layoutGraph.ts`). The parameters live in the UI store (`settings.layout`): `charge` 2000 and `linkDistance` 60 (the engine defaults) plus `RECOMMENDED_LAYOUT_PARAMS` (`collideStrength` 0.7, `collideIterations` 3, `componentGravity` 0.1) with `collideRadius` 23 instead of the recommended 21. WasmVOWL draws node discs at radius 20 plus a 2-unit border, larger than the other consumers' nodes (12 px or less), and 23 keeps the borders of uniform-size discs clear. `useUIStore.getState().updateLayout({ collideRadius: 21 })` tunes them live, and `resetSettings()` restores the defaults.

The camera frames the whole graph when a file loads, follows the layout while it runs, and frames it again when it settles, inside the part of the canvas the menu bar and sidebar leave visible. Touching the camera (drag or wheel) or a menu zoom stops it following. Menu buttons: zoom out and in (a 1.25x step each), **Fit** (frame the graph from the current angle) and reset (frame it from the default angle). Labels are decluttered: edge labels, then datatype, literal, owl:Thing and set-operator labels, are hidden when they would be smaller than 8 px or 7 px on screen, and any label that would overlap a more important one is hidden. Class labels have no size limit, and the higher-degree one wins a collision. The selected or hovered node, and the selected node's edges, always keep their labels.

## Where WasmVOWL sits in VisionFlow

| Sibling | Relationship |
|---|---|
| [vowl-wasm](https://github.com/DreamLab-AI/vowl-wasm) (`0.4.0`) | Standalone MIT Rust/WASM force-layout engine consumed as `@dreamlab-ai/vowl-wasm` |
| [Ontomark](https://github.com/DreamLab-AI/ontomark) (`0.17.2`) | Supplies `@dreamlab-ai/ontomark-graph` (`0.4.0`) layout driver and compiles OWL/NGG1 corpora |
| [knowledgeGraph](https://github.com/DreamLab-AI/knowledgeGraph) | Public Narrative Goldmine corpus whose live explorer ([narrativegoldmine.com/graph/](https://narrativegoldmine.com/graph/)) builds from the estate's explorer branch |
| [ontomark-obsidian](https://github.com/DreamLab-AI/ontomark-obsidian) (`0.9.0`) & [Vellum](https://github.com/DreamLab-AI/vellum-markdown-editor) (`0.6.0`) | Desktop editor graph panels sharing the same `vowl-wasm` + `ontomark-graph` stack |
| [VisionFlow](https://github.com/DreamLab-AI/VisionFlow) | Ecosystem canon and compatibility records |

## Contributing

Contributions are welcome! Please feel free to submit a pull request or open an issue to discuss your ideas.

## License

This project is licensed under the MIT License - see the [license.txt](license.txt) file for details.

## Verification and closeout — 2026-09-07

The standalone demo remains held while its consumer contract is reconciled. The remote engine extraction is retained: this checkout consumes `@dreamlab-ai/vowl-wasm` 0.4.0 from the npm registry (pinned exactly; earlier pins were 0.1.1, 0.2.3 and 0.3.0). The npm tarball is byte-identical to the v0.4.0 GitHub release asset (sha256 `727ac725…12301`) and carries npm provenance from the vowl-wasm release workflow. Since 2026-11-23 the layout runs on vowl-wasm's `NggExplorer` through `@dreamlab-ai/ontomark-graph` 0.4.0 (GitHub release asset, sha256 `af471336…87f0`, pinned with its integrity in the lock), the same simulator and driver every other vowl-wasm consumer uses; the `WebVowl` simulator is no longer used here. With the shared readability parameters, no two node discs overlap on six of the seven non-empty corpus files; on ontovibe 6 pairs still do (42 before), all involving its one node drawn larger for its instance count, because the collision radius is uniform. See the ADR's NggExplorer section. Other publishers have separate package pins. As of 2026-11-23 the explorer feeds the engine normalised owl2vowl data and loads all nine legacy ontologies. With 0.3.0 the force layout is bounded and settles in 300 ticks on every non-empty one, which the real-engine tests and a browser run on foaf, goodrelations and sioc confirm. Dense graphs (goodrelations) are still hard to read, and small disconnected components sit around the main graph; see the ADR's 0.3.0 adoption section. Since 2026-11-23 the camera fits the whole graph without manual zooming, the menu zoom buttons move the camera, overlapping labels are decluttered, and GitHub Actions CI replaces the dead Travis config; see the ADR's camera, labels and CI section. The earlier 47 native / 19 passing and 60 failing frontend observations refer to the pre-extraction checkout, not a test of this merged version. See the [proposed consumer-contract ADR](docs/adr/ADR-001-explorer-consumer-contract-closeout.md). Historical readiness and performance claims are not re-certified.

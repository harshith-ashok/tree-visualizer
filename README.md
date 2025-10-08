# Tree Visualizer

A small interactive Svelte app to visualize tree data structures and animate tree traversals (preorder, inorder, postorder) using D3 for layout and DaisyUI/Tailwind for UI.

This project is intended as an educational demo: click any node in the visualized tree then pick a traversal to watch the visit order animate.

---

## Quick demo

- Click a node on the SVG tree.
- Use the traversal buttons (Preorder / Inorder / Postorder) to animate.
- The traversal order will be shown as badges below the controls.

---

## Features

- Responsive D3 tree layout (uses a viewBox so the tree scales).
- Preorder, Inorder, Postorder traversals implemented and animated.
- Node selection with visual highlighting and hover interaction.
- Simple, clean UI using Tailwind + DaisyUI components.

---

## Tech stack

- Svelte (v5)
- Vite
- D3 (v7)
- Tailwind CSS + DaisyUI

---

## Requirements

- Node.js (16+ recommended)
- npm

---

## Install

Open a terminal at the project root and run:

```bash
npm install
```

This will install dev and runtime dependencies (Vite, Svelte, D3, DaisyUI, etc.).

---

## Run (development)

Start the dev server locally:

```bash
npm run dev
```

Vite will print a local URL (by default http://localhost:5173). Open that in your browser.

---

## Build / Preview

To make a production build:

```bash
npm run build
npm run preview
```

---

## Project structure (important files)

- `src/Tree.svelte` — Main UI + D3 tree layout and traversal logic.
- `src/treeData.js` — Example tree data used to build the layout.
- `src/App.svelte` and `src/main.js` — App entry and wiring for Svelte + Vite.
- `package.json` — Scripts and dependencies.

---

## How it works

- The app loads a JSON-like tree from `src/treeData.js` and converts it to a D3 hierarchy.
- D3's `tree()` layout computes x/y positions for nodes and links.
- SVG elements (lines + groups) are created and positioned using those coordinates.
- When a node is clicked we store the selected node; traversal functions (preorder, inorder, postorder) walk the D3 hierarchy and return an ordered list of nodes.
- `animateTraversal` highlights nodes in sequence using D3 transitions and updates a badge list showing the node names in visit order.

---

## Extending the project

- Add pan & zoom to the SVG (d3-zoom) so users can explore very large trees.
- Allow dynamic editing of the tree (add/remove nodes) and re-layout.
- Add more traversal visualizations (level-order / BFS, iterative algorithms).
- Export traversal as text or animated GIF.

# MultiStream — Multi-Stream Grid Viewer

A lightweight, zero-dependency HTML/CSS/JavaScript web app for watching up to **9 embedded live streams** side by side in an adaptive fullscreen grid.

## Why I Built It

Watching multiple live sports games or broadcasts at the same time usually means juggling overlapping browser windows or relying on third-party multi-view sites locked to a single platform. I built MultiStream as a self-contained single-file viewer that works with any embeddable `<iframe>` stream, remembers my active layout locally, and stays completely out of the way while watching.

## How It Works

* **Iframe Extraction & Persistence:** Paste any `<iframe>` embed snippet into the setup screen; the app parses the `src` URL using the browser's `DOMParser` (with a regex fallback) and saves the active list to `localStorage` so streams persist across reloads.
* **Adaptive CSS Grid (`1×1` to `3×3`):** Automatically switches CSS Grid templates (`grid-1` through `grid-9`) to maximize screen space as streams are added or removed.
* **Auto-Hiding Edge Controls:** During fullscreen viewing, hovering near the right edge of the viewport slides out floating **Add** and **Back** controls that auto-hide after inactivity.
* **Live Management & Shortcuts:** Add or remove streams mid-session via an overlay modal, press `Enter` to add a stream, or press `Esc` to close modals / return to setup.

## Usage

1. Clone or download the repository.
2. Open `stream.html` directly in any modern browser—no build step or server required.
3. Paste one or more `<iframe>` embed codes (up to 9) and click **Start Streaming**.
4. Move your cursor to the right edge of the screen to reveal controls while watching.

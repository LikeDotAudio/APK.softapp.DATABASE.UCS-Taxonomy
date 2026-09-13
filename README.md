# UCS Category Taxonomy (`DATABASE.UCS-Taxonomy`)

> **Type**: `doc` Softapp Launcher Manifest Entry  
> **Target App Route**: `N/A`

---

## 📌 Architectural Purpose & Role

This directory serves as a **Softapp Launcher & Manifest Declaration** for the APK.audio WebPortal launcher.

### Why this directory contains no standalone executable source code:
- **UI & Frontend Implementation**: Built directly within the consolidated Single-Page Application (SPA) frontend in [`Scanalyzer.Like.audio`](../Scanalyzer.Like.audio/Web_Front) and loaded via deep-link routes (e.g. `N/A`).
- **Backend / DSP Engine**: Feature extraction and data processing are handled by high-performance Rust WASM engines in `oaRustCore` or centralized Python MQTT storage services.
- **Manifest Definition**: This folder registers `UCS Category Taxonomy` on the WebPortal launch grid via `display.json`.

---

## ⚙️ Manifest Metadata

- **Description**: Universal Category System (UCS) 753-subcategory taxonomy mapping rules, acoustic signatures, and classification specs.
- **Arrays In**: `[]`
- **Data Out**: `[]`
- **Data Channels**: `[]`

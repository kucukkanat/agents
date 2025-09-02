# AGENTS.md

## Overview
This document defines the configuration and guidelines for AI coding agents (Claude Code, Gemini CLI, OpenCoder CLI) working on this project. It provides context, coding standards, and specific agent roles to ensure consistent, high-quality code generation, refactoring, and debugging.

## Tech Stack
The project uses the following technologies:
- **AstroJS**: Meta framework for building web applications.
- **TailwindCSS**: Utility-first CSS framework for styling.
- **Shadcn**: Component library for reusable UI components.
- **MobX**: State management library for reactive state.
- **PouchDB with IndexedDB**: Local-first data persistence.
- **Trystero**: Peer-to-peer features for real-time collaboration (see [Trystero API](https://github.com/dmotz/trystero?tab=readme-ov-file#api)).

## Application State Management
- **MobX Guidelines**:
  - Use `runInAction` for updating the store after asynchronous actions to ensure reactivity.
  - Keep all business logic in MobX stores, not in UI components.
  - Create headless components to avoid stateful logic in UI.
- **Example**:
  ```javascript
  import { runInAction } from 'mobx';
  async function fetchData(store) {
    const data = await apiCall();
    runInAction(() => {
      store.data = data;
    });
  }

# General Coding Standards
- Web Standards: Prioritize web standards over third-party npm packages.
- Component Design: Ensure React, Astro, or web components are headless and free of business logic.
- Package Management: Use bun -y for faster package installation (e.g., bun install -y <package>).
- Dev Server: Do not run the dev server; assume it’s handled manually.
- 

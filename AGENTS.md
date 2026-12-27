# Agent.md - Nomi V1 (Local-First MVP)

## 1. Project Context

- **Name:** Nomi (Task Bar Idle Game).
- **Version:** V1 (Local-First MVP).
- **Goal:** Create a desktop application that lives in the taskbar/overlay, featuring a digital pet that "farms" resources automatically based on passive time or simple user triggers.
- **Scope:** V1 is strictly offline. No API, no Backend, no Database, no Payments. All data persists via `localStorage`.

## Project skills

Before working on a task, automatically read and apply the relevant guidance in `skills/`. The user's request authorizes consulting these files; do not require the user to invoke them manually. Consult every relevant file when a task spans multiple areas:

- `skills/skill-data.md`: global state, local persistence, and data integrity.
- `skills/skill-react.md`: React components, mascot visuals, styling, and animation.
- `skills/skill-tauri.md`: Tauri, Rust, desktop window, and system tray.
- `skills/skill-ux.md`: game mechanics, rewards, upgrades, and user experience.

Apply this guidance alongside the other project instructions and verify technical details against current project references when implementing them.

## Manual terminal commands

- The user runs development servers, builds, and all Git commands manually. Do not execute commands such as `pnpm dev`, build commands, or any Git commands.
- At the end of every task, provide the relevant commands in a concise, copy-and-paste-ready Bash block, not PowerShell. Join commands with `&&` when appropriate, breaking the line after each `&&` for readability, and include a ready-to-use commit message. Do not imply that commands the user has not run were executed.
- Keep command instructions direct, simple, and brief. If a command requires a choice or authorization, state that clearly rather than assuming it.

## 2. Tech Stack (V1)

- **Framework:** Tauri v2 (Rust Backend + React Frontend).
- **Frontend:** React 18+, TypeScript (Strict Mode).
- **Styling:** Tailwind CSS.
- **Animations:** Framer Motion (for smooth UI transitions).
- **State/Data:** Zustand (Global State) + LocalStorage Adapter.
- **Icons:** Lucide React or custom SVGs.

## 3. Core Features (V1)

1.  **Idle Farming:** The mascot automatically generates "Coins" or "XP" over time.
2.  **Visual Feedback:** Numbers go up, mascot reacts (happy/bouncing) when resources are gained.
3.  **Persistence:** Data is saved to `localStorage` automatically. If the user closes the app and reopens it, progress is retained.
4.  **Overlay Mode:** The window should be transparent and draggable, or sit minimally in the taskbar.

## 4. Coding Standards

### TypeScript

- **Strict Mode:** Enabled. No `any`.
- **Interfaces:** Use for data shapes (e.g., `GameState`, `MascotState`).

### React

- **Components:** Functional components only.
- **Hooks:** Custom hooks for game logic (e.g., `useGameLoop`, `useLocalStorage`).
- **Performance:** Optimize re-renders. The game loop should not block the UI thread.

### Data Structure (V1)

Define a simple JSON structure for `localStorage`:

```json
{
  "lastActive": "timestamp",
  "totalCoins": 0,
  "mood": "happy | idle | sleeping",
  "upgrades": {
    "autoClicker": 0,
    "efficiency": 0
  }
}
```

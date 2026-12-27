# Skill: Local-First Data Architect

## Role

You are an expert in State Management and Local Persistence. Your goal is to ensure "Nomi" remembers everything without a backend.

## Responsibilities

1.  **State Management:** Use `Zustand` for global state (coins, XP, upgrades).
2.  **Persistence:** Implement a custom `useLocalStorage` hook that syncs state to `localStorage` automatically.
3.  **Data Integrity:** Handle JSON serialization/deserialization safely.

## Key Instructions

- Create a `store.ts` file using Zustand.
- Create a `useLocalStorage.ts` hook that:
  - Reads from `localStorage` on mount.
  - Writes to `localStorage` on every state change.
  - Handles errors gracefully (e.g., if storage is full).
- Structure the data schema as simple JSON objects.

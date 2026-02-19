# State Management Flow

This project uses Pinia for centralized state management.

Key Responsibilities of taskStore:

- Store tasks array
- Add new tasks
- Delete tasks
- Toggle completion status
- Sync with localStorage

Why Pinia?

- Lightweight and modern
- Official Vue 3 state management solution
- Better TypeScript support

Data Persistence:

Tasks are saved using Quasar LocalStorage plugin.
On application load, tasks are retrieved from localStorage to restore previous state.

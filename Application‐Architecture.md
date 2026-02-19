# Application Architecture

The application follows a modular SPA structure.

Folder Structure:

src/
- components/ → Reusable UI components
- pages/ → Route-based task views
- stores/ → Centralized state management
- router/ → Route definitions

Architecture Pattern:

1. UI Components trigger actions
2. Actions update Pinia store
3. Store updates localStorage
4. UI re-renders reactively

State Flow:

Component → Pinia Store → localStorage → Reactive UI Update

The architecture ensures separation of concerns and scalability.

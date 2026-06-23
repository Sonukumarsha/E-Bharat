(# E-Bharat — Project Reflection & Repository)

## Repository URL

Final Git Repository URL: https://github.com/Sonukumarsha/ecommerce

## Reflections

Challenges:
- Managing hybrid state (Redux Toolkit + React Context) required careful planning to avoid re-render storms and inconsistent state.
- Real-time synchronization with Firebase introduced edge-cases (concurrent updates, inventory conflicts) that needed optimistic updates and rollback strategies.
- Ensuring accessibility and consistent responsive layouts across devices required iterative design and testing.

Key Learnings:
- Deepened understanding of modern React patterns (hooks, custom hooks, composition) and performance optimization techniques.
- Practical experience with Firebase services (Authentication, Firestore, Hosting) and secure token verification using the Admin SDK.
- Improved engineering practices: automated linting, modular architecture, and documentation workflows.

Next Steps:
- Implement server-side verification for admin operations (Firebase Admin SDK or a lightweight Node.js service).
- Replace any remaining client-side localStorage auth checks with token-verified ProtectedRoute components.
- Add end-to-end tests and accessibility audits (Cypress + axe) and automate Lighthouse reports in CI.

---

If you want, I can also append this summary to the main `README.md` or create a separate `REFLECTIONS.md` file—tell me which you prefer and I will update it.


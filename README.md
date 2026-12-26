# eventalogy-backend

Node.js / TypeScript backend API, MCP server, and Render deployment config for **Eventalogy**.

## Notes
- Split cleanly from `Eventalogy/eventology_backend/` along with `render.yaml` (`rootDir` removed since code sits at repo root).
- Firestore rules, indexes, and Firebase Hosting config (`firebase.json`, `.firebaserc`) live in **`eventalogy-app`** alongside `firestore.rules` and `build/web`.
- Excludes `node_modules/`, `dist/`, and local `.env` files.

## Local Development
```bash
npm install
npm run dev
```

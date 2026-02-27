## Cursor Cloud specific instructions

This is a Create React App (React 18) project called "bouncing-ball" — a purely client-side app with no backend. Standard CRA commands apply (see `README.md` and `package.json` scripts).

### Key commands

| Task | Command |
|------|---------|
| Dev server | `npm start` (port 3000) |
| Lint | `npx eslint src/` |
| Tests | `CI=true npm test -- --passWithNoTests` |
| Build | `npm run build` |

### Notes

- There are no test files in the repo; use `--passWithNoTests` to avoid a non-zero exit code from Jest.
- The floor element uses `rotateX(90deg)` CSS 3D transform; it may not be visible in all viewport sizes or when hardware-accelerated rendering is unavailable.
- No backend services, Docker, or external dependencies are required.

# Lab 2 TypeScript for the Browser — MboaChop Web

This is the complete final project state supplied with the IUC RIA practical materials for this lab. It includes the application source and checkpoint tests. Intermediate step snapshots, lecturer exercise overlays and deliberate broken examples are not included in this ready-to-run copy.

## Run on Windows (VS Code CMD terminal)

1. Open this folder in VS Code.
2. Run `npm ci` once to install the exact versions from `package-lock.json`.
3. Run `npm test` to run the lab checkpoint tests.
4. Run `npm run typecheck` to check TypeScript.
5. Run `npm run build` to create the production build.
6. Run `npm run dev` to start the local development server; open the URL printed in the terminal.

## GitHub

After testing, create an empty GitHub repository, then run these commands in this folder (replace the URL with your own repository URL):

```cmd
git init
git add .
git commit -m "Complete Lab 2 TypeScript for the Browser"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Do not commit `node_modules/` or `dist/`; the supplied `.gitignore` excludes generated files.

## Important

These folders are cumulative course milestones: Lab 2 continues Lab 1, and Lab 3 continues Lab 2. Keep each lab folder as a separate milestone/repository or commit the milestone before moving to the next one. The original student workbooks remain the authority for the required step-by-step learning tasks.

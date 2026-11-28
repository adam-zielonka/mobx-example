# Development

Use Node.js 24.22+ (24–26) and pnpm 12. The repository pins the verified package manager and runtime.

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm build
pnpm audit --audit-level=high
pnpm test
```

Pull requests run validation without deploying. Pages deployment is restricted to
the default branch. Dependabot checks compatible updates weekly; major updates
are reviewed separately.

## StackBlitz

StackBlitz currently auto-selects pnpm 8.15.6, which rejects a workspace without
`packages`, cannot read pnpm 12 lockfiles and does not meet this project's pnpm 12
engine requirement. `pnpm-workspace.yaml` therefore lists the root package, and
`.stackblitzrc` disables automatic installation and runs `npm install && npm run dev`,
as supported by
[StackBlitz project configuration](https://developer.stackblitz.com/platform/webcontainers/project-config).
npm installs a newer `@types/node` at the top level that this TypeScript cannot
parse, so `tsconfig.json` limits global types to `vite/client`. Local installs and
CI keep using pnpm and the lockfile.

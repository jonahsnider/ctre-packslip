# Contributing to ctre-packslip

## Set up the project

`mise install` reads the Node.js and pnpm versions from [package.json](package.json).

```sh
mise install
pnpm install
```

## Run checks

```sh
pnpm test
pnpm build
pnpm lint
pnpm format
pnpm knip
```

## Prepare a release locally

`pnpm plan` lists the versions the next workflow run would select.

Pass the corresponding `upstreamVersion` to `pnpm prepare-release`. This example
downloads and verifies Owlet 26.3.0, then writes the binaries and an unsigned
`release.toml` to `./dist/owlet`.

```sh
pnpm prepare-release -- --tool owlet --upstream-version 26.3.0 --out ./dist/owlet
```

Only the [GitHub Actions workflow](.github/workflows/sync.yml) signs and publishes
bundles. It skips existing bundles.

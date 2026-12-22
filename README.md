# ctre-packslip

Unofficial [Packslip](https://packslip.dev/) manifests for the closed-source
[CTR Electronics command-line tools](https://docs.ctr-electronics.com/cli-tools).
[mise](https://mise.jdx.dev/) downloads the binaries directly from CTR Electronics (CTRE).

## Install with mise

| Install in the current project                                                      | Installed command           |
| ----------------------------------------------------------------------------------- | --------------------------- |
| `mise use packslip:github.com/jonahsnider/ctre-packslip/owlet`                      | `owlet`                     |
| `mise use packslip:github.com/jonahsnider/ctre-packslip/corvus`                     | `corvus`                    |
| `mise use packslip:github.com/jonahsnider/ctre-packslip/phoenix-diagnostics-server` | `PhoenixDiagnosticsProgram` |
| `mise use packslip:github.com/jonahsnider/ctre-packslip/passerine`                  | `passerine`                 |
| `mise use packslip:github.com/jonahsnider/ctre-packslip/caniv`                      | `caniv`                     |

## Releases and verification

The [daily workflow](.github/workflows/sync.yml) selects the latest stable version
of each tool compatible with CTRE's current channel. It converts the fourth
version component to SemVer build metadata. For example, `1.1.1.0` becomes
`1.1.1+ctre.0`.

The workflow downloads each binary from CTRE and checks its MD5 and SHA-1
checksums against CTRE's [release index](https://redist.ctr-electronics.com/index.json)
over HTTPS. Packslip computes stronger digests, signs the manifest with this
repository's GitHub Actions identity, and verifies the bundle against the binaries.

Each manifest declares `attested_by = "repackager"`. CTRE provides
checksums but does not sign the manifest.

[GitHub releases](https://github.com/jonahsnider/ctre-packslip/releases) contain
only the signed Packslip bundles.

## Contributing

See the [contributing guide](CONTRIBUTING.md) for setup, checks, and local release preparation.

## Disclaimer

This project is not affiliated with or endorsed by CTR Electronics. CTRE product
names and trademarks belong to their respective owners.

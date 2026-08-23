# homebrew-tap

Shared Homebrew tap for DoiT CLIs.

## Usage

```bash
brew tap doitintl/tap
brew install pscli
```

Formulas in this tap are published automatically by each CLI's release
pipeline (via [goreleaser](https://goreleaser.com)'s `brews:` config) — do not
hand-edit files under `Formula/`.

## Formulas

- `pscli` — [doitintl/perfectscale-cli](https://github.com/doitintl/perfectscale-cli)

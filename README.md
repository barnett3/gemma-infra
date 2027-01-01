# Gemma infrastructure
[Open items](OPEN_ITEMS.md) tracks inventory gaps, site visits and maintenance.

Private repository for Gemma infrastructure records. Keep authoritative YAML in
`inventory/`, hypothetical changes and failures in `scenarios/`, and supporting
evidence in `docs/`. Local output belongs in `generated/`, which Git ignores.

Keep the reusable software checkout at `../infra-atlas`. Open
`../infra-atlas/infrastructure.code-workspace` in VS Code.

With Python 3.12+ and uv 0.14+, run these commands here.

```sh
uv sync --locked
uv run infra-atlas --version
uv run infra-atlas validate inventory/inventory.yaml
```

This project has its own environment and lockfile. The editable dependency picks
up Python source edits on the next invocation. Run `uv sync` after dependency or
package metadata changes and review any lockfile changes.

## Asset photos

Store originals in `docs/assets/<asset-id>/`. List each file under the asset's
`documents` using paths relative to this repository. For example, inside an asset
you could use the following entries.

```yaml
documents:
  - type: photograph
    file: docs/assets/example-001/label.png
  - type: photograph
    file: docs/assets/example-001/front.jpg
    default: true
```

Move the flag to change the preferred image. Omit it everywhere to use the first
photograph in YAML order. Keep photos containing identifiers private.

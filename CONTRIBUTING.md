# Contributing

## Add a new plugin to this marketplace

1. Create `plugins/<plugin-name>/` with `.claude-plugin/plugin.json` and any `commands/`, `agents/`, `references/` folders.
2. Add an entry to `.claude-plugin/marketplace.json`:
   ```json
   { "name": "<plugin-name>", "source": "./plugins/<plugin-name>", "description": "..." }
   ```
3. Add a README inside the plugin folder and a row in the root README.
4. Run `claude plugin validate .` before committing.

## Rules for all plugins

- Least privilege: list only the tools the plugin needs in `allowed-tools` / `tools`.
- Default to read-only. Anything that writes, runs code, or uses the network must be documented in the plugin README and SECURITY.md.
- Never commit secrets, tokens, personal paths, or email addresses.
- Bump `version` in `plugin.json` on every release and tag `vX.Y.Z`.

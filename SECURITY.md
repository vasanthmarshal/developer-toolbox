# Security

## Principles

- Plugins in this marketplace contain only Markdown prompts and JSON manifests. No scripts, no MCP servers, no network access in v1.
- ImpactLens is **read-only**: its tool allowlist is limited to file read/search and read-only git commands. It cannot write files, run builds/tests, or call the network.
- It is instructed to never open or print secrets (`.env*`, private keys, credentials) and to redact secret-looking values.

## Limitations (please read)

Plugins cannot enforce permission *deny* rules. The "do not read sensitive files" rule is a prompt instruction, not a hard sandbox. A tool allowlist does restrict writes and network, but `Read` can still open any file the model chooses. For hard protection, add deny rules to **your own** Claude Code settings (`~/.claude/settings.json` or project `.claude/settings.json`):

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(**/*.pem)",
      "Read(**/*.key)",
      "Read(**/id_rsa*)",
      "Read(**/id_ed25519*)",
      "Read(**/credentials*)",
      "Read(**/secrets*)",
      "Read(~/.aws/**)",
      "Read(~/.ssh/**)"
    ]
  }
}
```

Code content analyzed is sent to Anthropic's API as part of normal Claude Code use. Follow your organization's policy.

## Reporting a vulnerability

Use GitHub's **private vulnerability reporting**: Security tab of this repository, then "Report a vulnerability". Please do not open public issues for security problems.

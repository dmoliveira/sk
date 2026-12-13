---
title: sk · Local secrets on macOS
---

<section class="vault">
  <small>macOS Keychain · Rust CLI</small>
  <h1>Keep secrets<br>on your Mac.</h1>
  <p>Use <code>sk</code> to store, fetch and rotate credentials for your terminal, applications and local agents.</p>
  <a class="primary" href="#start-in-60-seconds">Get started ↓</a>
  <a href="{{ '/specs/cli-contract.html' | relative_url }}">CLI reference</a>
</section>

[Latest release](https://github.com/dmoliveira/sk/releases/latest) ·
[Project wiki](https://github.com/dmoliveira/sk/wiki) ·
[Support](#support)

## Start in 60 Seconds

1. Install: `brew tap dmoliveira/tap && brew install sk`
2. Store a secret: `printf '%s' "$KEY" | sk add -k OPENAI_API_KEY --stdin --force`
3. Read at runtime: `export OPENAI_API_KEY="$(sk get -k OPENAI_API_KEY)"`

## Security Center

- [Security guide](./security-for-ai-agents.md)
- [Agent FAQ](./agent-security-faq.md)
- [Checklist card](./agent-security-checklist.md)

## For AI Agents and ML Teams

- Keep secrets outside prompts and notebooks.
- Use environment-specific keys and least privilege.
- Rotate and revoke quickly after suspicious exposure.
- Redact traces/logs before sharing in PRs or chat threads.

## Popular Docs

- [CLI contract](./specs/cli-contract.md)
- [Release dashboard](./release.md)
- [Release checklist](https://github.com/dmoliveira/sk/blob/main/RELEASE.md)
- [Changelog](https://github.com/dmoliveira/sk/blob/main/CHANGELOG.md)
- [Support page](./support-the-project.md)
- [Pages plan](./plan/github-pages-site-map.md)

## Maintainer Commands

```bash
make ci
make release-snippet TAG=v0.2.1
./scripts/smoke.sh
```

## Support

- Stripe: [Support sk](https://buy.stripe.com/8x200i8bSgVe3Vl3g8bfO00)
- GitHub Sponsors: [@dmoliveira](https://github.com/sponsors/dmoliveira)

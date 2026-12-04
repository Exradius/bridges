# Exradius bridges

The integration layer of [Exradius](https://github.com/exradius/exradius): what connects a
work tracker to an installation. Exradius only runs agents; a bridge turns a ticket into a
task, relays the agent's questions and answers, and posts the result.

| folder | what |
|---|---|
| [`kit/`](kit) | `exradius-bridge-kit`, the Python library every bridge here is built on |
| [`jira/`](jira) | `exradius-jira`: Jira Cloud |
| [`github/`](github) | `exradius-github`: GitHub issues through a bot account |
| [`desk/`](desk) | Exradius Desk: a small task system of its own, with OpenID Connect sign-in |

Bridges speak only Exradius's public contracts, the integration API and the broker's
messages, and import nothing from Exradius itself. Each folder is its own Python project
with a README and its design note in `docs/`; the bridges depend on the kit by path.

## Develop

```bash
cd kit && uv run pytest
```

```bash
cd jira && uv run pytest
```

`github` and `desk` likewise. One kit test publishes to a real RabbitMQ and is skipped unless
`EXRADIUS_KIT_TEST_BROKER_URL` is set. Desk's frontend:

```bash
cd desk/web && npm install && npm run lint && npm test && npm run build
```

An image builds with the kit as a named build context:

```bash
cd jira && docker build --build-context kit=../kit -t exradius-jira .
```

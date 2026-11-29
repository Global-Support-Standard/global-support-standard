# Global Support Standard

One URL per webshop where any AI agent can get customer service done: orders, returns, deliveries, subscriptions.

- Site: https://globalsupportstandard.com
- Playground: https://globalsupportstandard.com/playground
- Get your shop ready: [Support Squad](https://supportsquad.ai/en?utm_source=github&utm_medium=referral&utm_campaign=gss-repo)

## How it works

An agent sends HTTPS requests and reads JSON. No SDK, no install.

```
GET  https://gss.supportsquad.ai/loket/{shop}/flows
POST https://gss.supportsquad.ai/loket/{shop}/flow/run
```

1. Ask what the shop can do. Every shop publishes the procedures it has switched on.
2. Start a procedure. The answer lists what the desk needs to know.
3. Send the answers. The shop's own rules decide the outcome. If something is missing, the answer lists the open questions. What only a person can decide goes to a person.

Behind the URL: the shop's policies, customer verification by order number plus a detail the customer knows, a preview and confirmation step for anything that moves money or goods, and one connection to the shop, the warehouse, the marketplaces and the subscription system.

## Timeline

Support Squad has been building this since 2023. The open specification followed in March 2026.

| Date | What |
|---|---|
| 2023 | Support Squad starts building. |
| 28 March 2026 | Launch of the open-source project: specification 1.0 published in this repository, with a reference implementation: a command-line client and a Python package. |
| 29 March 2026 | First commit of the hosted version. |
| 9 June 2026 | One plain URL per shop, with the shop's policies behind it. Also available as an MCP server. |
| 10 June 2026 | Flows: guided procedures with verification, uploads and human approval. |
| 14 July 2026 | The customer portal runs on the same API as the agents. |
| Autumn 2026 | In production. At the shops of multinational brands, over 97% of customer conversations are resolved without a person. |
| November 2026 | The command-line client and Python package are retired. |

## How this relates to the Personal Agent Protocol

The [Personal Agent Protocol](https://personalagentprotocol.org) (1.0, November 2026) standardises how a personal agent finds a company and identifies itself. It leaves open what the agent can do once it is inside. For a webshop, that part is what GSS provides: the procedures, the policy decisions and the actions.

## What is in this repository

This repository holds the specification and reference implementation of March 2026. They are kept as published, on the branch [`legacy-1.x`](../../tree/legacy-1.x):

- [`spec/overview.md`](../../blob/legacy-1.x/spec/overview.md): the specification
- [`docs/`](../../tree/legacy-1.x/docs): architecture, authorization, discovery, agent delegation
- [`protocols/`](../../tree/legacy-1.x/protocols): the format for resolution procedures

The hosted desk described above is developed by [Support Squad](https://supportsquad.ai) and is not in this repository. The Python package `global-support-standard` on PyPI is no longer maintained.

Shop names in the March specification, such as in the command examples, are illustrations only.

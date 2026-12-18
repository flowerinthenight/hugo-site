---
title: "Open-sourcing Jennah"
description: "2026-12-18"
categories: ["jennah", "oss", "ai", "agent"]
date: "2026-12-18"
tags: [jennah, oss, ai, agent]
weight: 1
---

<br>

A quick update on [Jennah](https://github.com/alphauslabs/jennah): we've open-sourced it under the Apache 2.0 license. It has been a few months since I last [wrote about it](/blog/2026-07-29-jennah-longmemeval/), and it has grown quite a bit since then. What started out as a unified memory store (execution logs, vectors, and bi-temporal graphs in one consistent store) has evolved into a full governance gateway and system of record for AI agents.

And we didn't open-source a watered-down version. The public repo includes the full core stack: unified agent memory, an application datastore for relational records sharing the same snapshot, cryptographic human approvals, scoped RBAC, the `jnh` CLI, the web console, and our Envoy v3 `ext_authz` governance gateway built for [agentgateway](https://github.com/agentgateway/agentgateway). Everything runs on a single PostgreSQL 16+ database (`pgvector` and `tsvector`) out of the box, with Google Cloud Spanner and YugabyteDB supported as first-class distributed SQL options. Running `make dev-up` brings up the whole local stack (Postgres, `agentgateway`, Dex OIDC, and the console) so you can poke around locally without signing up for anything.

Why open-source it? Two reasons, really. First, infrastructure that sits in the path of your agents' memory, tool calls, and approvals shouldn't be a black box; teams should be able to read the code and run it inside their own VPC if they need to. Second, I wanted the OSS repo to be the actual foundation we build on, not a separate branch that slowly drifts away. Our enterprise version and hosted service ([Jennah Cloud](https://jennah-app.alphaus.cloud/)) sit directly on top of the public repo as thin overlays and plugins. The enterprise side imports `github.com/alphauslabs/jennah` directly and hooks into extension seams for commercial and hosted concerns (billing, AWS Marketplace integration, and multi-tenant operations), while the core engine stays one and the same. That separation took some work to get right, and honestly it made the core codebase much cleaner for it.

If you're building with AI agents and tired of stitching together three databases, a gateway, and ad-hoc approval scripts, give it a look. The code is up on [GitHub](https://github.com/alphauslabs/jennah), the [docs](https://getjennah.alphaus.cloud/docs/) cover both local self-hosting and production setups, and if you'd rather not operate the control plane yourself, [Jennah Cloud](https://jennah-app.alphaus.cloud/) is there too.

And as always, issues, feedback, and PRs are very welcome.

<br>

Related blogs:

1) [A little something I've been building](/blog/2026-07-12-jennah-intro/)
2) [Jennah on LongMemEval: 95.6%](/blog/2026-07-29-jennah-longmemeval/)
3) This blog

<br>

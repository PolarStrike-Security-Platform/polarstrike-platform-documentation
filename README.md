---
description: "Learn what every technology of the PolarStrike Security Platform shares, and where to start on a new deployment."
tags: [Platform, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Platform overview

The platform is the Control Plane and the parts of the Console that Atlas, Forecast, Frontier, Keystone and the other technologies share: sign-in, your account, tenants, users and roles, identity providers, Nodes and Indexers, settings and secrets, notifications, approvals, the License, the audit trail and the Vela assistant. Platform administrators use it to run the deployment. Tenant administrators use it to manage the people and the hosts of their tenant. Everyone meets it when they sign in, switch tenant, read a notification or decide an approval.

1. **Node collects.** A Node is a host that runs the roles its Node Policy gives it, such as the Atlas collector or the Keystone scanner, and sends Telemetry.
2. **Indexer stores.** An Indexer keeps the Indexes of Atlas or of Forecast, and answers searches over them.
3. **Technology analyzes.** Each technology works on that data: Detection Rules, hunts, scans, intelligence.
4. **You act.** Alerts, cases, investigations and approvals reach the people who handle them, in the Console.

Underneath, the Control Plane decides who may do what, which Node runs which roles, and what the License allows. Nodes and Indexers join it with an enrollment token, one per host or one for many hosts, and then prove who they are with their own certificate. See [How enrollment works](concepts/how-enrollment-works.md).

## Start here

| You want to | Read |
| --- | --- |
| Download the Control Plane or another component | [Download the software](download-software.md) |
| Install the Control Plane | [Install the Control Plane](infrastructure/install-the-control-plane.md) |
| Install a Node, an Indexer or the scanner without the Console | [Install a component by hand](infrastructure/install-by-hand.md) |
| Repair something that does not run | [Repair or recover an installation](infrastructure/repair-or-recover-an-installation.md) |
| Protect yourself against a loss | [Back up, restore and move a component](infrastructure/back-up-and-move.md) |
| Know whether a security problem affects your version | [Read security advisories](read-security-advisories.md) |
| Set up a new deployment, step by step | [Getting started](getting-started.md) |
| Check what you need before you start | [Before you begin](before-you-begin.md) |
| Find your way around the Console | [Console layout and navigation](concepts/console-layout.md) |
| Understand tenants and Platform administration | [Tenants and scopes](concepts/realms-and-scopes.md) |
| See what the technologies do together | [Features across technologies](cross-product-features.md) |

## How this space is organized

| Group | Covers |
| --- | --- |
| Sign in and your account | The first administrator, signing in, password reset, two-step sign-in, your profile and preferences, your sessions |
| Tenants | Switching between tenants and Platform administration, creating, offboarding and deleting tenants |
| Identity and access | Who has access, users, groups, roles, OIDC, SAML, LDAP, SCIM, API keys, service accounts, access reviews |
| Infrastructure | Installing the Control Plane, Nodes and Indexers, Node Policies, updates, changes, repairs, backups, removals, replicas, Smart LLM Pools |
| Administration | Configuration, the Security Policy, scoped settings, secrets, email, integrations, the License, jobs, the audit trail, content packs |
| Notifications, approvals and Vela | The notification center, preferences, broadcasts, the approvals inbox, the assistant |
| Reference | Services, folders and ports, the commands on a host, Permissions, Node roles, data tables, notification content, error codes, the API |

## Next steps

- [Getting started](getting-started.md)
- [Console layout and navigation](concepts/console-layout.md)
- [StrikeQL](/docs/strikeql)
- [Vela](/docs/vela)

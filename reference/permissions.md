---
description: "Look up the platform permissions that gate each Console area, the actions they allow, and the built-in roles."
tags: [Platform, Reference, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Permissions

A permission names one action on one resource, written as the resource, a colon, and the action, for example `users:read`. This page lists the platform permissions by Console area and the built-in roles. **Identity & Access**, **Permissions** shows the complete catalog of your deployment, those of the technologies included, with each permission's **Domain**, **Risk** and what it governs.

The permissions of a technology are listed in its own documentation.

## Identity and access

| Permission | Allows |
| --- | --- |
| `users:read` | View users and the Access overview |
| `users:create` | Create users |
| `users:update` | Edit users, reset passwords and two-step sign-in, clear lockouts, force a password change, end sessions, enable users |
| `users:disable` | Disable users |
| `users:delete` | Delete users |
| `groups:read`, `groups:manage` | View groups; create and delete them, change their members and the groups of a user |
| `roles:read`, `roles:manage` | View roles; create, edit and delete custom roles |
| `role_bindings:manage` | View and change the roles of users and groups |
| `permissions:read` | View the permission catalog |
| `realms:read` | View tenants |
| `realms:create` | Create tenants |
| `realms:update` | Edit the selected tenant |
| `realms:disable` | Suspend tenants and open them again |
| `realms:delete` | Offboard tenants, bring them back and delete them for good, record host wipe attestations |
| `integrations:oidc:read`, `integrations:ldap:read`, `saml:read` | View OIDC, LDAP and SAML providers, and the runs of a directory |
| `integrations:oidc:manage`, `integrations:ldap:manage`, `saml:manage` | Manage OIDC, LDAP and SAML providers |
| `scim:read`, `scim:manage` | View and manage SCIM clients, tokens and bindings |
| `api_keys:read`, `api_keys:create`, `api_keys:rotate`, `api_keys:revoke` | View, create, rotate and delete API keys |
| `service_accounts:read`, `service_accounts:create`, `service_accounts:update`, `service_accounts:disable`, `service_accounts:delete` | View, create, edit, disable and delete service accounts |
| `access_review:read`, `access_review:manage` | View access reviews; start campaigns |
| `conflicts:settle` | Choose between two values after two buildings were joined. Platform administrators have it and can give it to a role. Tenant administrators do not have it by themselves. |

## Infrastructure

| Permission | Allows |
| --- | --- |
| `nodes:read`, `nodes:manage` | View Nodes, Node Policies and Node groups; enroll, change, revoke and remove them |
| `policies:activate` | Publish Node Policies and run staged rollouts |
| `indexers:read`, `indexers:manage` | View Indexers; enroll, rename and decommission them |
| `indexers:enroll` | Create and revoke Indexer enrollment and uninstall tokens |
| `indexers:configure` | Assign a policy to an Indexer |
| `indexers:drain` | Drain and resume Indexer ingestion |
| `indexers:identity:manage` | Revoke and rotate Indexer identities |
| `indexers:storage_key:rotate` | Rotate an Indexer storage key |
| `indexers:verify` | Request integrity audits |
| `indexer_policies:read`, `indexer_policies:manage`, `indexer_policies:activate` | View, edit, publish and assign Indexer Policies |
| `indexer_groups:read`, `indexer_groups:manage` | View and manage Indexer groups |
| `updates:read`, `updates:manage` | See the version and the update of Nodes and Indexers; update them now, and restart their computers. For the updates of the whole platform `control_plane:read` and `control_plane:manage` are needed too |
| `releases:read`, `releases:manage` | View and publish installers |
| `backup:read` | See when backups were made and where they go. Only for the platform |
| `backup:manage` | Choose where the backups go and make a recovery code. Only for the platform |
| `backup:fetch` | Fetch the newest backup file. Give it to the API key of the computer that fetches the backups, and nothing else. Only for the platform |
| `backup:bring_back` | Look into a backup and bring one thing back. A person of a tenant reaches only this tenant |
| `control_plane:read`, `control_plane:manage` | View and change **Configuration**, **Control Planes** and **Linked deployments** |
| `llm:read`, `llm:manage` | View and manage **Smart LLM Pools** |

## Administration

| Permission | Allows |
| --- | --- |
| `settings:read`, `settings:update` | View settings; set scoped values and the default application |
| `settings:security:manage` | Save the tenant Security Policy |
| `settings:cross_realm` | Set scoped values for another tenant |
| `secrets:read`, `secrets:manage` | View, add, rotate and revoke secrets |
| `crypto:rotate` | Rotate the secret wrapping and attestation keys, in Platform administration |
| `telemetry:read`, `telemetry:manage` | View the syslog servers and what waits for them; add, change, test and delete them |
| `telemetry:spool:read` | View what waits for all tenants, in Platform administration |
| `integrations:read` | View the connections of the tenant |
| `integrations:catalog:read` | View the integrations **Marketplace** |
| `integrations:install`, `integrations:configure`, `integrations:disable`, `integrations:test`, `integrations:delete` | Add, edit, disable, test and remove integrations |
| `smtp:manage` | Open **Email (SMTP)**; read and save the mail accounts |
| `licenses:read`, `licenses:manage` | View **Licensing**; import and revoke License documents at platform scope |
| `jobs:read`, `jobs:manage`, `jobs:cross_realm` | View, queue and cancel jobs; reach other tenants |
| `monitoring:read` | View Control Plane background workers, in Platform administration |
| `packs:read`, `packs:manage` | View and manage content packs |
| `audit:read` | Read audit records |

## Notifications, approvals and Vela

| Permission | Allows |
| --- | --- |
| `notifications:read`, `notifications:manage` | List notifications; mark and dismiss them |
| `notifications:broadcast` | Send and retract broadcasts |
| `notifications:compose` | Upload notification images |
| `vela:use` | Ask Vela questions, and decide changes Vela staged for you |
| `vela:runs:read` | Read every Vela run in the tenant |

Each kind of approval request names its own permissions, one to see it and one to decide it. See [Request kinds](../approvals/decide-a-request.md#request-kinds).

## Built-in roles

| Role | What it is for | Risk |
| --- | --- | --- |
| **Platform administrator** | Every permission, platform-wide: every tenant, identity, licensing, deployment settings and every technology. The only role held platform-wide. | Critical |
| **Tenant administrator** | Every permission inside its own tenant: members and roles, sign-in settings, technologies and their configuration. Nothing platform-wide. | High |
| **Security engineer** | Builds and runs detection in its tenant: Detection Rules, Node Policies, Security Policies, Nodes, Indexers, Indexes, Data Views, integrations, packs, dashboards, saved searches and the settings of the technologies. No identity, roles, licensing or tenant settings. | High |
| **Security analyst** | Investigates and responds in its tenant: search, alerts, cases, investigations and triage, with read access to intelligence, findings and dashboards. Changes no configuration. | Medium |

Built-in roles cannot be edited, and an update can give them more permissions or fewer. Clone one to make an editable copy. An update never adds a permission to a custom role. See [Create a custom role](../identity/create-a-role.md).

## Next steps

- [Tenants and scopes](../concepts/realms-and-scopes.md)
- [Assign a role](../identity/assign-a-role.md)
- [Error messages and codes](error-codes.md)

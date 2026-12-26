---
description: "Look up the Node roles each technology provides and which technologies can share one host."
tags: [Platform, Reference, Nodes, Node Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Node roles

A Node runs the roles its Node Policy holds. Each role belongs to a technology and is offered only while the License covers it. The Control Plane checks the roles when a policy is saved, when a Node enrolls, and again on the Node.

## Roles you can choose

| Role | Technology | What it does | Where its settings are |
| --- | --- | --- | --- |
| collector | Atlas | Collects Telemetry from the host and its sources. | The **Atlas** tab of the Node Policy |
| scanner | Keystone | Scans code, files and systems for cryptographic assets and posture. | The **Keystone** tab |
| gateway | Frontier | The inline point that AI traffic passes through and that enforces the Security Policy. | **Frontier**, **Gateway** |
| engine | Frontier | Inspects requests and answers and returns a verdict. | **Frontier**, **Engine** and **Detection models** |
| executor | Polaris | Runs investigation and response actions. | The **Polaris** tab |

In the Node Policy you choose technologies, not single roles: the card of a technology includes all its roles. See [Create and publish a Node Policy](../infrastructure/publish-a-node-policy.md#create-the-policy).

## Which technologies can share a host

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-role-compatibility-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-role-compatibility.webp" alt="The Role compatibility matrix showing which technologies can share one host"></picture><figcaption><p>Role compatibility</p></figcaption></figure>

In the Create node policy sheet, **Compatibility** opens **Role compatibility**: a check mark where two technologies can run on one host, a cross where they cannot. A card that cannot join the ones you included says **Not with** and the name of the one that blocks it.

| Technology | Cannot share a host with |
| --- | --- |
| Frontier | Polaris |
| Polaris | Frontier |
| Atlas | None: Atlas runs beside all others |
| Keystone | None: Keystone runs beside all others |

For example, one Node can run collector, scanner, gateway and engine. Another can run collector, scanner and executor.

## Control Planes

A Control Plane is not a Node and takes no Node role. Control Planes join through **Administration**, **Control Planes**. See [Several Control Planes](../infrastructure/control-planes.md).

Tamper protection is not a role either: it is a setting in the Node Policy.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Two technologies cannot run on the same Node | You included technologies that cannot share a host. | Remove one, or put them on two hosts with two policies. |
| The card of a technology is missing | The License does not cover it, or it is not part of this Control Plane. | Check the License. See [Troubleshoot licensing](../troubleshooting/troubleshoot-licensing.md). |
| A role is refused as unknown or listed twice | The policy names a role this Control Plane does not know, or names one twice. | Choose the technologies of the policy again and save. |

## Next steps

- [Create and publish a Node Policy](../infrastructure/publish-a-node-policy.md)
- [Enroll a Node](../infrastructure/enroll-a-node.md)
- [Features across technologies](../cross-product-features.md)

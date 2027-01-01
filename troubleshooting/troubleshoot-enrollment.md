---
description: "Find the cause when a Node or an Indexer does not enroll, does not connect, or reports degraded health after enrollment."
tags: [Platform, Troubleshooting, Enrollment, Nodes, Indexers]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Troubleshoot enrollment

Find the state or message the Add Node or Add Indexer sheet shows, or the symptom on the Nodes list, then follow the fix. See [How enrollment works](../concepts/how-enrollment-works.md) for the sequence.

| You want to | Read |
| --- | --- |
| Get the sheet to create a token | [Before the sheet creates a token](#before-the-sheet-creates-a-token) |
| Know what the sheet waits for | [While the sheet waits](#while-the-sheet-waits) |
| Recover an enrollment that stopped | [Enrollment needs attention](#enrollment-needs-attention) |
| Understand what the host itself says | [On the host](#on-the-host) |
| Fix a Node that enrolled but is not healthy | [After enrollment](#after-enrollment) |
| Read why the Control Plane refused a Node that has joined | [When the Control Plane refuses a request](#when-the-control-plane-refuses-a-request) |

## Before the sheet creates a token

| You see | Why | What to do |
| --- | --- | --- |
| **No published policy with Node roles** | No active Node Policy has published roles that the License covers. | Create and publish one. See [Create and publish a Node Policy](../infrastructure/publish-a-node-policy.md). |
| "active policies are not listed" | A policy is listed only when its roles are published and the License covers each of them. | Publish the roles, or extend the License. |
| **No Node package is published**, or the same for an Indexer | The Control Plane has no package for it. The Atlas Indexer and the Forecast Indexer have one each. | Publish it. See [Publish installer artifacts](../infrastructure/publish-installers.md). |
| "You have read-only access to nodes." | You lack the permission to manage Nodes. | Ask for a role that grants it. See [Permissions](../reference/permissions.md). |
| **Token issuance was not confirmed.** | The request for the token did not come back. | Check **Enrollment Tokens** for a new token, then select **Retry issuance**. |
| "A token for many hosts enrolls at least two Nodes." | **Many hosts** needs a count of two or more. | Enter the number of hosts, or choose **One host**. |
| "Enter one address or CIDR range per line, such as 10.20.0.0/16." | An entry in **Allowed networks** is not an address or a range. | Fix or remove the entry. |

## While the sheet waits

| You see | Why | What to do |
| --- | --- | --- |
| "Waiting for the host to use this enrollment token." | The join command has not reached the Control Plane yet. | Check that the command ran, and that the host reaches the address the sheet names on port 8443. |
| "Identity issued. Waiting for this component's authenticated heartbeat." | The host enrolled but has not yet been heard with its new identity. | For a Node, check the service on the host, and that the host reaches the Control Plane on port 8453. For an Indexer, check its service, and that every Control Plane reaches its port: 8444 for Atlas, 8445 for Forecast. |
| "The enrollment outcome is not yet confirmed." | The host has used the token, and its identity is not there yet. For an Indexer, the Control Plane has to reach it first. | Keep the first installation attempt. Do not start another until the status settles. For an Indexer, [open its port](../infrastructure/enroll-an-indexer.md#open-the-port-of-the-indexer) for the Control Plane. The sheet goes on by itself. |
| "3 admitted hosts are still finishing." under the count of Nodes enrolled | A **Many hosts** token is in use. Hosts that took a use and have not finished keep retrying with the same token. | Nothing, while the count grows. A host that never finishes needs its service and its route to the Control Plane checked. |

## Enrollment needs attention

<figure><picture><source srcset="../.gitbook/assets/platform-ops-enrollment-attention-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-enrollment-attention.webp" alt="The Add Node sheet showing Enrollment needs attention because the token expired before the host used it, with the New token button"></picture><figcaption><p>Enrollment needs attention</p></figcaption></figure>

The sheet stops waiting when the enrollment can no longer finish by itself.

1. **Enrollment needs attention**: the reason, under the heading. The table below lists each one.
2. **New token**: creates a new token and a new join command when the old token can no longer be used. Run the new command on the host.

| You see | Why | What to do |
| --- | --- | --- |
| The token expired without an issued identity | The host did not use the token within its hour. | Select **New token** and run the new command. |
| The token was revoked without an issued identity | Someone revoked the token on **Enrollment Tokens**. | Select **New token** and run the new command. |
| The Control Plane refused the host, with the reason and the fix | For example, an Indexer is to keep a copy, and there is none whose records it could copy. | Follow the fix the sheet shows, then select **New token**. |
| "More than one identity is linked to this token." | A one-host token was used more than once. | Review the token's enrollment history on **Enrollment Tokens**. |
| "This token expired." or "This token was revoked." with the enrolled count | A **Many hosts** token ended before every host enrolled. | Select **New token** and deploy it to the hosts that are missing. |
| "The issued identity is no longer active." | The identity was revoked after enrollment. | Review the Node, then enroll the host again with a new token. |

## On the host

The command and setup end with one sentence that says what happened and what to do. Ask for the state of an installed component at any time. The example is for a Node; the others are under [Setup commands](../reference/commands.md#setup-commands).

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup status
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" status
```
{% endtab %}
{% endtabs %}

| The host says | Why | What to do |
| --- | --- | --- |
| The Control Plane did not accept the token | The token is wrong, expired, revoked or used up, or the host is outside of its **Allowed networks**. The host is not told which, so a stranger learns nothing about the token. | Check the address of the host against the networks of the token. Then run the same command again, or a new one from the sheet. |
| This Node still waits for the answer to an enrollment with another token | An earlier run reached the Control Plane, but its answer never came back. The Control Plane may already have issued an identity, so the host keeps that attempt. | Run the earlier command again. It finishes the enrollment. |
| The Control Plane already accepted this Node | The answer came, but the enrollment did not end. | Run the same command again. It finishes. |
| The license does not allow this Node | The License does not cover a role of its Node Policy. | Extend the License or take the role out of the policy, then run the same command again with the same token. |
| The certificate is not trusted | The Control Plane has a private authority, and an installation by hand did not name its file. | Name the file with `--ca-file`, with `CAFILE` for an MSI without questions, or with `ca_file` in the answer file. In the windows of the MSI, select **Choose certificate file...** on the page **Connect to the Control Plane** and choose it. The join command brings it by itself. |
| A small window of the MSI says "Enter both the Control Plane address and the enrollment token, or neither." | On the page **Connect to the Control Plane**, only the address or only the token is filled in. **Next** does not go on with one of the two. | Select **OK**. Then enter both values, or empty both to install now and join later. |
| The certificate is not valid at this moment | The clock of the host or of the Control Plane is wrong. | Set the date and the time on both, then run the command again. |
| What answers does not prove that it is the Control Plane of the settings | An Indexer knows its Control Plane by the fingerprint. The fingerprint or the address is wrong, or a proxy in between opens the connection. The token was not sent. | Compare both with the sheet. When a proxy is in between, see [Put a proxy in front of the Console](../infrastructure/install-the-control-plane.md#put-a-proxy-in-front-of-the-console). |
| The Control Plane cannot be reached | A firewall or a proxy is in between, or the name of the Control Plane is not known on the host. With several Control Planes, none of them answered, and the host gives the reason for each. | Open port 8443 from the host to every Control Plane, for a Node port 8453 too, and check the names. |
| The address of the Indexer is local | The Indexer would tell the others an address that only its own host can reach. | Give the address that Nodes and the Control Plane use, with `--public-address`, with `PUBLICADDRESS` for an MSI, or with `public_address` in the answer file. |
| The Indexer keeps the records of another technology than the token is for | It joined before as an Atlas Indexer, and the token is for Forecast, or the other way round. | Make a token for the technology of this Indexer. |
| The Indexer takes new records, and the token is for one that keeps a copy, or the other way round | It joined before, and what it does never changes. | Make a token with the same choice under **What it does** as the first time. Or install the Indexer anew with an empty folder. |
| There is no Indexer whose records this one could copy | It would be the first Indexer of this technology in the tenant. | Add one that takes new records first. |
| The Indexer was removed, and the others went on without it | Its folder still holds its old records. | Empty the folder of its records, and let it join as a new one. See [Remove an Indexer](../infrastructure/manage-an-indexer.md#remove-an-indexer). |
| The Indexer belongs to another tenant already | Its key is known in another tenant. | Install it anew with an empty folder. |
| This component has joined before, so the token is not used | The host still has its identity, also when somebody removed it in the Console. | Nothing, when the component works. To join again with a new token, run `polarstrike-setup enroll --token-stdin`. See [Join again](../infrastructure/change-an-installation.md#join-again). |
| The command names two tokens | `--token-file` and `--token-stdin` were given together, or two different files. | Give the token once. Nothing was changed, and no token was used. |
| The Indexer is in the Console with a number behind its name, such as `logs-01-2` | Another Indexer of the tenant has this name already. | Nothing, or select **Rename** on its page. |
| Another installation is running | A second installation, or the package manager, works on this host. | Wait until it is done, then run the command again. |
| The computer must restart | Windows has files in use, or another installation waits for a restart. | Restart, then run the same command again. |

When a component is installed but has not joined, its service is off. Enroll it with a new token: see [Join later](../infrastructure/install-by-hand.md#join-later). For everything else on the host, see [Repair or recover an installation](../infrastructure/repair-or-recover-an-installation.md).

## After enrollment

| You see | Why | What to do |
| --- | --- | --- |
| Status **Offline** | The Control Plane has had no heartbeat from the Node for several intervals. | Check the service on the host, and its route to the Control Plane on port 8453. |
| Health **Degraded** | A configuration error or drift, a part of the policy that failed, or a certificate that expired or is overdue for renewal. | Open the Node's page and read its **Health** and **Configuration**, and **Identity & certificate** under **Operations**. See [Manage a Node](../infrastructure/manage-a-node.md). |
| **Policy application** reads **Awaiting policy** | The Node has not loaded every part of its policy yet. | Select **Reload config** in the Node's **Operations** section. |
| A **Node health** banner above the list | Nodes are offline, degraded, of unknown health, drifted, or have certificate problems. | Sort the list by **Health** to find them, then open each one. |
| The Node's identity is revoked | Its access was revoked. | [Join the host again](../infrastructure/change-an-installation.md#join-again) with a new token. |

## When the Control Plane refuses a request

A Node that has joined keeps asking the Control Plane, for example for its settings. When the Control Plane refuses a request as not valid, the Node does not get what it asked for and tries again. Until then it works with what it has.

The reason is written down in two places:

- **On the Control Plane**: the record `CP-3045`, **A request of a Node, an Indexer or another Control Plane was refused as not valid**. The sentence in the record gives the reason.

| The sentence names | What to do |
| --- | --- |
| Another version on one of the two sides | Update the older side. See [Update Nodes, Indexers and the Control Plane](../infrastructure/update-software.md). |
| Something that is saved on the Control Plane for the component and cannot be used | Correct what the sentence names. |

A setting of an earlier version in a saved Node Policy or Indexer Policy is no such reason. The Control Plane leaves it out when it sends the settings. See [A policy from an earlier version](../infrastructure/publish-a-node-policy.md#a-policy-from-an-earlier-version).

To search for a record by its code, see [Find a code](../reference/platform-records.md#find-a-code).

## Next steps

- [Enroll a Node](../infrastructure/enroll-a-node.md)
- [Deploy Nodes at scale](../infrastructure/deploy-nodes-at-scale.md)
- [Enroll an Indexer](../infrastructure/enroll-an-indexer.md)
- [Manage enrollment and uninstall tokens](../infrastructure/manage-tokens.md)
- [Commands and exit codes](../reference/commands.md)
- [Services, folders and ports](../reference/services-folders-and-ports.md)

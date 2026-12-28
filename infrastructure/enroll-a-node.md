---
description: "Enroll a host as a Node: choose its Node Policy and package in Add Node, run the join command on the host, and wait until the Node connects."
tags: [Platform, Infrastructure, Nodes, Enrollment]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Enroll a Node

A Node is a host that runs the roles of its Node Policy: it collects Telemetry, scans, guards AI traffic or runs investigation actions. **Add Node** prepares a one-time token and a join command for the host, and the Node exists only once the host connects with that token.

This page enrolls one host. To enroll many hosts with one token from Intune, Configuration Manager, Ansible, cloud-init or a golden image, see [Deploy Nodes at scale](deploy-nodes-at-scale.md). For a host that cannot download from the Control Plane, see [Install by hand](install-by-hand.md).

## Before you begin

- A published Node Policy whose roles are all licensed. Add Node lists only those. See [Create and publish a Node Policy](publish-a-node-policy.md).
- A published Node package for the host's operating system. See [Publish installer artifacts](publish-installers.md).
- Root or Administrator access to the host, and a network path from the host to the Control Plane on port 8443 and port 8453. See [How enrollment works](../concepts/how-enrollment-works.md).
- A host that fits. See [Before you begin](../before-you-begin.md).

## Choose the policy and the package

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-node-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-node.webp" alt="The Add Node sheet with a Node Policy and Node group chosen, One host selected, and the operating system, package and version of the host"></picture><figcaption><p>Add Node: placement and package</p></figcaption></figure>

Open **Infrastructure**, **Nodes** and select **Add Node**. The sheet opens on the right.

1. **Node policy (required)**: choose the published Node Policy the host will run. Its roles become the Node's roles. A policy is missing from the list when the License does not cover one of its roles; the sheet says how many are hidden.
2. **Node group (optional)**: keep **Default group** to let the Control Plane place the Node, or choose a group. The Node joins it at enrollment. See [Group Nodes](group-nodes.md).
3. **Hosts**: keep **One host**. **Many hosts** makes one token for many hosts instead; see [Deploy Nodes at scale](deploy-nodes-at-scale.md).
4. **Operating system**: Linux or Windows. A system with no published package shows "(not published)".
5. **Package**: the package format, such as a DEB package, an RPM package, a tar.gz archive, a ZIP archive or the MSI installer. Choose DEB for Debian and Ubuntu, RPM for Red Hat, Fedora and SUSE, and the MSI or the ZIP archive for Windows. The tar.gz archive is for a Linux without these package managers.
6. **Version**: the published version and architecture. The sheet starts at the newest one.

**Name (optional)** sets how the Console shows this Node. Left empty, it is the name of the host.

As soon as the policy and a package are chosen, the sheet creates the token by itself: one use, valid for one hour. Changing the policy or the group replaces the token. Changing the operating system, package or version only changes the command.

A Gateway Node forwards AI traffic to the routes of its Node Policy, so there is nothing to enter here for it. Set its upstream providers in the policy's **Frontier** tab, **Gateway**, **Routes**, before or after enrollment. See [Create and publish a Node Policy](publish-a-node-policy.md).

{% hint style="info" %}
When no Node package is published, the sheet shows **No Node package is published** with a link to **System**, **Software**. Publish one there, then come back.
{% endhint %}

## Run the join command and wait

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-node-command-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-node-command.webp" alt="The lower part of the Add Node sheet: the one-time enrollment token, the package download, the join command to copy and the wait for the Node to connect"></picture><figcaption><p>Add Node: join command and wait</p></figcaption></figure>

1. **Show enrollment token**: shows the one-time token. It is a secret, shown once, and the join command already includes it. You need it on its own only for the window of the MSI installer.
2. **Download DEB package 0.1.0**: downloads the chosen package, for a host that installs it by hand. The label names the package and version you chose.
3. **Copy command**: copies the join command. Run it on the host in a root shell on Linux, or in PowerShell as Administrator on Windows. The command downloads the package from the Control Plane, checks its fingerprint, installs it and enrolls the host with the token. It brings the certificate authority of the Control Plane with it, so there is no file to copy first. With [several Control Planes](control-planes.md), it names the leader and every replica and asks the next one when one is silent.
4. **Waiting for Node to connect…**: the sheet checks every few seconds. Under it, the sheet names the address the host must reach.
5. **Cancel**: closes the sheet and removes the unused token. After the Node has connected, the button reads **Close** and closing keeps the enrollment.

When the download stops halfway, run the same command again: it goes on where it stopped. On a host whose Node has already joined, the command changes nothing and does not use the token. To join such a host again, for example after its access was revoked, see [Join again](change-an-installation.md#join-again). On a host where the Node is installed but has not joined, it only enrolls the Node.

For the MSI installer, open the downloaded MSI on the host and copy the values that the sheet lists into the page **Connect to the Control Plane**: the **Control Plane address** and the **Enrollment token**. When the Control Plane has a private certificate authority, download its file from the sheet and save it on the host. Then select **Choose certificate file...** under **Certificate authority file, only for a private one** and choose the file in the dialog of Windows. The field shows the path of the chosen file, and you type no path. With only the address or only the token, **Next** opens a small window that says why it does not go on. See [Install an MSI](install-by-hand.md#install-an-msi).

Or run the command that the sheet shows under the values, in the folder of the MSI: it brings everything itself. Keep the sheet open while it installs.

When the Control Plane has its own address for Nodes and Indexers, the sheet shows only the command, because the window of the MSI does not ask for this address.

When the Control Plane has issued the Node's identity and received its first heartbeat, the sheet shows **Node enrolled!** and "It is now visible in the Nodes list." Select **Done**.

{% hint style="warning" %}
When the address under **Waiting for Node to connect…** is this machine's own, such as a loopback address, the sheet warns **Only this machine reaches this address**. To enroll another host, open the Console at the Control Plane's own address and add the Node from there.
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Nodes** | `nodes:read` |
| Add a Node | `nodes:manage` |

Permissions are listed on **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Enrollment needs attention** with "The Control Plane confirmed this token expired without an issued identity." | The host did not use the token within the hour. | Select **New token**, copy the new command and run it again. |
| **Enrollment needs attention** with "The Control Plane confirmed this token was revoked without an issued identity." | The token was revoked, for example on **Enrollment Tokens**. | Select **New token**. |
| The host says that the license of the platform does not allow this Node | The License does not cover a role of its Node Policy. | Extend the License, or take the role out of the policy, then run the same command again. See [Troubleshoot licensing](../troubleshooting/troubleshoot-licensing.md). |
| "More than one identity is linked to this token." | A one-host token was used more than once. | Review the Nodes that enrolled with it on **Enrollment Tokens** before you continue. |
| "Identity issued. Waiting for this component's authenticated heartbeat." stays | The host enrolled but cannot send its heartbeat to the Control Plane. | Check that the host reaches the Control Plane on port 8453, then wait. |
| The command on the host ends with a sentence | The host itself found the problem, such as a wrong clock or a host that is too old. | Do what the sentence says, then run the same command again. See [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md). |
| The policy you need is not listed | It is not published, or the License does not cover one of its roles. | Publish the policy, or check the License. |

See [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md) for every state.

## Next steps

- [Deploy Nodes at scale](deploy-nodes-at-scale.md)
- [Manage a Node](manage-a-node.md)
- [Group Nodes](group-nodes.md)
- [Manage enrollment and uninstall tokens](manage-tokens.md)

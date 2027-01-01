---
description: "Enroll an Indexer for Atlas or Forecast: choose which one and what it is for, run the join command on the host, and wait until the Indexer connects."
tags: [Platform, Infrastructure, Indexers, Enrollment]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Enroll an Indexer

An Indexer stores and searches the Indexes of one technology: an Atlas Indexer holds security Telemetry, Security Events and detections, a Forecast Indexer holds intelligence sources, observations and activity. The logs, measurements and audit records of the platform itself lie on Atlas Indexers, or on Forecast Indexers in a tenant without Atlas. **Add Indexer** prepares a one-time token and a join command, and the Indexer exists only once the host connects with that token.

## Before you begin

- A License for Atlas or Forecast. See [Licensing states](../concepts/licensing-states.md).
- A published package of this Indexer for the host's operating system. The Atlas Indexer and the Forecast Indexer have a package each. See [Publish installer artifacts](publish-installers.md).
- Root or Administrator access to the host, and a network path from the host to the Control Plane on port 8443. The host needs it to download the package and to join. See [How enrollment works](../concepts/how-enrollment-works.md).
- An open port on the host, because Nodes and the Control Plane connect to the Indexer. Setup opens it in the firewall of Windows. On Linux, open it yourself: [Open the port of the Indexer](#open-the-port-of-the-indexer).
- A host chosen for it. Each Indexer serves only the tenant whose token it joins with, and a host runs one Indexer of each kind. See [Plan your Indexers](plan-your-indexers.md).

## Choose Atlas or Forecast

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-indexer-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-indexer-menu.webp" alt="The Add Indexer menu with Atlas Indexer and Forecast Indexer"></picture><figcaption><p>Choose the Indexer</p></figcaption></figure>

Open **Infrastructure**, **Indexers** and select **Add Indexer**. Under **Which Indexer?**:

1. **Atlas Indexer**: for security Telemetry, Security Events and detections.
2. **Forecast Indexer**: for intelligence sources, observations and activity.

When the License covers only one of them, the button names it, for example **Add Atlas Indexer**, and opens the sheet at once. This is fixed from the Indexer's first connection and cannot change later.

## Choose what it is for

Under **What it does**, the sheet asks what the new Indexer does, and the token carries the answer:

| Choice | What the Indexer does |
| --- | --- |
| **Take new records** | It shares the new records with the other Indexers of the same technology. The first Indexer of a tenant always does this. |
| **Keep a copy** | It takes no new records and keeps a copy of everything that the others hold, so searches find it also while they are away. Its disk needs room for all of it. |

Several Indexers can keep one copy together when the disk of one is too small. They have the same **Number of the copy**, from 1 to 9. Without such a need, leave it at 1.

{% hint style="warning" %}
Choose it now. It is fixed with the token and never changes afterwards. See [Keep a copy on another computer](plan-your-indexers.md#keep-a-copy-on-another-computer).
{% endhint %}

A new Indexer shows up in the list at once. It gets records as soon as all the other Indexers that can be reached know it, which takes some seconds. A copy that is added later fetches everything that is there already. This can take hours with much data, and searches go on meanwhile.

## Run the join command and wait

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-indexer-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-indexer.webp" alt="The Add Atlas Indexer sheet with the choice what the Indexer does, the operating system, package and version, the join command to copy and the wait for the Indexer to connect"></picture><figcaption><p>Add an Atlas Indexer</p></figcaption></figure>

The sheet creates the token as soon as it opens: one use, valid for one hour. When you change **What it does**, it makes a new one.

1. **Operating system**: Linux or Windows.
2. **Package**: the package format. Choose DEB for Debian and Ubuntu, RPM for Red Hat, Fedora and SUSE, and the MSI or the ZIP archive for Windows. The tar.gz archive is for a Linux without these package managers.
3. **Version**: the published version and architecture. The sheet starts at the newest one.
4. **Copy command**: copies the join command. Run it on the host in a root shell on Linux, or in PowerShell as Administrator on Windows. It downloads the package from the Control Plane, checks its fingerprint, installs it and enrolls the host.
5. **Waiting for the Atlas Indexer to connect…**: the sheet checks every few seconds until the host connects.

Under **Settings of the host**, three more fields are optional. Fill them in before you copy the command, because they are a part of it:

| Field | What it sets | When it is empty |
| --- | --- | --- |
| **Name** | How this Indexer is named everywhere. | The name of the host with `-atlas` or `-forecast` at its end. |
| **Public address** | Where the Control Plane, the Nodes and other Indexers reach it. Take a name or an address that never changes, because they look for it there later too. | The full name of the host. |
| **Data folder** | A folder on a disk of the host, for example `D:\Data` or `/srv/data`. You type the path, because the folder is on the host of the Indexer and not on your computer. Setup makes its own folder below it. On Windows, look first [how large the drive can become](plan-your-indexers.md#how-large-a-windows-drive-can-become). | The data is in the installation folder. |

{% hint style="warning" %}
Choose the data folder now. Setup never moves data later.
{% endhint %}

For the MSI installer, open the downloaded MSI on the host and copy the three values that the sheet shows to its page **Connect to the Control Plane**: the address, the fingerprint of the Control Plane and the token. The fingerprint proves to the Indexer who answers at the address. When one of the three is missing, **Next** opens a small window that says why it does not go on. See [Install an MSI](install-by-hand.md#install-an-msi). Or run the command that the sheet shows under the values, in the folder of the MSI. Keep the sheet open while it installs.

When the Indexer connects, the sheet shows **Atlas Indexer connected**. You find it in the Indexers list. Select **Done**.

Only for another port do you install the package yourself. See [Install by hand](install-by-hand.md#choose-more-values). The fingerprint that it needs is under **Show enrollment token and fingerprint**.

{% hint style="info" %}
Closing the sheet before the Indexer connects deletes the unused token. Open **Add Indexer** again for a new one.
{% endhint %}

## Open the port of the Indexer

| Indexer | Port |
| --- | --- |
| Atlas Indexer | 8444 |
| Forecast Indexer | 8445 |

On Linux, open it with the firewall of the host. The examples are for an Atlas Indexer:

{% tabs %}
{% tab title="firewalld" %}
```sh
sudo firewall-cmd --permanent --add-port=8444/tcp
sudo firewall-cmd --reload
```
{% endtab %}
{% tab title="ufw" %}
```sh
sudo ufw allow 8444/tcp
```
{% endtab %}
{% endtabs %}

Every Node that sends Telemetry, every Control Plane, and all other Indexers of the same technology in this tenant must reach this port. Nothing else needs it. Indexers speak with each other in both directions, so open it on each of them.

An Atlas Indexer and a Forecast Indexer can run on one host, each with its own port, service and data. Run the join command of each, one after the other.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Indexers** | `indexers:read` |
| Add an Indexer | `indexers:enroll` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "No installed, licensed technology can own an Indexer on this installation." | The License covers neither Atlas nor Forecast. | Check the License. See [Troubleshoot licensing](../troubleshooting/troubleshoot-licensing.md). |
| "Licensing status is unavailable, so no technology can be chosen for a new Indexer." | The Console could not read the License state. | Try again in a moment. |
| "Publish a package of the Atlas Indexer first." | No package of this Indexer is published. | Publish one under **Software**, in Platform administration. See [Publish installer artifacts](publish-installers.md). |
| "There is no Indexer whose records another one could copy. Add one that takes new records first." | This would be the first Indexer of this technology, and it is to keep a copy. | Add one that takes new records, then the copy. |
| **Add Indexer** cannot be selected | You lack the permission to add Indexers. The tooltip says so. | Ask an administrator. |
| The command on the host says that the Indexer has joined, and the sheet still waits | The Control Plane does not reach the Indexer at its address and port. | [Open the port](#open-the-port-of-the-indexer) for every Control Plane, and look whether they find the name of the host. The sheet goes on by itself. |
| The Indexer is in the list, but Nodes cannot send to it | Its port is closed in a firewall for them. | [Open the port](#open-the-port-of-the-indexer). |
| **Enrollment needs attention** | The token expired, was revoked or was refused. | Select **New token** and run the new command. See [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md). |

## Next steps

- [Manage an Indexer](manage-an-indexer.md)
- [Move old records to an object storage](object-storage-for-old-records.md)
- [Back up an Indexer](back-up-and-move.md#back-up-an-indexer)
- [Publish an Indexer Policy](publish-an-indexer-policy.md)
- [Manage enrollment and uninstall tokens](manage-tokens.md)

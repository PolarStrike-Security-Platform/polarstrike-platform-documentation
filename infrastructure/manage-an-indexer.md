---
description: "Find an Indexer, read its health and what it holds, change its policy, let it take no new records, and remove it."
tags: [Platform, Infrastructure, Indexers]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Manage an Indexer

**Infrastructure**, **Indexers** lists the Atlas and Forecast Indexers of the tenant. An Indexer's page shows its health and load, the Indexes it holds and the one Indexer Policy it runs, and holds every action you can take on it.

| You want to | Read |
| --- | --- |
| Find an Indexer and read its state | [Find an Indexer](#find-an-indexer) |
| Read one Indexer's health and identity | [Open an Indexer's page](#open-an-indexers-page) |
| Know when its disk fills up, and what to do | [When the disk of an Indexer fills up](#when-the-disk-of-an-indexer-fills-up) |
| Change the policy it runs | [Change its policy](#change-its-policy) |
| Keep new records away from it | [Let an Indexer take no new records](#let-an-indexer-take-no-new-records) |
| Rename or update it | [Act on an Indexer](#act-on-an-indexer) |
| Take it out of service | [Remove an Indexer](#remove-an-indexer) |
| Let old records leave the disks | [Move old records to an object storage](object-storage-for-old-records.md) |

## Find an Indexer

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexers-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexers-list.webp" alt="The Indexers tab with an Atlas and a Forecast Indexer, their address, status, what they do with new records, version, storage, Indexes and rates, and the button Object storage"></picture><figcaption><p>The Indexers list</p></figcaption></figure>

Each row shows the **Type** of the Indexer, its **Address**, **Status**, what it does with new **Records**, its **Version**, **Storage**, how much of its room is used (**Disk used**), how many **Indexes** it holds, its **Ingest** and **Searches**, and when the Control Plane **Last heard** from it.

1. **Type**: shows only Atlas Indexers or only Forecast Indexers.
2. **Status**: shows only Indexers in the states you pick.
3. **Object storage**: where old records go. See [Move old records to an object storage](object-storage-for-old-records.md).
4. **Add Indexer**: enrolls a new one. See [Enroll an Indexer](enroll-an-indexer.md).
5. **Indexer name**: opens the Indexer's page.

| Status | Meaning |
| --- | --- |
| **Online** | It answers, and nothing stands still. |
| **Degraded** | It answers, and something on it needs a person now, or an Index takes no new logs there. Its page says what. |
| **Offline** | It does not answer. |
| **Unknown** | The Console could not read the list again, so what you see may be old. |

| Records | Meaning |
| --- | --- |
| **Takes records** | New records go to it. |
| **Keeps copy 1** | It keeps a copy of what the others hold. The number says which copy. |
| **Takes no new records** | A person chose this. Its records are still searched. |
| **Joining the other Indexers** | It is new. It gets records as soon as the others know it, which takes some seconds. |

An Indexer that you removed is not in the list any more. Its page still opens from a link, for example from the audit trail.

## Open an Indexer's page

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexer-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexer-page.webp" alt="An Atlas Indexer's page with its health, what it does with new records, ingest, searches, storage, Indexes and when it was last heard, the list of its sections and the Indexer actions menu"></picture><figcaption><p>An Indexer's page</p></figcaption></figure>

1. **Actions**: every action on this Indexer. See [Act on an Indexer](#act-on-an-indexer).
2. **Health**: **Healthy**, **Needs attention** or **Does not answer**. **Records** says what it does with new records, and whether some of them are not at the other Indexers yet. **Ingest**, **Searches**, **Storage** and **Indexes** follow. Below **Storage** you see the used part of its disk and the room left.
3. **Last heard**: when the Indexer last answered the Control Plane. It is asked about every half minute. While it does not answer, the numbers are the last known ones, and the page says so.

**What needs attention** stands at the top when the Indexer has something to tell: a damaged file, a certificate that ends, work that stands still. Each entry says what is so and what you can do. It goes away by itself when the cause is gone.

**One Index takes no new logs on this Indexer.** stands there when the parser of an Index cannot work on this Indexer, for example because it needs a newer version. New logs of this Index wait where they are sent from, and nothing is stored half read.

| Section | What it holds |
| --- | --- |
| **Indexes** | What each Index holds on this Indexer now: its records, their size, the oldest and the newest. Copies that it keeps for other Indexers count too. |
| **Inputs** | The ports at which the Indexer takes lines itself, without a Node, and how many it received and stored since its start. |
| **Policy** | The one Indexer Policy it runs, and whether it applied it. |
| **Software** | Its version, and where it stands in the update of the platform. |
| **Security events** | What happened with its identity: it joined, got a certificate, or was removed. |
| **Identity** | Its address, its key and its certificate. |
| **Notes** | What the Indexer says about how it works, and nobody has to do anything about. The section is there only when it says something. |

**Indexes** and **Inputs** are asked from the Indexer at the moment you look. They stay empty with a sentence while it does not answer.

The key of an Indexer stays the same for its whole life, and it renews its certificate by itself. Nothing has to be rotated by hand. An Indexer that was off for a year comes back with the same key and gets a new certificate at once. When somebody may have copied the key, remove the Indexer and install it anew.

## When the disk of an Indexer fills up

An Indexer keeps a reserve free on the disk with its data: 5 percent of the disk, and at least 9 GB. The size of the disk less that reserve is the room it may use. At 100 percent of this room the Indexer takes no new logs. Everything on the disk counts, also the files of other programs. The Console, the notifications, the dashboards and the Detection Rules all show this same number.

| Used room | What you get |
| --- | --- |
| 75 percent | A low alert, **Disk of an Indexer fills up** |
| 90 percent | A medium alert, **Disk of an Indexer is getting full** |
| 95 percent | A high alert, **Disk of an Indexer is almost full**, a notification of the Control Plane, and a banner on the page of the Indexer |
| 99 percent | A critical alert, **Disk of an Indexer is full or nearly full**, and a notification of the Control Plane |
| 100 percent | A notification of the Control Plane that the Indexer takes no new logs |

The alerts come from Detection Rules of **Security Platform Essentials**. These four are on from the start, so you have nothing to switch on. If you switch one off, it stays off, also after an update. You can change the four steps in the settings of the pack. The notification of the Control Plane needs no rule and no search. The Control Plane asks every Indexer for this number, so it also comes when your only Indexer is full.

Do one of these before the disk is full:

- Make the disk of the Indexer larger.
- Add an Indexer. See [Enroll an Indexer](enroll-an-indexer.md).
- Keep fewer days of the Indexes that take the most room. See [Track cost and capacity](/docs/atlas/data-management/cost-and-capacity.md).
- Let old records go to an object storage. See [Move old records to an object storage](object-storage-for-old-records.md).

A second Indexer that takes new records takes its part of them from then on. It does not empty the first one: what is stored there stays until its days are over. An Indexer that keeps a copy makes no room on the others.

What a full Indexer does:

| Data | What happens |
| --- | --- |
| Stored logs | They stay. Nothing is deleted before its days are over because a disk is full. Searches work as before. |
| New logs | They go to another Indexer of the same technology that takes new records. Without one they are refused, and the sender keeps them and tries again. A Node keeps them on its own disk and deletes none of them. When too many logs wait for this Indexer, the inputs that send to it and can wait stop reading and go on at the same place later. See [When logs wait on a Node](manage-a-node.md#when-logs-wait-on-a-node). |
| Deletions | They still work. The Indexer keeps a small part of the reserve for them, so you can always make room. |

## Change its policy

In **Policy**, select **Change policy**. Choose a published Indexer Policy, or **That of its Indexer Group, or the default one**. Every setting of an Indexer comes from its policy. See [Publish an Indexer Policy](publish-an-indexer-policy.md).

## Let an Indexer take no new records

Use this before you change the computer of an Indexer, or before you remove the Indexer.

1. Select **Take no new records** under **Actions**, and confirm it.
2. New records go to the other Indexers of the same technology. While there is no other one, they wait where they are sent from. The ports of the Indexer close. Searches still read what it holds.
3. **Take new records again** brings it back.

An Indexer that keeps a copy takes no new records in any case, and goes on with its copy.

## Act on an Indexer

**Actions** holds:

| Action | What it does |
| --- | --- |
| **Rename** | Changes the display name only. Identity, data and policy stay. |
| **Commands on the host** | Shows commands to copy and run on the host yourself: the status, a restart of the service, the newest log lines, and a repair. The Console never runs a command there. |
| **Take no new records** | See [Let an Indexer take no new records](#let-an-indexer-take-no-new-records). |
| **Open its log in Discover** | Opens the log of this Indexer, on an Atlas Indexer. |
| **Remove** | See [Remove an Indexer](#remove-an-indexer). |

The section **Software** shows the version of the Indexer and what comes next. With **Update now** it gets the version of the platform before its window. See [Update one of them now](update-software.md#update-one-of-them-now). **Restart its computer** asks for a turn to restart it. See [Restart a computer](restart-computers.md).

## Remove an Indexer

1. Select **Remove** under **Actions**, and type the name of the Indexer. For several Indexers, tick them in the list, select **Remove** and type `REMOVE`.
2. When it still holds records or copies of records, or does not answer, nothing is removed yet. The dialog says how many of them it holds and what becomes of them. Tick **Remove it all the same.** and select **Remove** again, or cancel and keep the Indexer until its records are old enough to go.
3. Remove the software on its computer. See [Remove software from a host](remove-software.md).

{% hint style="warning" %}
A removal is for good. An Indexer that is only away, or whose computer you repair, is not removed: it comes back with everything it holds.
{% endhint %}

What happens with its records depends on the other Indexers of the tenant:

| The others | Its records |
| --- | --- |
| One of them keeps a copy | The copy goes on for it, and searches find its records there. What the copy had not fetched yet is lost. |
| None of them keeps a copy | Nobody can search its records any more. They stay on its disk until you erase it. See [Erase what is left](remove-software.md#erase-what-is-left). |
| It was an Indexer that keeps a copy | Nothing is missing. The others have what they took. |

So nothing is lost when you do it in this order: select **Take no new records**, leave the Indexer running for some minutes so that the copy fetches the rest, and remove it then. When it was the last one that takes new records, add another one: a copy does not take them.

Its name is free again at once. New records that waited for this Indexer go to another one that takes new records, and none of them is stored twice. While an Indexer is only away, searches read the copy, and its Nodes send to the others.

**To let it come back,** make a new token after the removal:

- When other Indexers of the same technology stayed in the tenant, it comes back only as a new and empty one. They went on without it, so its old records do not count any more. Remove the software, [erase what is left](remove-software.md#erase-what-is-left), and install it anew. This is true for a snapshot of it too.
- When it was the only one, it is the same Indexer with the same records again.

## Who can do what

| You want to | Permission |
| --- | --- |
| See Indexers | `indexers:read` |
| Rename, remove | `indexers:manage` |
| Change its policy | `indexers:configure` |
| Generate an uninstall token | `indexers:enroll` |
| Let it take no new records, or take them again | `indexers:drain` |
| Update it | `updates:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Remove** says that the Indexer holds records or keeps copies | Nobody could search them after the removal. | Keep the Indexer, or tick **Remove it all the same.** |
| **Remove** says that the Indexer does not answer | Nobody knows what it holds. | Start it, or tick **Remove it all the same.** |
| The join says that the Indexer was removed, and that the others went on without it | It was removed for good, and its folder still has its old records. | Empty the folder of its records, and let it join as a new one. |
| The Indexer does not answer | Its service stopped, or the Control Plane cannot reach its address. The Control Plane calls the Indexer, so the way from the Control Plane to this port must be open. | Open **Commands on the host** for the status and the log. See [Repair or recover an installation](repair-or-recover-an-installation.md). |
| One of its inputs is not open | Another program uses the port, or the address is not on this computer. The section **Inputs** says which. | Free the port, or change it in the pack. The Indexer tries again by itself. |

## Next steps

- [Publish an Indexer Policy](publish-an-indexer-policy.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Change an installed component](change-an-installation.md)
- [Back up, restore and move a component](back-up-and-move.md)
- [Copy, restore and check the stored data](../reference/commands.md#indexers)
- [Remove software from a host](remove-software.md)
- [Manage enrollment and uninstall tokens](manage-tokens.md)

---
description: "Decide where Indexers run before you add them: each Indexer serves one tenant, several of them share the work, one that keeps a copy takes over when another one fails, and every one needs disks that do not fail."
tags: [Platform, Infrastructure, Indexers, Planning]
publishedAt: "2026-12-15"
updatedAt: "2027-01-01"
---

# Plan your Indexers

An Indexer stores and searches the Indexes of one technology for one tenant. Where your Indexers run decides how much data survives a broken disk, a failed server or a lost room. The platform keeps every tenant's data apart. Which servers, racks and sites the Indexers use is your decision, and this page helps you make it.

| You want to | Read |
| --- | --- |
| Know what the platform takes care of | [What the platform guarantees](#what-the-platform-guarantees) |
| Know when one Indexer is not enough | [How many Indexers](#how-many-indexers) |
| Find every record also while an Indexer is away | [Keep a copy on another computer](#keep-a-copy-on-another-computer) |
| Keep the data through a failure | [Protect what an Indexer holds](#protect-what-an-indexer-holds) |
| Run Indexers for several customers | [Indexers for several customers](#indexers-for-several-customers) |

## What the platform guarantees

| Rule | What it means for you |
| --- | --- |
| An Indexer serves one tenant | It joins with a token of that tenant and serves only that tenant. A write or search that names another tenant is refused. Each tenant needs its own Indexers. |
| An Indexer is for Atlas or for Forecast | An Atlas Indexer holds Atlas Indexes and a Forecast Indexer holds Forecast Indexes. This is fixed when the Indexer first connects. |
| A host runs one Indexer of each kind | A host runs at most one Atlas Indexer and one Forecast Indexer. A second installation of the same kind changes the first one instead. A Node can run beside them. |
| A record counts once | One Indexer takes a record. A sender that repeats a delivery after a cut does not store it twice, and a search shows a record once, however many copies there are. |
| Each tenant's data is stored apart | On every Indexer a tenant's data has its own folder. Erasing a tenant deletes this folder on all of its Indexers. |

## How many Indexers

One Indexer is enough to begin with. Add another one of the same technology when:

- the disk fills up and cannot grow,
- searches wait for each other because the processor is busy all day,
- new records must be taken while the computer of the first one is changed.

The Indexers of one technology in a tenant work as one storage:

- **They share the new records.** Each Node begins with another Indexer, so the load spreads by itself. When the Indexer of a Node is away, the Node sends to the next one. Ten minutes later it looks whether its own one is back, and returns to it.
- **A search reads all of them**, and every record counts once. You never choose an Indexer.
- **What is already stored stays where it is.** A new Indexer begins empty and takes its part of what comes from then on.
- **Without a copy, the records of an Indexer are on it alone.** While it does not answer, they cannot be found, and a search says that it is not complete.

## Keep a copy on another computer

An Indexer can be there to keep a copy instead of taking new records. It has everything that the others hold. While one of them is away, every search reads the copy at once, and nobody has to do anything.

| | An Indexer that takes new records | An Indexer that keeps a copy |
| --- | --- | --- |
| What it holds | Its own part of the records | Everything that all the others took |
| New records | Nodes and inputs send to it | Nobody sends to it. It fetches what the others took, within moments |
| When the others are away | It takes the new records for them | Searches find their records on it |
| Its disk | Room for its part | Room for the parts of all others together |
| Its ports for inputs | Open | Closed |

**You choose it when you make the token**, and it stays so for the whole life of the Indexer. See [Choose what it is for](enroll-an-indexer.md#choose-what-it-is-for). To change it, remove the Indexer, empty its data folder, and let it join as a new one.

- There has to be an Indexer that takes new records first. A copy alone would have nothing to copy.
- The copy takes no new records, also not while the others are away. With only one Indexer that takes them, new records wait on the Nodes until it is back. Two Indexers that take new records, and one that keeps a copy, go on through the loss of any one of the three.
- What an Indexer took in the last moments before it failed can be missing in searches until it is back, because nobody had fetched it yet. The search says so.
- When the disk of one computer is too small for a whole copy, several Indexers can keep one copy together. They have the same number of the copy. Another number is another whole copy. There can be up to nine.
- **A copy is not counted for the License.** A record counts once, when it is stored, however many copies are kept. See [Licensing states](../concepts/licensing-states.md).

{% hint style="warning" %}
A copy protects you from the loss of a computer. It does not protect you from a deletion: what a person or the lifecycle of an Index deletes goes from the copy too. Keep [snapshots](back-up-and-move.md#back-up-an-indexer) as well.
{% endhint %}

## Warnings before the disk is full

An Indexer warns you from 75 percent of its room on, and at 100 percent it takes no new logs. See [When the disk of an Indexer fills up](manage-an-indexer.md#when-the-disk-of-an-indexer-fills-up) and [Track cost and capacity](/docs/atlas/data-management/cost-and-capacity.md).

Old records that are searched rarely can leave the disks and go to an object storage, where every search still finds them. See [Move old records to an object storage](object-storage-for-old-records.md).

## Forecast Indexers

A Forecast Indexer holds a search copy of Forecast's records, which stay on the Control Plane. Losing it loses no records: lists read them directly until the Indexer is back. With several Forecast Indexers, one of them keeps this search copy, and the Control Plane names it. When that one is removed, another one gets the search copy anew. See [Search freshness](/docs/forecast/concepts/read-plane.md).

## Protect what an Indexer holds

| What can fail | Advice |
| --- | --- |
| A disk | Put the data on a volume that survives the loss of one disk, for example RAID 1 or RAID 10. To put the data on another drive, choose its folder before the first installation. See [Data on another drive](../reference/services-folders-and-ports.md#data-on-another-drive). |
| A server | Add an Indexer that [keeps a copy](#keep-a-copy-on-another-computer) on another server, so searches find everything meanwhile. Add a second one that takes new records, so none has to wait. Without both, make snapshots and keep them on another computer. See [Back up an Indexer](back-up-and-move.md#back-up-an-indexer). New records wait where they are sent from until the Indexer is back. |
| A room or a site | Put the copy in another room or at another site, and keep the snapshots there too. For two buildings that go on without each other, see [Two buildings](two-buildings.md). |
| The power | Nothing has to be done. An Indexer confirms a record only when it is on the disk. |

Indexers that share one volume of a storage array fail together with it, so give each one disks of its own. On virtual machines, keep the Indexers of one technology on different hypervisor hosts with an anti-affinity rule. This counts above all for a copy and the Indexers that it copies.

The Control Plane holds the settings, accounts and records the Indexers depend on. Protect it with a replica on another server. See [Several Control Planes](control-planes.md).

## How large a Windows drive can become

The way a Windows drive was formatted sets how large it can ever become. You cannot change it later without formatting the drive again, which deletes everything on it.

| Allocation unit size (NTFS) | Largest drive |
| --- | --- |
| 4 KB, the default | 16 TB |
| 64 KB | 256 TB |

If an Indexer will need more than 16 TB, format its drive with an allocation unit size of 64 KB before you install, then choose a folder on it. The setup program warns you when the drive you name cannot grow past 16 TB. See Microsoft's [NTFS overview](https://learn.microsoft.com/windows-server/storage/file-server/ntfs-overview).

## Indexers for several customers

When you run the platform for several customers, make each customer its own tenant with its own Indexers:

- A busy customer uses only its own Indexers, so it never slows the searches of another.
- Each customer's data sits on its own hosts, which makes it simple to show where it is stored.
- Size and place each customer's Indexers for that customer's volume.

To use one large physical server for several customers, run each customer's Indexers in their own virtual machines.

## Who can do what

| You want to | Permission |
| --- | --- |
| Add an Indexer | `indexers:enroll` |

## Next steps

- [Enroll an Indexer](enroll-an-indexer.md)
- [Manage an Indexer](manage-an-indexer.md)
- [Move old records to an object storage](object-storage-for-old-records.md)
- [Back up an Indexer](back-up-and-move.md#back-up-an-indexer)

---
description: "Decide where Indexers run before you add them: each Indexer serves one tenant, a host runs one Indexer of each kind, and every one of them needs disks that do not fail and a snapshot."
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
| Keep the data through a failure | [Protect what an Indexer holds](#protect-what-an-indexer-holds) |
| Run Indexers for several customers | [Indexers for several customers](#indexers-for-several-customers) |

## What the platform guarantees

| Rule | What it means for you |
| --- | --- |
| An Indexer serves one tenant | It joins with a token of that tenant and serves only that tenant. A write or search that names another tenant is refused. Each tenant needs its own Indexers. |
| An Indexer is for Atlas or for Forecast | An Atlas Indexer holds Atlas Indexes and a Forecast Indexer holds Forecast Indexes. This is fixed when the Indexer first connects. |
| A host runs one Indexer of each kind | A host runs at most one Atlas Indexer and one Forecast Indexer. A second installation of the same kind changes the first one instead. A Node can run beside them. |
| A record is stored once | A record lies on one Indexer of its technology. A sender that repeats a delivery after a cut makes no second copy. |
| Each tenant's data is stored apart | On every Indexer a tenant's data has its own folder. Erasing a tenant deletes this folder on all of its Indexers. |

## How many Indexers

One Indexer is enough to begin with. Add another one of the same technology when:

- the disk fills up and cannot grow,
- searches wait for each other because the processor is busy all day,
- new records must be taken while the computer of the first one is changed.

Nodes share the new records between all Indexers of the technology, and a search reads all of them. What is already stored stays where it is. While an Indexer does not answer, the records on it cannot be found, and a search says that it is not complete.

An Indexer warns you from 75 percent of its room on, and at 100 percent it takes no new logs. See [When the disk of an Indexer fills up](manage-an-indexer.md#when-the-disk-of-an-indexer-fills-up) and [Track cost and capacity](/docs/atlas/data-management/cost-and-capacity.md).

A Forecast Indexer holds a search copy of Forecast's records, which stay on the Control Plane. Losing it loses no records: lists read them directly until the Indexer is back. See [Search freshness](/docs/forecast/concepts/read-plane.md).

## Protect what an Indexer holds

| What can fail | Advice |
| --- | --- |
| A disk | Put the data on a volume that survives the loss of one disk, for example RAID 1 or RAID 10. To put the data on another drive, choose its folder before the first installation. See [Data on another drive](../reference/services-folders-and-ports.md#data-on-another-drive). |
| A server | Make snapshots, and keep them on another computer. See [Back up an Indexer](back-up-and-move.md#back-up-an-indexer). New records wait where they are sent from until the Indexer is back. |
| A room or a site | Keep the snapshots at another site. |
| The power | Nothing has to be done. An Indexer confirms a record only when it is on the disk. |

Indexers that share one volume of a storage array fail together with it, so give each one disks of its own. On virtual machines, keep the Indexers of one technology on different hypervisor hosts with an anti-affinity rule.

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
- [Back up an Indexer](back-up-and-move.md#back-up-an-indexer)

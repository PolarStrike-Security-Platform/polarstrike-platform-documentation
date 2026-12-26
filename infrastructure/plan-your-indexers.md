---
description: "Decide where Indexers run before you add them: each Indexer serves one tenant, a host runs one Indexer of each kind, and copies of a shard belong on hardware that does not fail together."
tags: [Platform, Infrastructure, Indexers, Planning]
publishedAt: "2026-12-15"
updatedAt: "2026-12-24"
---

# Plan your Indexers

An Indexer stores and searches the Indexes of one technology for one tenant. Where your Indexers run decides how much data survives a broken disk, a failed server or a lost room. The platform keeps every tenant's data apart and never puts two copies of a shard on one Indexer. Which servers, racks and sites those Indexers use is your decision, and this page helps you make it.

| You want to | Read |
| --- | --- |
| Know what the platform takes care of | [What the platform guarantees](#what-the-platform-guarantees) |
| Choose how many copies to keep | [Choose the number of copies](#choose-the-number-of-copies) |
| Keep copies apart from each other | [Spread copies over hardware that fails apart](#spread-copies-over-hardware-that-fails-apart) |
| Run Indexers for several customers | [Indexers for several customers](#indexers-for-several-customers) |

## What the platform guarantees

| Rule | What it means for you |
| --- | --- |
| An Indexer serves one tenant | It joins with a token of that tenant and serves only that tenant. A write or search that names another tenant is refused and recorded as `INDEXER-6023`. Each tenant needs its own Indexers. |
| An Indexer is for Atlas or for Forecast | An Atlas Indexer holds Atlas Indexes and a Forecast Indexer holds Forecast Indexes. This is fixed when the Indexer first connects. |
| A host runs one Indexer of each kind | A host runs at most one Atlas Indexer and one Forecast Indexer. A second installation of the same kind changes the first one instead. A Node can run beside them. |
| Copies of a shard sit on different Indexers | **Copies of each shard** on an Index's **Placement** never puts two copies on the same Indexer. Since a host runs one Indexer of each kind, the copies are on different hosts too. |
| Each tenant's data is stored apart | On every Indexer a tenant's data has its own folder. **Cryptographic erase** destroys a tenant's keys so that none of its stored data can be read again. |

What the platform cannot see is the hardware under a host. Two virtual machines on one physical server look like two hosts, and both copies are lost when that server fails. Placing copies on hardware that fails apart is your part.

## Choose the number of copies

Copies are included in your License: a record counts once, when it arrives. Set **Copies of each shard** on the Index's **Placement**. See [Review placement](/docs/atlas/data-management/indexes.md#review-placement).

| Copies of each shard | What it protects against |
| --- | --- |
| 1 | Nothing. A broken disk or a lost host loses the data of the shards it held. Use it only for data you can collect again. |
| 2 | The loss of one Indexer holding the shard. The data stays on the other copy. |
| 3 | The loss of two Indexers holding the shard, or one failure while another Indexer is down for maintenance. |

Every copy takes the full size of its shard on its Indexer, so two copies need twice the disk. An Indexer warns you from 75 percent on, and at 100 percent it takes no new logs. See [When the disk of an Indexer fills up](manage-an-indexer.md#when-the-disk-of-an-indexer-fills-up). **Stored now** on the cost and capacity page counts every copy. See [Track cost and capacity](/docs/atlas/data-management/cost-and-capacity.md).

Keep at least as many Indexers of the same kind as the copies you ask for. A copy has no other Indexer to go to otherwise.

A Forecast Indexer holds a search copy of Forecast's records, which stay on the Control Plane. Losing it loses no records: lists read them directly until the Indexer is back. See [Search freshness](/docs/forecast/concepts/read-plane.md).

## Spread copies over hardware that fails apart

Put the Indexers that hold copies of the same shards where one failure cannot reach them all.

| Level | Advice |
| --- | --- |
| Disk | Give every Indexer its own disks. Indexers that share one volume on a storage array fail together with that volume. To put the data on another drive, choose its folder before the first installation. See [Data on another drive](../reference/services-folders-and-ports.md#data-on-another-drive). |
| Server | Run each Indexer on its own physical server. On virtual machines, keep them on different hypervisor hosts with an anti-affinity rule. |
| Rack and power | Use different racks or power feeds where you have them. |
| Site | To survive the loss of a room or a site, place Indexers in two sites with a reliable link between them. Copies travel between the Indexers over that link, so it must carry as much data as you collect. Open port 8444 between Atlas Indexers and port 8445 between Forecast Indexers. |

The Control Plane holds the settings, accounts and records the Indexers depend on. Protect it the same way with a replica on another server. See [Several Control Planes](control-planes.md).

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
- Size and place each customer's Indexers for that customer's volume and the copies it needs.

To use one large physical server for several customers, run each customer's Indexers in their own virtual machines, and keep the copies of each customer's shards on different physical servers.

## Who can do what

| You want to | Permission |
| --- | --- |
| Add an Indexer | `indexers:enroll` |
| Change the copies and shards of an Index | `indexes:placement` |

## Next steps

- [Enroll an Indexer](enroll-an-indexer.md)
- [Manage an Indexer](manage-an-indexer.md)
- [Back up an Indexer](back-up-and-move.md#back-up-an-indexer)
- [Review placement](/docs/atlas/data-management/indexes.md#review-placement)

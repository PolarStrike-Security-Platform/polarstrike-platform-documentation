---
description: "Find an Indexer, read its health, place Indexes on it, change its policy, drain or resume ingestion, and decommission it."
tags: [Platform, Infrastructure, Indexers]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Manage an Indexer

**Infrastructure**, **Indexers** lists the Atlas and Forecast Indexers of the tenant. An Indexer's page shows its health and load, the Indexes it holds and the one Indexer Policy it runs, and holds every action you can take on it.

| You want to | Read |
| --- | --- |
| Find an Indexer and read its state | [Find an Indexer](#find-an-indexer) |
| Read one Indexer's health and identity | [Open an Indexer's page](#open-an-indexers-page) |
| Know when its disk fills up, and what to do | [When the disk of an Indexer fills up](#when-the-disk-of-an-indexer-fills-up) |
| Route an Index's data to it | [Place Indexes](#place-indexes) |
| Change the policy it runs | [Change its policy](#change-its-policy) |
| Stop or restart ingestion | [Drain or resume ingestion](#drain-or-resume-ingestion) |
| Rename, update or retire it | [Act on an Indexer](#act-on-an-indexer) |

## Find an Indexer

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexers-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexers-list.webp" alt="The Indexers tab with an Atlas and a Forecast Indexer, their URL, status, version, storage, Indexes, ingest rate, query rate and last heartbeat"></picture><figcaption><p>The Indexers list</p></figcaption></figure>

Each row shows the **Type** of the Indexer, its address, **Status**, **Version**, **Storage**, how much of its room is used (**Disk used**), how many **Indexes** it holds, its **Ingest** and **Query rate**, and its **Last heartbeat**.

1. **Type**: shows only Atlas Indexers or only Forecast Indexers.
2. **Status**: shows only Indexers in the states you pick, such as Online, Degraded, Draining, Offline, Revoked or Decommissioned.
3. **Decommissioned records**: switches to the Indexers you decommissioned. **Active inventory** switches back.
4. **Add Indexer**: enrolls a new one. See [Enroll an Indexer](enroll-an-indexer.md).
5. **Indexer name**: opens the Indexer's page.

## Open an Indexer's page

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexer-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexer-page.webp" alt="An Atlas Indexer's page with its health, ingest, query rate, storage, Indexes and heartbeat, the list of its sections and the Indexer actions menu"></picture><figcaption><p>An Indexer's page</p></figcaption></figure>

1. **Indexer actions**: every action on this Indexer. See [Act on an Indexer](#act-on-an-indexer).
2. **Health**: **Healthy**, **Degraded**, **Unknown** or **Unavailable**. It reads **Degraded** when the host's processor or memory use reaches 75 percent. **Ingest**, **Query rate**, **Storage** and **Indexes** follow. Below **Storage** you see the used part of its disk and the room left.
3. **Heartbeat**: **Live** while the Indexer reports on time, **Not current** when its reports are late, **Never** before the first one.
4. **All indexes**: one of the page's sections, listed below.

The banner **This Indexer cannot use one of its folders** names the folder and the reason, for example a full disk or a missing right. Repair it on the host. The banner goes away with the next report of the Indexer.

The banner **This Indexer does a part of its work later** names work in the background with which the Indexer ended by itself several times, for example the merging of small files or the deletion of old data. The Indexer takes logs and answers searches meanwhile. It tries the work again after 15 minutes, then after 1 hour, 4 hours and a day, and the banner says when and why it ended. When it ended several times in a row shortly after its start, all of this work waits. A changed Indexer Policy starts it at once. The most frequent reasons are too little memory and a damaged file.

| Section | What it holds |
| --- | --- |
| **Indexes** | The Indexes placed on this Indexer, and **Assign an Index**. |
| **All indexes** | Every Index of the same technology, Atlas or Forecast, and whether it is placed here. |
| **Policy** | The one Indexer Policy it runs, whether it applied it, and the ingestion controls. |
| **Network** | Its network interfaces, and the addresses where it accepts connections. |
| **Monitoring** | Live runtime and certificate measurements, the **Share of the host** that the Indexer uses, and maintenance. |
| **Security** | Enrollment, identity and revocation events. |
| **Identity** | Its certificate and trust state. |

## When the disk of an Indexer fills up

An Indexer keeps a reserve free on the disk with its data, 512 MB by default. The size of the disk less that reserve is the room it may use. At 100 percent of this room the Indexer takes no new logs. Everything on the disk counts, also the files of other programs. The Console, the notifications, the dashboards and the Detection Rules all show this same number.

| Used room | What you get |
| --- | --- |
| 75 percent | A low alert, **Disk of an Indexer fills up** |
| 90 percent | A medium alert, **Disk of an Indexer is getting full** |
| 95 percent | A high alert, **Disk of an Indexer is almost full**, a notification of the Control Plane, and a banner on the page of the Indexer |
| 99 percent | A critical alert, **Disk of an Indexer is full or nearly full**, and a notification of the Control Plane |
| 100 percent | A notification of the Control Plane that the Indexer takes no new logs |

The alerts come from Detection Rules of **Security Platform Essentials**. These four are on from the start, so you have nothing to switch on. If you switch one off, it stays off, also after an update. You can change the four steps in the settings of the pack. The notification of the Control Plane needs no rule and no search. It reads the number that every Indexer sends with its report, so it also comes when your only Indexer is full.

Do one of these before the disk is full:

- Make the disk of the Indexer larger.
- Add an Indexer. See [Enroll an Indexer](enroll-an-indexer.md).
- Keep fewer days of the Indexes that take the most room. See [Track cost and capacity](/docs/atlas/data-management/cost-and-capacity.md).

What a full Indexer does:

| Data | What happens |
| --- | --- |
| Stored logs | They stay. Nothing is deleted before its days are over because a disk is full. Searches work as before. |
| New logs | They are refused, and the sender keeps them and tries again. A Node keeps them on its own disk and deletes none of them. When too many logs wait for this Indexer, the inputs that send to it and can wait stop reading and go on at the same place later. See [When logs wait on a Node](manage-a-node.md#when-logs-wait-on-a-node). |
| The audit trail and the measurements of the Indexer | They are still stored until half of the reserve is used. |

## Place Indexes

In **Indexes**, choose one of its Indexes under **Assign an Index** and select **Assign**. The Index's new data goes to this Indexer. **All indexes** shows where each Index is placed and its retention.

## Change its policy

In **Policy**, select **Change policy**. Choose a published Indexer Policy, or **Inherit from groups and tenant defaults** to let its groups decide. **Edit host overrides** keeps settings that only this host needs, such as a path; without any, every setting comes from the policy. See [Publish an Indexer Policy](publish-an-indexer-policy.md).

## Drain or resume ingestion

In **Policy**, under **Ingestion controls**:

1. Select **Request drain**. The Indexer finishes the data it accepted, stops taking new data and confirms when it is done.
2. Select **Request resume** to open ingestion again.

Each request is listed with its outcome. **Read receipt** shows what the Indexer confirmed. An Indexer that does not support drain and resume says so.

## Act on an Indexer

**Indexer actions** holds:

| Action | What it does |
| --- | --- |
| **Rename** | Changes the display name only. Identity, data and policy stay. |
| **Commands on the host** | Shows commands to copy and run on the host yourself: the status, a restart of the service, the newest log lines, and a repair. The Console never runs a command there. |
| **Ingestion controls** | Opens the drain and resume controls. |
| **Rotate storage key** | Replaces the key that encrypts the Indexer's stored data. |
| **View audit in Discover** | Opens the Indexer's audit records in Discover. |
| **Decommission** | Removes the Indexer from the active inventory. |

The section **Software** shows the version of the Indexer and what comes next. With **Update now** it gets the version of the platform before its window. See [Update one of them now](update-software.md#update-one-of-them-now). **Restart its computer** asks for a turn to restart it. See [Restart a computer](restart-computers.md).

Before you decommission an Indexer, revoke its identity under **Identity**, place its Indexes on another Indexer, and let its commands and policy rollouts finish. Then select **Decommission** and type the Indexer's name to confirm; for several Indexers, type `DECOMMISSION`. Recovery keys, command history and observations are kept.

Records that wait for this Indexer go to the one that gets its Indexes, and none of them is stored twice. While an Indexer is only away, its records wait for it.

{% hint style="warning" %}
Decommissioning does not stop the service or erase the data on the host. Remove the software there, then erase what is left. See [Remove software from a host](remove-software.md#erase-what-is-left).
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| See Indexers | `indexers:read` |
| Rename, assign the owner, place Indexes, decommission | `indexers:manage` |
| Change the policy or host overrides | `indexers:configure` |
| Drain and resume ingestion | `indexers:drain` |
| Revoke or renew its identity | `indexers:identity:manage` |
| Rotate the storage key | `indexers:storage_key:rotate` |
| Request an integrity check | `indexers:verify` |
| Update it | `updates:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Decommission** cannot be selected | Its identity is not revoked, or its Indexes, commands or rollouts are not settled. The tooltip says which. | Settle them, then try again. |
| "The indexer has not reported that it can drain and resume." | The Indexer runs a version without drain and resume. | Update the Indexer. |
| **Heartbeat** reads **Not current** | The service stopped, or the Indexer cannot reach the Control Plane on port 8453. | Open **Commands on the host** for the status and the log. See [Repair or recover an installation](repair-or-recover-an-installation.md). |
| The log of the Indexer says that the Control Plane refused a request | The Control Plane did not accept what the Indexer asked for. The log of the Indexer has the sentence that the Control Plane wrote. The Control Plane writes the record `CP-3045` with the reason. | Correct what the sentence names. See [When the Control Plane refuses a request](../troubleshooting/troubleshoot-enrollment.md#when-the-control-plane-refuses-a-request). |
| The record `INDEXER-2013`, **The kept list of Control Planes cannot be read** | The Indexer keeps the list of the Control Planes in a file. The file is damaged, another version wrote it, or the disk does not give it. The Indexer then asks the addresses of its settings and keeps the list that it gets there. | Nothing. When the record repeats, delete the file `control-planes.json` in the folder `<home>/var/lib/identity` on the host. The Indexer fetches the list again. |
| The record `INDEXER-4023`, **Old data is deleted a little later** | A search or a writer still uses data whose days are over. The data takes room until then. The Indexer tries again after one, five and fifteen minutes. | Nothing. When it goes on for hours, look at the open searches. |
| The certificate of the Indexer has expired | The host was off for too long to renew it. | Run `recover-identity` on the host. Under **Identity renewal**, go to **Public recovery request**, select **Choose a file** and choose the file that the command wrote, or drop it there. See [Renew an expired certificate](../reference/commands.md#renew-an-expired-certificate). |
| "Switch to this Indexer's tenant to change its storage key." | You opened the Indexer from another tenant. | Switch to its tenant, then rotate the key. |

## Next steps

- [Publish an Indexer Policy](publish-an-indexer-policy.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Change an installed component](change-an-installation.md)
- [Back up, restore and move a component](back-up-and-move.md)
- [Copy, restore and check the stored data](../reference/commands.md#indexers)
- [Remove software from a host](remove-software.md)
- [Manage enrollment and uninstall tokens](manage-tokens.md)

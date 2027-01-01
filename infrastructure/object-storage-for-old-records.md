---
description: "Let old records of Atlas leave the disks of the Indexers for an object storage that speaks the language of S3, where every search still finds them."
tags: [Platform, Infrastructure, Indexers, Storage]
publishedAt: "2027-01-01"
updatedAt: "2027-01-01"
---

# Move old records to an object storage

Records that are searched rarely need not fill the disks of your Indexers. After a number of days that you set for each Index, its records move to an object storage such as Amazon S3. Every search still finds them there, and nobody has to bring them back first.

| You want to | Read |
| --- | --- |
| Know what moves and what stays | [How it works](#how-it-works) |
| Prepare the bucket and its key | [Prepare the bucket](#prepare-the-bucket) |
| Name the storage | [Set the object storage](#set-the-object-storage) |
| Say which records go, and when | [Say after how many days records move](#say-after-how-many-days-records-move) |
| See whether every Indexer reaches it | [Read what each Indexer says](#read-what-each-indexer-says) |
| Use another storage, or none | [Change it or take it away](#change-it-or-take-it-away) |

## How it works

- **A tenant has one object storage** for all its Atlas Indexers. Each Indexer makes a folder of its own in the bucket, so they never touch each other's files.
- **The Indexers send the records themselves.** The Control Plane keeps the settings and never connects to the storage.
- **A record leaves the disk only when the storage has it**, complete and compared with its checksum.
- **Small parts stay on the disk.** They tell a search which files it needs, so it fetches only those. A search in old records takes longer than one on the disk.
- **Deletions count there too.** When the days of an Index are over, or somebody deletes records, the Indexer deletes them in the bucket.
- **While the storage does not answer, nothing is lost.** Records that should go stay on the disk until it does. A search names what it could not read, and the Indexer tries again every minute.

With several Indexers, each one sends what it holds. A record of which another Indexer keeps a copy lies in the bucket twice. See [Keep a copy on another computer](plan-your-indexers.md#keep-a-copy-on-another-computer).

## Before you begin

- A bucket of Amazon S3, or of another service or software that speaks its language. Azure Blob Storage has a language of its own and does not work.
- A way out from every Atlas Indexer to the address of the storage, with `https`. It can be in your own network. A storage with a certificate of your company needs this authority among the trusted certificates of each Indexer's computer. For a proxy, see [Use a proxy](use-a-proxy.md).
- An access key for this bucket, made for the Indexers alone.

## Prepare the bucket

Give the access key these rights, in this bucket only:

| Right | What for |
| --- | --- |
| List objects, and their versions | Find what lies there |
| Read objects | Search old records |
| Write objects | Send old records |
| Delete objects, and their versions | Delete what is over its days, or what somebody deleted |
| End uploads in parts | Clear away what a broken connection left behind |

For Amazon S3 the names are `s3:ListBucket`, `s3:ListBucketVersions`, `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `s3:DeleteObjectVersion`, `s3:ListBucketMultipartUploads` and `s3:AbortMultipartUpload`.

{% hint style="warning" %}
Set no rule in the bucket that deletes files by itself, moves them to an archive, or locks them against deletion. Only the Indexers know which files are still needed. So use another bucket than the one for the [backup of the Control Plane](backup.md), which needs such a lock.
{% endhint %}

Whoever can read the bucket may be able to read your records. Protect it like the disks of the Indexers, and switch on the encryption of the service.

## Set the object storage

Open **Infrastructure**, **Indexers** and select **Object storage**.

| Field | What to enter |
| --- | --- |
| **Address** | The address of the service without the bucket, for example `https://s3.eu-central-1.amazonaws.com` |
| **Region** | The region of the bucket, for example `eu-central-1`. Leave it empty when the service has no regions |
| **Bucket** | The name of the bucket. It has to be there already |
| **Folder in the bucket** | Optional, for example `security/old-records`, when the bucket holds other things too |
| **Access key ID** | The ID of the access key, as the service shows it |
| **Secret key** | A stored secret that holds the secret part of the access key. See [Store and rotate secrets](../administration/manage-secrets.md) |

The secret key goes to your Indexers and nowhere else. Nobody can read it in the Console afterwards.

Select **Set object storage**. Every Indexer gets it within moments and needs no restart. An Indexer that joins later gets it too. No records move yet: that begins with the days of an Index.

## Say after how many days records move

Each Index has its own days, because a firewall log gets old sooner than an audit record. Open the Index in Atlas and change its storage lifecycle. See [Indexes](/docs/atlas/data-management/indexes.md).

- The records move when they are older than this number of days, and they are deleted after the days of the Index, wherever they lie. They move in whole files, so some go a little later.
- Before you save, the Console shows how many records this concerns. It says so when no object storage is set, because the records then stay on the computers of the Indexers.
- With more days than before, records that lie in the storage already stay there.

The sheet **Object storage** lists them under **Indexes that send old records**.

## Read what each Indexer says

Under **What each Indexer says**, the sheet asks each Indexer whether it reaches the storage. Select **Test again** to ask once more.

| State | What it means | What to do |
| --- | --- | --- |
| **Works** | The Indexer reaches the storage with these settings. | Nothing. |
| **Waiting** | It has just got the settings, or is still trying. A storage that does not answer can keep it waiting for a minute. | Wait. The sheet goes on by itself. |
| **Fails** | The sentence beside it says why, for example that the key may not do this in the bucket. | Correct it and save, or correct it at the service. |
| **Does not answer** | The Indexer is away, so nobody knows. | See [If something goes wrong](manage-an-indexer.md#if-something-goes-wrong). |

One Indexer can fail while another one works, for example when only one of them has a way out.

## Change it or take it away

**Another key, or another region,** counts at once and moves nothing. Enter it and select **Save changes**. To change only the secret part, rotate the stored secret.

**Another address, bucket or folder is another storage.** Nothing is moved there, and nothing is deleted in the old one. Records that lie in the old storage are missing in searches until you name it again. The Console asks you first: **Keep the old one** or **Use the new storage**.

**Take it away**, under **More actions**, and from then on old records stay on the disks of the Indexers. Those that lie in the storage are missing in searches until you set the same storage again. The bucket and its files stay as they are. Look first whether the disks have room for what stays there from now on.

Each change stands in the audit trail with the person who made it, and never with the secret key.

## Who can do what

| You want to | Permission |
| --- | --- |
| See the settings and test them | `indexers:read` |
| Set the object storage, change it or take it away | `indexers:configure` |
| Name the stored secret with the secret key | `secrets:read` |
| Change the days of an Index | `indexes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The Indexer does not accept the access key | The ID and the secret key do not belong together, or the key was deleted at the service. | Make a new access key, rotate the stored secret, and enter the new ID. |
| The access key may not do this in the bucket | A right is missing. | Give it all rights of [Prepare the bucket](#prepare-the-bucket). |
| The bucket lies in another region | The address or the region belongs to another one. | Correct both. |
| The clock of the computer is wrong by many minutes | The service refuses requests with a wrong time. | Set the clock of this Indexer's computer by a time server. |
| "The stored secret with the secret key was revoked or has ended, so no Indexer can use the object storage. Choose another one." | The secret is not valid any more. | Store a new one and choose it here. |
| A search says that records are missing in the object storage | The storage did not answer, or another one is set now. | Read [what each Indexer says](#read-what-each-indexer-says). Nothing is lost. |
| No records move, and every Indexer works | No Index has days for it, or none of its records is old enough. | [Set the days](#say-after-how-many-days-records-move). |

## Next steps

- [Plan your Indexers](plan-your-indexers.md)
- [Manage an Indexer](manage-an-indexer.md)
- [Store and rotate secrets](../administration/manage-secrets.md)

---
description: "Back up the Control Plane and the Indexers with their keys, bring them back on the same or another computer, and move a component to a new host."
tags: [Platform, Infrastructure, Backup, Recovery]
publishedAt: "2026-12-24"
updatedAt: "2027-01-01"
---

# Back up, restore and move a component

A backup of a component is a copy of its settings, its keys and its data. A new installation cannot make any of them again. The same copy brings a component back after a loss, and moves it to a new computer.

This page is about copies that you make by hand. The Control Plane also saves itself every night, without a stop. After a loss, take the file of the night: see [The backup of the Control Plane](backup.md). The copy by hand is for an Indexer, and for a move to another computer.

| You want to | Read |
| --- | --- |
| Know what belongs into a backup | [What to keep](#what-to-keep) |
| Save the Control Plane | [Back up the Control Plane](#back-up-the-control-plane) |
| Save an Indexer | [Back up an Indexer](#back-up-an-indexer) |
| Go back to a backup on the same computer | [Restore on the same computer](#restore-on-the-same-computer) |
| Replace a lost computer | [Restore on a new computer](#restore-on-a-new-computer) |
| Change to a new computer | [Move a component](#move-a-component) |

## Before you begin

- Administrator or `root` rights on the host.
- A place for the copy that only administrators can read, on another computer in the end.
- A time in which the service may stop. A copy of a running component is not complete.

{% hint style="warning" %}
A backup holds the keys of the component. Whoever has it can read the data and speak as this component. Protect it like the component itself.
{% endhint %}

## What to keep

In the table, `<home>` is the [folder of the component](../reference/services-folders-and-ports.md#folders).

| Component | Keep a copy of |
| --- | --- |
| Control Plane | `<home>/etc` with the settings and the keys, `<home>/var/lib` with the certificate authority, `<home>/database/etc` and `<home>/database/var/lib` with the database, or your own PostgreSQL when you use one |
| Atlas Indexer, Forecast Indexer | `<home>/etc` with the settings, and `<home>/var/lib` with the key, the records and the legal holds |
| Each of them with a data folder of your choice | This folder too. `polarstrike-setup status` shows it |
| Node | Nothing. A new Node joins with a new token and gets the same Node Policy |
| Keystone Scanner | Your settings file, when you wrote one |

Nobody has to save `<home>/database/var/lib/received`, `<home>/database/var/deployment`, the folders `run` and `tmp` in `var`, and the programs in `releases`. `deployment` has the key with which this host proves itself to other Control Planes. Do not copy it to another host. In `received`, a Control Plane replica keeps changes of the leader that it has not put into its database yet, and it gets them again from the leader. With a data folder of your choice, `received` lies there in the folder `ControlPlane-database`.

## Back up the Control Plane

The Control Plane and its database are two services. Stop both, first the Control Plane, and start them again in the other order.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo systemctl stop polarstrike-control-plane polarstrike-database
sudo sh -c 'umask 077; tar -C /opt/PolarStrike/Suite/ControlPlane -czf /root/control-plane-backup.tar.gz etc var/lib database/etc database/var/lib'
sudo systemctl start polarstrike-database polarstrike-control-plane
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
The third line lets only administrators open the folder of the backup.

```powershell
$component = "$env:ProgramFiles\PolarStrike\Suite\ControlPlane"; $backup = 'D:\Backup\ControlPlane'
New-Item -ItemType Directory -Force $backup | Out-Null
icacls $backup /inheritance:r /grant '*S-1-5-32-544:(OI)(CI)F' '*S-1-5-18:(OI)(CI)F' | Out-Null
Stop-Service polarstrike-control-plane; Stop-Service polarstrike-database
foreach ($folder in 'etc', 'var\lib', 'database\etc', 'database\var\lib') { robocopy "$component\$folder" "$backup\$folder" /MIR /R:2 /W:5 /NFL /NDL }
Start-Service polarstrike-database; Start-Service polarstrike-control-plane
```

`robocopy` ends with a number below 8 when it copied everything.
{% endtab %}
{% endtabs %}

With a data folder of your choice, copy its two folders too while both services are stopped, for example `/srv/data/PolarStrike/Suite/ControlPlane` and `/srv/data/PolarStrike/Suite/ControlPlane-database`. The database is in the second one and not in `database/var/lib`.

With your own PostgreSQL, leave out the service `polarstrike-database` and the two folders below `database`. Copy your database while the Control Plane is stopped, so that the database and the keys fit together:

```sh
pg_dump --host db.example.com --username polarstrike --format custom --file polarstrike.dump polarstrike
```

Do this before a move. Every night, the [backup of the Control Plane](backup.md) does the same without a stop.

## Back up an Indexer

There are two ways. Both need the service to be stopped.

| Way | What it is good for |
| --- | --- |
| Make a snapshot | The records, the legal holds and the key of the Indexer. The program reads every file back, so you know that the copy is good. Use it regularly, and to go back after a loss. |
| Copy the folders | The settings are in it too. Use it only to move the Indexer to another computer, and leave the old one stopped. After a loss, take a snapshot: with an older copy of the folders, the Indexer does not know that its records are from before. |

### Copy the folders of an Indexer

The examples are for an Atlas Indexer. When it has a data folder of your choice, copy this folder the same way.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo systemctl stop polarstrike-atlas-indexer
sudo sh -c 'umask 077; tar -C /opt/PolarStrike/Suite/AtlasIndexer -czf /root/atlas-indexer-backup.tar.gz etc var/lib'
sudo systemctl start polarstrike-atlas-indexer
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
$component = "$env:ProgramFiles\PolarStrike\Suite\AtlasIndexer"; $backup = 'D:\Backup\AtlasIndexer'
New-Item -ItemType Directory -Force $backup | Out-Null
icacls $backup /inheritance:r /grant '*S-1-5-32-544:(OI)(CI)F' '*S-1-5-18:(OI)(CI)F' | Out-Null
Stop-Service polarstrike-atlas-indexer
foreach ($folder in 'etc', 'var\lib') { robocopy "$component\$folder" "$backup\$folder" /MIR /R:2 /W:5 /NFL /NDL }
Start-Service polarstrike-atlas-indexer
```
{% endtab %}
{% endtabs %}

### Make a snapshot

A snapshot has everything that makes a new installation this Indexer again. Who has it can play the Indexer, so keep it as safe as the Indexer itself. See [Copy and restore the data](../reference/commands.md#copy-and-restore-the-data).

## Restore on the same computer

Use this when the program is still installed, and its data or its settings are lost or damaged.

### The Control Plane

{% tabs %}
{% tab title="Linux" %}
The old folders stay beside the new ones under another name, because old and new files must not mix.

```sh
sudo systemctl stop polarstrike-control-plane polarstrike-database
cd /opt/PolarStrike/Suite/ControlPlane
for folder in etc var/lib database/etc database/var/lib; do sudo mv $folder $folder.old; done
sudo tar -C /opt/PolarStrike/Suite/ControlPlane -xzf /root/control-plane-backup.tar.gz
sudo ./current/bin/polarstrike-setup repair
sudo systemctl start polarstrike-database polarstrike-control-plane
```

Delete the four folders that end with `.old` when everything works. They hold keys and data too.
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
These commands make the four folders equal to the backup. What is only in the folder of the component is deleted.

```powershell
$component = "$env:ProgramFiles\PolarStrike\Suite\ControlPlane"; $backup = 'D:\Backup\ControlPlane'
Stop-Service polarstrike-control-plane; Stop-Service polarstrike-database
foreach ($folder in 'etc', 'var\lib', 'database\etc', 'database\var\lib') { robocopy "$backup\$folder" "$component\$folder" /MIR /R:2 /W:5 /NFL /NDL }
& "$component\current\bin\polarstrike-setup.exe" repair
Start-Service polarstrike-database; Start-Service polarstrike-control-plane
```
{% endtab %}
{% endtabs %}

The repair gives the files back to the account of the service. Without it the service cannot read them.

With your own PostgreSQL, bring the database back into an empty database before you start the service:

```sh
pg_restore --host db.example.com --username polarstrike --dbname polarstrike polarstrike.dump
```

### An Indexer

When another Indexer [keeps a copy](plan-your-indexers.md#keep-a-copy-on-another-computer), you need no snapshot. [Remove the Indexer](manage-an-indexer.md#remove-an-indexer), and the copy goes on for it. Then let it join as a new one with an empty folder.

Without a copy, bring the newest snapshot back. First move the folder with the lost records away, because a restore never replaces records. With a data folder of your choice, `polarstrike-setup status` shows where it is.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo systemctl stop polarstrike-atlas-indexer
cd /opt/PolarStrike/Suite/AtlasIndexer
sudo mv var/lib/indexer/records var/lib/indexer/records.old
sudo ./current/bin/polarstrike-indexer restore --from /srv/backup/2026-12-24
sudo systemctl start polarstrike-atlas-indexer
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
$component = "$env:ProgramFiles\PolarStrike\Suite\AtlasIndexer"
Stop-Service polarstrike-atlas-indexer
Move-Item "$component\var\lib\indexer\records" "$component\var\lib\indexer\records.old"
& "$component\current\bin\polarstrike-indexer.exe" restore --from D:\Backup\2026-12-24
Start-Service polarstrike-atlas-indexer
```
{% endtab %}
{% endtabs %}

What came after the snapshot is missing, except for what the senders and the other Indexers still have. Delete `records.old` when everything works. When only the settings file is lost, bring `etc` back from a copy of the folders, and run `polarstrike-setup repair`.

## Restore on a new computer

1. Prepare the same version of the component, or a newer one, without starting it. For a Control Plane, see [Install without starting](install-the-control-plane.md#install-without-starting). For an Indexer, see [Prepare an image](install-by-hand.md#prepare-an-image). When the old one had a data folder of your choice, give the same one with `--data-dir`.
2. Copy the backup back to the same places.
3. Run `repair`. It gives the files to the account of the service.
4. Run `install`. It keeps the settings and the keys, starts the service and waits until it is ready. It asks for no token, because the identity came with the copy.

The last three steps for a Control Plane:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo tar -C /opt/PolarStrike/Suite/ControlPlane -xzf /root/control-plane-backup.tar.gz
sudo /opt/PolarStrike/Suite/ControlPlane/current/bin/polarstrike-setup repair
sudo /opt/PolarStrike/Suite/ControlPlane/current/bin/polarstrike-setup install
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
$component = "$env:ProgramFiles\PolarStrike\Suite\ControlPlane"; $backup = 'D:\Backup\ControlPlane'
foreach ($folder in 'etc', 'var\lib', 'database\etc', 'database\var\lib') { robocopy "$backup\$folder" "$component\$folder" /MIR /R:2 /W:5 /NFL /NDL }
& "$component\current\bin\polarstrike-setup.exe" repair
& "$component\current\bin\polarstrike-setup.exe" install
```
{% endtab %}
{% endtabs %}

For an Indexer with a copy of its folders the names change.

From a snapshot:

1. [Install the Indexer](install-by-hand.md) on the new computer with the address and the fingerprint of the Control Plane, but without a token. So it has its settings and does not start. The sheet **Add Indexer** shows the fingerprint.
2. Bring the records back.
3. Join the Control Plane with a new token. Make it for the same technology and with the same choice under **What it does**.

With a package that is installed already and has not joined, the first command below does step 1:

{% tabs %}
{% tab title="Linux" %}
```sh
cd /opt/PolarStrike/Suite/AtlasIndexer/current/bin
sudo ./polarstrike-setup install --control-plane-url https://cp.example.com:8443 --authority-sha256 FINGERPRINT
sudo ./polarstrike-indexer restore --from /srv/backup/2026-12-24
sudo ./polarstrike-setup enroll --token-file /root/polarstrike-token
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
Set-Location "$env:ProgramFiles\PolarStrike\Suite\AtlasIndexer\current\bin"
.\polarstrike-setup.exe install --control-plane-url https://cp.example.com:8443 --authority-sha256 FINGERPRINT
.\polarstrike-indexer.exe restore --from D:\Backup\2026-12-24
.\polarstrike-setup.exe enroll --token-file "$env:ProgramFiles\PolarStrike\Enrollment\token"
```
{% endtab %}
{% endtabs %}

The Control Plane knows its key, so it is the same Indexer as before, with its name, its policy and its records. Do not remove it in the Console meanwhile: when other Indexers stay, a removed one comes back only as a new and empty one.

When another Indexer [keeps a copy](plan-your-indexers.md#keep-a-copy-on-another-computer), you need no snapshot after the loss of a computer. Remove the lost Indexer, and the copy goes on for it. Then add a new one with a new token.

A License belongs to the deployment. So a Control Plane that you restored with its keys goes on with it on new hardware, and the next request file takes it over for the new computer. See [Import a License](../administration/import-a-license.md#when-the-computer-of-the-license-is-gone).

{% hint style="warning" %}
Never let the old and the new computer run with the same identity at the same time.
{% endhint %}

## Move a component

### Move the Control Plane

1. [Back up the Control Plane](#back-up-the-control-plane), but start neither service again. Keep both from starting with the computer:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo systemctl disable --now polarstrike-control-plane polarstrike-database
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
foreach ($name in 'polarstrike-control-plane', 'polarstrike-database') { Stop-Service $name; Set-Service $name -StartupType Disabled }
```
{% endtab %}
{% endtabs %}

2. [Restore it on the new computer](#restore-on-a-new-computer).
3. Let the name of the Control Plane lead to the new computer. Nodes find it there by themselves, and the new computer calls the Indexers. When the name changes too, see [Rename the Control Plane](change-an-installation.md#rename-the-control-plane).
4. Open its ports in the firewall of the new computer, and let it reach ports 8444 and 8445 of the Indexers.
5. Look at **Infrastructure**, **Nodes** and **Indexers** in the Console. When everything is online, [remove the old installation](remove-software.md) and erase it: it still holds all keys.

### Move an Indexer

Copy its folders, keep the old one stopped and restore it on the new computer, with the same steps as for the Control Plane. Give the new computer the name under which the others reach the Indexer. When this name changes, [change it](change-an-installation.md#change-a-name-or-a-port) and let the Indexer join again with a new token. It stays the same Indexer with the same records.

To take new records without a break, add a second one first. It gets the new records as soon as the old one takes none. Searches read both. Keep the old one until its records are old enough to go, then remove it. See [Manage an Indexer](manage-an-indexer.md#let-an-indexer-take-no-new-records).

### Move a Node

[Enroll the new host](enroll-a-node.md) with the same Node Policy. Then select **Revoke and remove** on the page of the old Node and [remove the software](remove-software.md) there.

### Move the data to another drive

Setup does not move data. So install the component again on the same computer, with the new folder:

1. Make a backup of all its folders and look into it. The next step deletes the originals. An Indexer that keeps data under a legal hold cannot be erased, so leave its data where it is.
2. [Remove the component and erase what is left](remove-software.md#erase-what-is-left).
3. Prepare it again with `--data-dir` and the new drive. Setup makes a folder below it. See [Data on another drive](../reference/services-folders-and-ports.md#data-on-another-drive).
4. Copy the folders in this table into the new data folder, and name them in the settings file with their full path. Everything else goes back to its old place.
5. Run `repair`, then `install`.

| Component | Folder in the backup | Folder in the new data folder | Setting |
| --- | --- | --- | --- |
| Atlas Indexer, Forecast Indexer | `var/lib/indexer` | `indexer` | `folder` under `[indexer]` |
| Control Plane | `database/var/lib/18` | `18` in the folder `ControlPlane-database` | `data_dir` in `<home>/database/etc/polarstrike-database.toml` |
| Control Plane | `var/lib/event-store` | `event-store` | `path` under `[event_store]` |
| Control Plane | `var/lib/artifacts` | `artifacts` | `artifacts_dir` under `[updates]` |

## Check that it worked

`polarstrike-setup status` says in one sentence when something needs attention. For an Indexer, stop the service and compare all data with its checksums. See [Check the stored data](../reference/commands.md#check-the-stored-data).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The Control Plane says that keys are missing and names them | The copy of `etc/secrets` is not complete. | Bring the named files back from the backup, then run the same command again. Setup never makes new keys beside old data. |
| "The settings file" is missing | `etc` was not copied back. | Bring it back, run `repair`, then `install`. |
| "The data of this component is not in" the folder | The drive is not connected, or the folder was not copied. | Connect the drive or copy the folder, then run the same command again. |
| The service cannot read a file | The files belong to the account that copied them. | Run `polarstrike-setup repair`. |
| The Control Plane says that this computer ran it before and names a key | The file of the License belongs to a key that is not there. | Bring the key back from the backup. Without a backup, do what the sentence says and import the License again. |
| Setup refuses the version, because it cannot read the data | The program is older than the one that wrote the backup. | Install the version that the sentence names, or a newer one. |
| `restore` refuses the snapshot | The snapshot is not complete or was changed, a newer version made it, or this Indexer has records already. The sentence says which. | See [Copy and restore the data](../reference/commands.md#copy-and-restore-the-data). |

## Next steps

- [Repair or recover an installation](repair-or-recover-an-installation.md)
- [Change an installed component](change-an-installation.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Remove software from a host](remove-software.md)

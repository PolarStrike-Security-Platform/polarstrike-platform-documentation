---
description: "Save the Control Plane every night in one sealed file, keep the recovery code, bring one deleted thing back, and bring everything back on a new computer."
tags: [Platform, Infrastructure, Backup, Recovery]
publishedAt: "2026-12-24"
updatedAt: "2027-01-01"
---

# The backup of the Control Plane

Every night the platform saves itself in one sealed file. You choose where it goes, and you keep the code that opens it. The page is **Administration**, **Backup**.

| You want to | Read |
| --- | --- |
| Know what the file holds | [What is saved, and what is not](#what-is-saved-and-what-is-not) |
| Choose where it goes | [Name a place](#name-a-place) |
| Open a backup without the platform | [Keep the recovery code](#keep-the-recovery-code) |
| Know that the backup is good | [Look at the nights](#look-at-the-nights) |
| Bring back a user, a case, a dashboard, a policy or the settings of a page | [Bring one thing back](#bring-one-thing-back) |
| Look at an older day | [Open a backup of another day](#open-a-backup-of-another-day) |
| Go on when every Control Plane is lost | [Bring everything back](#bring-everything-back) |

A replica is no backup. It takes over when a computer fails, but it also has every mistake a second later: what somebody deletes on the leader is deleted on a High replica too.

## What is saved, and what is not

| In the file | Not in the file |
| --- | --- |
| The database: users, roles, settings, policies, Detection Rules, cases, findings, the audit trail | Logs. They lie on the Indexers, and their copies on other Indexers |
| All keys of the deployment, with its certificate authority | The settings file of each computer, such as its ports and its name |
| | Nodes and Indexers. A Node joins again with a new token. For an Indexer, see [Back up an Indexer](back-up-and-move.md#back-up-an-indexer) |

The file is sealed while it is made. Nothing of it ever lies unsealed on a disk or in a store. Only your platform can make a file that opens with your recovery code, so a file that somebody else puts between your backups is refused.

**With your own PostgreSQL**, the file holds only the keys. The administrator of your PostgreSQL makes the backup of the data. Your PostgreSQL holds the data, and the platform does not know how many copies it has.

## Who can do what

| Action | Permission |
| --- | --- |
| Open the page | `backup:read` |
| Name, test and remove the place, make a recovery code | `backup:manage` |
| Open a backup and bring one thing back | `backup:bring_back` |
| Fetch the newest file with an API key | `backup:fetch` |

`backup:bring_back` can be given in a tenant too. A person who has it there finds and brings back only what belongs to this tenant. It opens the backup and nothing else: a thing comes back only for a person who may also change it on its own page. The other three permissions exist only for the platform.

## Name a place

1. On **Backup**, select **Set a place**.
2. Choose the kind of place.

| Kind | What to know |
| --- | --- |
| **Object store** | A bucket of S3 or of a store that speaks like it. Give the access key only the right to write and to read. Set a lock time of 14 days in the bucket, so that nobody can delete a file before |
| **Another computer fetches it** | The safest one. The platform knows no way to that computer, so nobody who breaks into the platform reaches the files there |
| **Folder** | A folder on another computer, or on a disk that the platform does not use. Every Control Plane that may lead has to reach it under the same path |

3. Select **Save and test**. The platform writes a small file there and reads it back. It says so when something is missing.

The platform never deletes a backup and never writes over one. How long you keep the files is your choice at the place. Keep at least 14 days, and one file of each month.

When a store lets the access key delete files, the page says: "This place lets the platform delete backups. Somebody who breaks into the platform can do it too." Take this right away from the key.

### Let another computer fetch it

Make an [API key](../identity/create-an-api-key.md) that has only the permission `backup:fetch`, while you work in the platform and not in a tenant. Under **Allowed IPs or CIDRs**, name only the computer that fetches. The sheet **Place for the backup** shows the command for it. Let this computer run it once a day.

The key reaches only this file, and the file is sealed. The Control Plane that made a backup keeps the last two in `<home>/var/lib/backups`, so fetch every day. The answer carries the SHA-256 of the file in the header `Repr-Digest` (`sha-256=:…:` in Base64), so that computer can prove that its copy is whole.

### A folder on Windows and on Linux

- You type the folder under **Path**. It is a folder of the host of the Control Plane or of another computer, not of your own computer, so the Console has no dialog to choose it.
- The account of the Control Plane has to be able to make files there. On another computer with Windows, this is the account of the host, such as `EXAMPLE\HOST1$`. The page names the account when the right is missing.
- Name a folder on another computer with its full path, `\\server\backup`. A service knows no drive letter of a person.
- On Linux, take no folder below `/home`, `/root`, `/run/user`, `/usr`, `/etc`, `/boot`, `/tmp` or `/var/tmp`. The service cannot write there. Mount the folder when the host starts.

## Keep the recovery code

The code has eight groups of four letters and digits. It does two things: it opens every backup when no Control Plane is left, and it has to agree when somebody changes the keys of the platform after a theft.

{% hint style="danger" %}
Keep the recovery code outside of these computers, on paper or in a safe. Nobody can show it again, and we do not have it either. When all Control Planes are lost and the code is lost too, nobody can open a backup, and everything that the platform knew is gone.
{% endhint %}

Setup shows the code at the end of the first installation. Without one, no backup is made. Then select **Make a recovery code** on the page.

**New recovery code** makes another one:

| You enter | What happens |
| --- | --- |
| The present code | The new one counts at once |
| Nothing, because the code is lost | The new one opens all backups from now on. It counts for changing the keys only after 14 days, and all administrators are told. So nobody who sits at your screen for a minute gets the keys |

A backup opens with the code of its day. Keep the old code as long as you keep files from its time.

## Look at the nights

The backup is made at 02:00, in the time of the computer that makes it. When there is a replica, a replica makes it, so that the leader is not disturbed. When it fails, another Control Plane tries it again an hour later.

| State | What it means |
| --- | --- |
| **Stored** | The file is complete at its place |
| **Not fetched yet** | It lies on the Control Plane that made it, and no other computer has it |
| **Fetched** | Another computer has the whole file |
| **Failed** | There is no file. The sentence below says why |

Every 30 days the platform opens the newest file beside its own database, counts the rows and compares them. **Opened and counted** says when. So you know that the file can be used before you need it.

After two days without a good backup, all administrators get a notification.

## Bring one thing back

You can bring back what a person made with work: a user, a case, a dashboard, a policy, the settings of a page. Everybody goes on working meanwhile.

1. In the row of the night, select **Bring something back**. The backup is opened, which takes some minutes.
2. Choose the kind and search for the name. **Today** says whether the thing is there, is different or is gone.
3. Select **Compare and bring back**. The sheet shows what was then, and what is different today.
4. Select **Bring back**, or **Put back what was then** for a thing that is still there. Confirm that it is you.
5. Read what the sheet says at the end. It names what you have to do now.

You find only what you may change on its own page. Whoever may not change roles brings no role back, and in a tenant you find only what belongs to this tenant. A private search or dashboard is found only by the person who owns it, also when it was shared at that time.

### What can come back

| Of | Kinds |
| --- | --- |
| **The platform** | Users, roles, tenants, sign-in providers, Node Policies, Node groups, engine pools, webhooks, syslog servers, the mail account, saved views and saved searches |
| **Atlas** | Cases, Detection Rules, dashboards, visualizations, report schedules, playbooks, baselines, data views, budgets, drafts of packs, sources of indicators, Indexer Policies and Indexer groups |
| **Keystone** | Scan targets, network zones, import sources, report schedules and compliance frameworks |
| **Forecast** | Intelligence objects, indicators, watches, automation rules, enrichers, warning lists, audiences, Trusted Circles and organizations |
| **Polaris** | Facts about your environment, sources for investigations, SIEM connectors and descriptions of connections |
| **Frontier** | Security Policies, kinds of sensitive data, entries of the detection library and connected apps |
| **Settings** | The settings of one page as a whole: the security policy of a tenant, the configuration of the Control Plane, the defaults, risk scoring, the price of the storage, the models for each use, and the settings of Keystone, Polaris and Frontier |

### How it comes back

Everything that belongs to a thing comes with it: a case with its comments, tasks, files and history, a Detection Rule with its versions and exceptions, a tenant with everything that it has in the database.

| It comes back | Afterwards |
| --- | --- |
| A policy | It is a draft. Look at it, then publish it on its page. It is signed and sent like every other new version, and what works today goes on until then. A Node Policy or an Indexer Policy with a setting that this version no longer has comes back too. Save it once before you publish it. See [A policy from an earlier version](publish-a-node-policy.md#a-policy-from-an-earlier-version) |
| What runs or sends by itself, such as a Detection Rule, a playbook, a report schedule or a webhook | It is switched off, until you have looked at it. When one that is still there has to be switched off before it gets its old values, the sheet says so |
| A user or a sign-in provider | It is switched off. The sheet names the roles and groups of a user, and you give each one again that is still right |
| A role | Nobody has it. You can bring back only a role that can do no more than you can |
| A dashboard, a view or a search | It is shared with nobody by name. Share it again |
| A tenant | Its Nodes and Indexers join again |

**The page of a thing decides.** Values that this page does not allow today are refused, and the sheet gives its reason, for example when a limit is lower now. When a thing needs another one that is gone, the sheet names it: "Bring back the user Anna first."

A tenant comes back piece by piece, and nobody can sign in there before it is whole. When this stops in the middle, bring it back again. It goes on where it stopped.

### What does not come back this way

- **What lets somebody in.** Sessions, API keys, certificates, tokens and the members of roles and groups never come back alone.
- **What was deleted for good.** This is a tenant or an Index for which somebody chose to delete it for good. The platform keeps this decision, also when an old backup still has the data.
- **A tenant in the bin.** It is still there for 30 days. Take it out of the bin instead.
- **What a pack brought.** Install the pack again.
- **What keeps its own versions.** A Detection Rule, an intelligence object, an indicator and an entry of the detection library that are still there go back on their own page, and so do the settings policies of Atlas and the settings of Forecast. A source of Forecast is retired and never deleted, so start it again there.
- **Intelligence that you may not read.** What you find in Forecast depends on what you may read there today.
- **What the platform finds by itself**, such as alerts, findings and the state of a run. Only [the whole platform](#bring-everything-back) brings it back.

## Open a backup of another day

- **A night in the list**: select **Bring something back** in its row.
- **A moment of today**: with a Normal or a Low replica, select **Open a moment**. A Normal replica can show each moment of the last hour, a Low one of the last day. This is the fastest way after a mistake, and the replica goes on when you close it.
- **An older file**: bring it from its place to your computer, then select **Open a file**. Under **Backup file**, select **Choose a file** and choose it, or drop it there. Then select **Open**. It must be a backup of this platform.

An opened backup is closed after an hour in which nobody used it. **Close the backup** ends it before.

## Bring everything back

Use this when no Control Plane is left. While a replica is left, [let it lead](when-a-control-plane-is-down.md#when-nobody-leads) instead: it has newer data than every backup.

You need the newest file, the recovery code of its day, and a new computer with Windows or Linux. The system can be another one than before.

1. [Install the Control Plane](install-the-control-plane.md) on the new computer, with the name that your platform had. Take the version of the backup or a newer one. Make no administrator there.
2. Stop the service **PolarStrike Control Plane**. Its database service keeps running.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo systemctl stop polarstrike-control-plane
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
Stop-Service polarstrike-control-plane
```
{% endtab %}
{% endtabs %}

3. Bring the file back. The command asks for the recovery code and reads the whole file. Then it asks the Control Planes of that time whether one of them still runs. When none answers, write `yes`. Only then it changes something.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/ControlPlane/current/bin/polarstrike-control-plane restore /srv/backup/FILE_NAME
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\ControlPlane\current\bin\polarstrike-control-plane.exe" restore D:\Backup\FILE_NAME
```
{% endtab %}
{% endtabs %}

4. Start the service again.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo systemctl start polarstrike-control-plane
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
Start-Service polarstrike-control-plane
```
{% endtab %}
{% endtabs %}

5. Let the name of the platform lead to the new computer. Nodes find it there by themselves. The new computer calls the Indexers, so it has to reach their ports.

When the command breaks off, run it again. The service does not start before everything is back.

### What is different afterwards

- Everybody signs in again.
- The other Control Planes of that time are not in the list any more. One that still runs [joins again](control-planes.md#add-a-control-plane).
- **What somebody took away after that night is there again.** Look at the users, their roles and the API keys, and take it away once more. A tenant that was deleted for good after that night is there again too.
- The License goes on. The next request file takes it over for the new computer. See [Import a License](../administration/import-a-license.md#when-the-computer-of-the-license-is-gone).
- Settings that lie in the settings file of the computer, such as ports, are the ones of the new installation.
- Logs that came in after that night are still on the Indexers.
- Every Node and Indexer gets its configuration once more. The number of its version is much higher than before, so that nobody takes it for an old one.
- **A Node that joined after that night, or that got a new certificate since, is refused.** It stays offline in the list, or is not in it. [Join it again](change-an-installation.md#join-again). Its data stays.
- **An Indexer that joined after that night is not in the list.** [Join it again](change-an-installation.md#join-again) with its records. One that is in the list needs nothing, also with a newer certificate: the Control Plane knows its key.

### With your own PostgreSQL

Install the Control Plane with the address of a new, empty database in your PostgreSQL, and stop its service. Then the administrator brings the data back into this database. After that, run `restore` with the file of the platform: it brings back the keys. When only the keys are lost, the same command brings them back beside the data that is there.

The administrator can also bring back data of an earlier day while the keys are still there. The leader then asks the Indexers what was changed after that day:

- A Control Plane that somebody had removed stays removed.
- A message names each Control Plane that was added after that day. Add it again.
- When an Indexer does not answer, this takes up to 10 minutes. In this time no Control Plane can be added or changed.

The rest is as [above](#what-is-different-afterwards): users, roles and API keys that somebody took away after that day are there again.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "There is no recovery code." | No backup is made without one | Select **Make a recovery code**, and write it down |
| "A thing comes back only for a person who may change it on its own page" | You have the permission for the backup, but none for the things in it | Ask an administrator for the permission of that page, such as **Manage roles** for a role |
| "Its page does not allow these values any more" | The rules of the page changed after that day | The rest of the sentence says what is not allowed. Make the thing anew on its page with values that are |
| "The folder does not take the file" | The account of the Control Plane has no right to make files there, or the disk is full | The sentence names the account. Give it the right, or make room |
| "This backup lies at a place that was named before." | The place was changed after that night | Bring the file from the old place and select **Open a file** |
| "The file is damaged, or somebody changed it." | Some bytes of it are not the ones that the platform wrote, or the platform did not make it | Take the backup of another night, and look who can write to the place of the backups |
| "Other people work with 2 backups at the moment" | Each open backup is a second database, so two can be open at the same time | Try again in a few minutes. A backup that nobody used for 10 minutes makes room |
| "The folder does not answer" | The computer with the folder is away or its connection hangs | Look whether that computer runs and whether the Control Planes reach it. The platform tries again every hour |
| "Nothing of the file moved any more" | The place or a disk did not answer for a long time | Look whether the place can be reached and has room. The platform tries again by itself, on another Control Plane if there is one |
| "This backup belongs to another platform." | The file comes from another deployment | It opens only on an empty computer with its own recovery code |
| The recovery code does not open the backup | One letter is wrong, or another code was made after that day | Compare each letter. Enter the code that counted on the day of the backup |
| `restore` says that the platform is not lost | A Control Plane of that time still runs | Let it lead, and add this computer there. To go back to the backup all the same, switch it off for good first |
| `restore` says that this Control Plane has its data | It brings everything back only on a computer without data | Bring back [one thing](#bring-one-thing-back), or take a new computer |
| "The database can be older than what the Indexers know" | Data of an earlier day came back, and the leader asks the Indexers first | Wait 10 minutes at most, then try again. Start the Indexers that are down |
| `restore` asks for an update first | The backup comes from a newer version than the one here | Install that version or a newer one |

## Next steps

- [Several Control Planes](control-planes.md)
- [When a Control Plane is down](when-a-control-plane-is-down.md)
- [Back up, restore and move a component](back-up-and-move.md)
- [Permissions](../reference/permissions.md)

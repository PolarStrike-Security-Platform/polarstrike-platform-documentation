---
description: "Update the whole platform to a new version: say when it begins, follow each Control Plane, Indexer and Node, stop it, bring everything back, or update by hand on a computer."
tags: [Platform, Infrastructure, Updates, Releases]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Update Nodes, Indexers and the Control Plane

The whole platform has one version. When a new one arrives, you say once when it may begin. Then the Control Plane that leads updates everything in the right order, one after the other, and each only while another one can do its work. When a computer does not work with the new version, it goes back to the version before by itself.

**Administration**, **Software** shows which version everything has, what is updated now, and why something waits.

| You want to | Read |
| --- | --- |
| Update to a new version | [Begin with an update](#begin-with-an-update) |
| Say when updates may begin | [Choose when updates begin](#choose-when-updates-begin) |
| See how far it is, or why something waits | [Follow an update](#follow-an-update) |
| Stop it, or go back to the version before | [Stop an update or bring everything back](#stop-an-update-or-bring-everything-back) |
| Update one computer before the others | [Update one of them now](#update-one-of-them-now) |
| Update without internet | [Bring a version as a file](#bring-a-version-as-a-file) |
| Know what happens meanwhile | [What happens during an update](#what-happens-during-an-update) |
| Know what a new version does with what an earlier one saved | [What an earlier version saved](#what-an-earlier-version-saved) |
| Know why a version is not offered any more | [When a version was withdrawn](#when-a-version-was-withdrawn) |
| Update without the Console | [Update by hand](#update-by-hand) |

## Before you begin

- The Control Plane needs a way to get new versions: its release source, or a file. See [Publish installer artifacts](publish-installers.md).
- Name a place for backups. Before a version that changes the database, the platform makes a backup when the last one is older than a day. Without a place there is none. See [Backups](backup.md).
- With a single Control Plane, nobody can sign in while it is updated, usually for less than a minute. Nodes keep their logs and send them afterwards. With a replica the platform goes on. See [Several Control Planes](control-planes.md).
- Read what changes. The page of the version in PolarStrike Cloud also shows whether a security advisory affects it. See [Download the software](../download-software.md) and [Read security advisories](../read-security-advisories.md).

## Begin with an update

1. Open **Administration**, **Software**. When a new version is there, the page says "Version 1.4 is ready" and about how long it needs. **What is new** lists the changes.
2. Select **Update in the next window**, or **Update now**. Now means that it waits for no window.

Everybody who looks after the platform also gets a notification about a new version.

The tab **Versions** lists all versions that are known. Select one to read what is new in it. Under **More actions** you can begin with it too, for example with an older one than the newest.

When you skipped many versions, the newest one may not be able to follow yours directly. Then the version in between goes first, with an update of its own, and the newest one follows after it. When the version in between is not here, the page names the file to bring.

## Choose when updates begin

On the tab **Updates**, select **Change** beside **When updates begin**.

| Setting | What it means |
| --- | --- |
| **After a yes** | A new version waits until a person begins it. This is how a new platform starts. |
| **By itself in the window** | A new version begins without a yes in the next window. |
| **Window** | The days, the time it opens and closes, and the time zone. Each building has its own. Until you choose one, it is Saturday and Sunday from 02:00 to 06:00. |

A step begins only while the window is open and enough of it is left. A step that has begun is finished. When the window closes, the platform works with both versions until the next one opens. See [Different versions side by side](#different-versions-side-by-side).

Some Nodes can have a window of their own, for example those in a factory that stands still on Sundays. Set it in their Node Policy. See [Publish a Node Policy](publish-a-node-policy.md).

**A version that closes a fault that an attacker can use** says so on the page. With **By itself in the window** it begins at once and takes everything that others can stand in for. The rest waits for its window. With **After a yes** it waits for you.

## Follow an update

The first lines say how many have the new version, what comes next and when it is over. The table below has a row for each Control Plane, Indexer and Node with its version and state. The column **Next, or why not** says why something waits.

| State | What it means |
| --- | --- |
| **Waits** | Its turn comes later. |
| **Ready** | It has its package and can be updated. |
| **Needs something first** | The computer says what is in the way, such as too little free space. You hear about it before the window opens. |
| **Is updated**, **Starts** | It changes over now. |
| **Is watched** | It works, and the platform looks whether it stays so. |
| **Done** | It has the new version. |
| **Went back** | It did not work with the new version and has the one before again. |
| **Left out** | It did not begin in time. It is tried again when it answers. |

Nodes go in groups. The first one has one Node of each sort, for example one on Windows Server and one on Linux. Each later group is about five times as large. **Groups of Nodes** shows how far each one is.

An administrator of a tenant sees the Nodes and Indexers of the tenant on their own pages, in the section **Software**.

## Stop an update or bring everything back

**Stop**: nothing more begins. What is being updated is finished. **Try again** goes on.

An update stops by itself when the new version does not work on a computer. The page then says which computer it was and why. After you corrected the cause, select **Try again**.

**Everything back to** and the version before: everything that has the new version gets the one before again, in the opposite order. No log and no setting is lost. You also find this in the row of the last update under **Earlier updates**. It is possible as long as every computer still has the version before and the database works with it.

## Update one of them now

Select it in the list, then **More actions** and **Update now**. On the page of an Indexer or Node, the section **Software** has **Update now** too. It goes next and waits for no window. It still waits until another one can do its work.

When nobody can stand in for it, the page says what it waits for. Select **Update now** again and then **Update without cover** to do it all the same. What only this one does stands still until it is back. The Console asks you to prove again who you are.

You cannot give a single computer another version than the platform has.

## Bring a version as a file

A deployment without internet gets each version as one file with all packages.

1. Open the tab **Versions** and select **Bring a version**.
2. Under **Release file**, select **Choose a file** and choose the file on your computer, or drop it there. The sheet shows its name and its size.
3. Select **Bring it**. The signature of the file is checked before anything is kept.
4. Begin with the version as described above.

## What happens during an update

### In the days before

As soon as you said yes, each computer loads its package and tries whether it can be installed: the signature, the free space, the settings. Nothing stops for that. What is in the way stands beside its row, and it is tried again every 15 minutes. So the window is only for the change itself.

### In this order

1. **Control Planes that are replicas.** Each one starts again with the new version.
2. **The lead moves** to a replica that has the new version, and the former leader is updated. After an hour the lead goes back to it.
3. **Indexers**, one after the other. With replicas of their logs, searches go on completely.
4. **Nodes**, in groups.

With a single Control Plane there is no lead to move, and it is updated first.

Some versions change the database. The first replica with the new version does it while the others go on working. For an hour, one of the replicas keeps the database as it was before. The page of the Control Planes says which one. If the change damaged something, you can go back to that state with it, and only what was changed since then is lost. See [Go back to an earlier state](../reference/commands.md#go-back-to-an-earlier-state).

### On each computer

The update service **PolarStrike Updater** installs the package. It comes with the first component on a computer and works on one component at a time.

1. It asks the Control Plane that leads whether the component may stop now.
2. The component stops in order. A Control Plane gives the lead away first, and a Node keeps the network ports of its inputs open.
3. The new version starts. This usually takes seconds.
4. The Control Plane looks whether it does its work: whether people can sign in, whether an Indexer stores and finds logs, and whether a Node can still use everything that it could use before. The first one of each kind is watched for 30 minutes, each later one for 5.
5. When something does not work, the version before starts again. This also happens when no Control Plane hears the new version for 10 minutes, and it needs neither a person nor the network. When the version before is not heard for 10 minutes either, the network was the reason and not the version: the computer is tried once more within the hour.

The package has the format that the computer was installed with: an MSI on a computer with the MSI, a DEB on a computer with the DEB. So the package manager of the computer knows the version that runs. Settings, keys, data and the identity stay.

After an update that went back, the package manager still names the newer version, while the older one runs. `polarstrike-setup status` shows both. You have nothing to repair: the next update puts it right.

The database of a Control Plane is a service of its own. An update leaves it running, unless the package brings a newer PostgreSQL. Then it changes over while the Control Plane rests, and the programs of both versions stay on the host. When the new Control Plane does not become ready, the one before starts again. The newer database stays only when the older one cannot read the data any more, and the Control Plane of before works with it.

When a computer is off, the others go on without it. It is updated as soon as it is back.

While two buildings cannot reach each other, each side updates its own computers and does not wait for the other side. See [Two buildings](two-buildings.md).

The Keystone Scanner has no service, so the Console cannot update it. Install its newer package on that computer, the way it was installed. See [Install the Keystone Scanner](/docs/keystone/scanning-fabric/install-the-scanner.md).

### What an earlier version saved

A new version reads what the version before it saved. Some of it has another form now. None of this stops the platform, and most of it needs nothing from you.

| What was saved | What the new version does | What you do |
| --- | --- | --- |
| A Node Policy or an Indexer Policy with a setting that this version no longer has | The Nodes and Indexers get their settings without it. A save of the policy takes it out. | Nothing, until you publish the policy. Then save it once first. See [A policy from an earlier version](publish-a-node-policy.md#a-policy-from-an-earlier-version). |
| The list of the Control Planes that an Indexer keeps, when the Indexer cannot read it | The Indexer asks the addresses of its settings and keeps the list that it gets there. Its log has the record `INDEXER-2013`, **The kept list of Control Planes cannot be read**. | Nothing. When the record repeats, see [An Indexer cannot read its list of Control Planes](../troubleshooting/troubleshoot-enrollment.md#an-indexer-cannot-read-its-list-of-control-planes). |
| The file in which an Indexer keeps its finished searches | The Indexer adds what the earlier version did not make, when it opens the file. | Nothing. |

## When a version was withdrawn

PolarStrike withdraws a version that nobody should install any more. On the tab **Versions** it then has the state **Not used**. Open it to read what is wrong and which version to install instead.

- The Control Plane deletes the packages of the version. It cannot be downloaded, chosen for an update or used by a join command. An update to it stops, and nothing more gets it.
- Computers that have the version keep it, and it goes on working. Update to the version that the reason names.
- The version never comes back, also when someone publishes its package again. The correction has a new version.

A Control Plane learns of it the next time it checks its release source. A Control Plane without one learns of it from the signed manifest of the next package that you publish there. So publish the new version as soon as you have it.

## Update by hand

Install the newer package on the computer with the same command as the first time. No token and no address are needed: setup keeps the values it has. See [Install by hand](install-by-hand.md).

An older package is refused, because a component may not be able to read newer data. To go back on purpose, see [Go back to an older version](repair-or-recover-an-installation.md#go-back-to-an-older-version).

Update the Control Planes first, then the Indexers, then the Nodes, and the Keystone Scanner after the Control Planes. With several Control Planes, begin with a replica. Make a backup before.

Setup lays the files down first and then asks for the turn of the component, like an update from the Console. When others need the component right now, setup waits two minutes. After that it ends without an error and says what it waits for: the version before goes on running, and the update service changes over when the turn comes. So you can start `apt`, `dnf` or your deployment tool on all computers at once, and they change over one after the other.

`polarstrike-setup resume --now` changes over at once. Setup first says what stands still meanwhile.

When a version cannot follow the installed one directly, setup names the version to install in between. Nothing is changed until then.

## Different versions side by side

While you update, older and newer programs work together. No log is lost because of that: the logs of every version that was ever released are taken.

- **A Node that was away for months** sends its logs as soon as it is back. When it is too old for the Control Plane, it gets no new settings and no commands until it is updated. Its page says so, and the update is the one command that it still gets.
- **A Node that is newer than the platform** does the same. Update the platform, or install the version that the Console offers.
- **What needs a new version** waits until every Control Plane and every Indexer has that version for 14 days, for example a pack that asks for it. Within these 14 days you can go back to the version before. After that a Control Plane with an older version leaves the database alone, and an older Indexer cannot join.
- **An Indexer or a Control Plane that is away** holds this up until it is back and updated, or until you remove it.
- **A Control Plane that is older than its database allows** changes nothing, never leads and answers every request with a sentence that says so. Its service keeps running, and it works again as soon as it is updated. `can_go_back_to` in `manifest.json` of a package names the oldest version that still works with the changed database.
- **A page that was open before the update** goes on working. It loads the new Console when you open another page, and asks first when you have typed something.

## Who can do what

| You want to | Permission |
| --- | --- |
| See the updates of the platform | `updates:read` and `control_plane:read` |
| Begin, stop or bring back an update, bring a version, change the window | `updates:manage` and `control_plane:manage` |
| See the version and the update of a Node or Indexer of your tenant | `updates:read` |
| Update a Node or Indexer of your tenant now | `updates:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "Waits for ix-2, because otherwise nobody could show the logs of ix-5." | Another one that should stand in is off or not ready. | Start it, or remove it when it is gone for good. |
| "A backup is being made. It goes on after that." | The version changes the database, and that would end the backup. | Nothing. |
| "There is no backup yet. Make one first." | A place for backups is named, but no backup came to its end. | Open **Backup** and read why the last one failed. |
| "Goes on when everything has had version 1.3 for 14 days" and a date | The version takes something away that an older one still uses. | Nothing. Or remove what still has an older version. |
| "Version 1.6 cannot follow version 1.2 directly. Bring the file of version 1.4 first." | The newest version needs one in between, and that one is not here. | [Bring it as a file](#bring-a-version-as-a-file) and update to it. The newest version follows after it. |
| "The clock of the computer that leads differs from most of the others." | Its time is wrong. | Correct the time of the computer. |
| **Went back** beside a computer | The new version did not work there. The sentence says why. | Correct it, then select **Try again**. See [When a new version does not start](repair-or-recover-an-installation.md#when-a-new-version-does-not-start). |
| The update waits for more than a week | Something needs you. The notification names it. | Open **Software** and read the rows with **Needs something first**. |
| **No version is known** | The Control Plane has no release source, or never reached it. | Open the tab **Release source**, or bring a file. |
| "Version … was withdrawn by its publisher and cannot be added." | The maker took the version back. The message ends with the reason. | Take the newer version. See [When a version was withdrawn](#when-a-version-was-withdrawn). |
| "The release server sent an older list of versions than before." | A mirror was set back to an older state, or somebody serves an old list. The Control Plane did not use it. | Bring your mirror up to date. Without a mirror of your own, ask PolarStrike. |
| A Control Plane answers "This Control Plane is older than its database" | Another one was updated, and the database no longer works with the version of this one. | Install the new version on its computer. |
| **Package repairs** lists a computer | Its package is damaged or half installed. | Open it and select the repair, or [repair it on the computer](repair-or-recover-an-installation.md#repair). |

## Next steps

- [Restart a computer](restart-computers.md)
- [Several Control Planes](control-planes.md)
- [Publish installer artifacts](publish-installers.md)
- [Repair or recover an installation](repair-or-recover-an-installation.md)

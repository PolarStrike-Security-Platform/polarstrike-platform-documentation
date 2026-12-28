---
description: "Every command, option, answer and exit code of the programs of the Control Plane, the Indexers, the Node, the installer and the Keystone Scanner, with examples for Linux and Windows."
tags: [Platform, Reference, Commands, Installation]
publishedAt: "2026-12-24"
updatedAt: "2026-12-27"
---

# Commands and exit codes

You run the PolarStrike Security Platform in the Console. The commands on this page are for the moments when the Console cannot help: an installation, a service that does not start, a lost password, a copy of the data, or a script that needs an answer.

| You want to | Read |
| --- | --- |
| Find the program | [Where the programs are](#where-the-programs-are) |
| Check a settings file, or know why a service does not run | [Commands of every component](#commands-of-every-component) |
| Sign in again when nobody knows the password | [A new password](#a-new-password) |
| Let a replica lead when the leader is lost | [Let this Control Plane lead](#let-this-control-plane-lead) |
| Bring the whole platform back to an earlier state | [Go back to an earlier state](#go-back-to-an-earlier-state) |
| Copy, restore or check stored data | [Indexers](#indexers) |
| Install, change, join, repair or remove a component | [Setup commands](#setup-commands) and [Setup options](#setup-options) |
| Scan code | [Keystone Scanner](#keystone-scanner) |
| Let a script decide what happened | [Exit codes](#exit-codes) and [Status for scripts](#status-for-scripts) |

## Where the programs are

Each component brings its own program, and every component with a service also brings `polarstrike-setup`. In the table, `<home>` is the [folder of the component](services-folders-and-ports.md#folders).

| Component | Program | What it does |
| --- | --- | --- |
| Control Plane | `polarstrike-control-plane` in `<home>/current/bin` | Runs as the service. Gives an administrator a new password. Lets a replica lead. Brings everything back from a backup. |
| Database of the Control Plane | `polarstrike-database` in `<home>/database/current/bin` | Runs as the service. Opens psql. Prints what a PostgreSQL of your own needs. |
| Atlas Indexer, Forecast Indexer | `polarstrike-indexer` in `<home>/current/bin` | Runs as the service. Copies, restores and checks the stored data. |
| Node | `polarstrike-node` in `<home>/current/bin` | Runs as the service. |
| All of them | `polarstrike-setup` in `<home>/current/bin` | Installs, joins, updates, repairs and removes the component. |
| Keystone Scanner | `keystone-scanner` in `<home>/bin` | Scans source code. |

On Windows the names end with `.exe`. Run every program except the scanner as Administrator or with `sudo`. For example, on a host with a Node:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-node status
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-node.exe" status
```
{% endtab %}
{% endtabs %}

These rules are true for all of them:

- A program without a command shows its help. `--help` behind a command explains that command, and `--version` shows the version.
- A token or a password is never the value of an option, because other users of a computer can see the options of a running program.
- An error is a sentence that says what to do. The [exit code](#exit-codes) says the same to a script.
- A path counts from the folder you are in.
- A program that you start in a terminal ends when you close the terminal. Keep it open for a long copy or a long check.

## Commands of every component

The programs of the Control Plane, its database, the Indexers and the Node have these commands in common:

| Command | What it does |
| --- | --- |
| `status` | Shows whether the service runs, and why not. Answers also when the service never ran. |
| `status --json` | The same for a script. |
| `check-config` | Checks the settings file and names every setting that this version does not know. Changes nothing. Run it after you changed the file and before you restart the service. |

`--config <file>` works with every command and names another settings file than the one of the installation.

`status` answers like this:

```text
Name: web-01
Version: 1.0.0
State: running, but waiting
Joined: yes
Reason: The Control Plane does not answer.
```

| State | What it means |
| --- | --- |
| `starting` | The service starts. |
| `running` | All is well. |
| `running, but waiting` | The service runs, but something outside does not answer. The reason names it. |
| `stopped because of a fault` | The service could not start or go on. The reason says why. |
| `stopped` | Nobody started the service, or somebody stopped it. |

For the Control Plane, the line **First administrator** stands in place of **Joined**, and for its database **Has a database**. `polarstrike-setup status` uses the same words and shows more: the package, the ports, the folder of the data, an unfinished step, a version that was refused and the update service.

With `--json` you get one object with the entries `state`, `reason`, `version`, `name`, `enrolled`, `at` and `process`. The state is `starting`, `ready`, `waiting`, `failed` or `stopped`, and `at` is the time of the last change in seconds since 1970.

### Find a Control Plane again

The Node, the Indexers and the Control Plane have one more command, for the day on which [all addresses changed at once](../infrastructure/when-a-control-plane-is-down.md#when-all-addresses-change-at-once):

| Command | What it does |
| --- | --- |
| `find <address>` | Tells the running service where one Control Plane is, for example `find cp-1.example.com`. Its key proves who answers there, and it says where the others are. |

Without a port the command takes the usual one: 8453 for a Node and an Indexer, 8454 for a Control Plane. On the leader you do not need it. It waits until the Control Plane answered, for about a minute at most. When nobody answers, a Node and an Indexer go on trying this address.

## Control Plane

With [several Control Planes](../infrastructure/control-planes.md), `status` also shows how this one works with the others:

```text
Leads: cp-1
Runs here: Atlas and Polaris
Copy of the data: 1 second old
Decide together who leads: cp-1, cp-2 and cp-3
```

| Line | What it means |
| --- | --- |
| `Leads` | The leader, and whether it is this computer. |
| `Runs here` | The technologies that this one works on now, also those that it does for another one. |
| `Copy of the data` | Only on a replica: whether its copy is complete, how old it is, or how much of it is here. |
| `Decide together who leads` | The computers that choose a new leader when this one is lost. |

### Let this Control Plane lead

`lead` works only on a replica. When the leader answers, it gives the lead away, and nothing is lost. When it does not answer, the command shows the time of the last change that this host has, and wants the word `yes`. Switch the other computer off first. See [When nobody leads](../infrastructure/when-a-control-plane-is-down.md#when-nobody-leads).

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/ControlPlane/current/bin/polarstrike-control-plane lead
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\ControlPlane\current\bin\polarstrike-control-plane.exe" lead
```
{% endtab %}
{% endtabs %}

### Go back to an earlier state

A replica of the level Normal has the states of the last hour, and one of the level Low those of the last day. On such a replica, `lead` can go on with one of them. Use it when a mistake has changed so much that nothing else helps. For a single user, case or Detection Rule, [bring it back alone](../infrastructure/backup.md#bring-one-thing-back).

| Option | Goes back to |
| --- | --- |
| `--as-of TIME` | The state at this time, in UTC, for example `--as-of "2026-12-24 10:55"` |
| `--before-the-update` | The state before the last update changed the database. The version of this update does not start with it again. Install the version before it |

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/ControlPlane/current/bin/polarstrike-control-plane lead --as-of "2026-12-24 10:55"
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\ControlPlane\current\bin\polarstrike-control-plane.exe" lead --as-of "2026-12-24 10:55"
```
{% endtab %}
{% endtabs %}

The command says from when the state is and wants the word `yes`. Everything that was saved after this time is missing in the whole platform. The Control Plane that led keeps it in a folder for a month. Telemetry in the Indexers stays as it is.

### A new password

`password` is the way back in when no administrator can sign in any more. It works on the host of the leader or of a replica, and its database must run.

| Command | What it does |
| --- | --- |
| `password` | Lists the accounts that may administer, also those that sign in through a provider. Changes nothing. |
| `password --username <name>` | Gives this account a new password and shows it once. The email address works too, and so does the ID when several tenants have the name. An account of a provider leaves it and signs in with the password. |
| `--remove-second-factor` | Also removes the authenticator app, the passkeys and the recovery codes of the account, when they are lost. |

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/ControlPlane/current/bin/polarstrike-control-plane password --username admin
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\ControlPlane\current\bin\polarstrike-control-plane.exe" password --username admin
```
{% endtab %}
{% endtabs %}

The account is unlocked, its sessions end, and the first sign-in asks for a password of its own. An account that was switched off is active again. The sentence with the new password names what to sign in with. The audit trail keeps a record. See [When no administrator can sign in](../account/reset-a-forgotten-password.md#when-no-administrator-can-sign-in).

### Everything back from a backup

`restore <file>` brings everything back from a [backup](../infrastructure/backup.md#bring-everything-back), on a computer without data. Stop the service of the Control Plane first, and let the one of its database run. It refuses while a Control Plane from the backup still runs, and it wants the word `yes` when none of them answers.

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

The command asks for the recovery code and reads the whole file before it changes anything. When it breaks off, run it again: the service does not start before everything is back.

### Its database

`polarstrike-database psql` opens psql on the database of the Control Plane, with the certificate that it needs. The service must run. Everything behind `--` goes to psql:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/ControlPlane/database/current/bin/polarstrike-database psql -- -c '\conninfo'
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\ControlPlane\database\current\bin\polarstrike-database.exe" psql -- -c '\conninfo'
```
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
A change counts at once, and the Control Plane does not check it. Use it only to look, or when our support asks you to.
{% endhint %}

With a PostgreSQL of your own, `polarstrike-database protection --owner <role>` prints what an administrator of PostgreSQL enters once in the database of PolarStrike. Setup writes the same into `<home>/etc/database-protection.sql`. `<role>` is the role that owns this database. The command changes nothing itself, and it needs no service. The database that comes with the Control Plane has these entries already. See [Use your own PostgreSQL](../infrastructure/install-the-control-plane.md#use-your-own-postgresql).

## Indexers

The Atlas Indexer and the Forecast Indexer have the same commands. Beside [`find`](#find-a-control-plane-again), all of them need the service to be stopped, and refuse to work beside it.

| Command | What it does |
| --- | --- |
| `snapshot --to <folder>` | Copies the stored data to a new folder and reads every file back. |
| `restore --from <folder>` | Brings back the hours of a snapshot that are missing here. Never replaces data. |
| `restore --from <folder> --check` | Only tests the snapshot, the space and the rights. Changes nothing. |
| `restore --from <folder> --from-another-indexer` | Restores a snapshot of another Indexer, or of this one before it was installed again, and trusts who signed its data. |
| `restore --from <folder> --accept-missing-hours` | Restores a snapshot that is not complete. The hours it lacks are named first. |
| `verify-integrity` | Compares all stored data with its checksums and signatures. Changes nothing. |
| `verify-integrity <index>` | The same for one Index. |
| `recover-identity` | Writes a request for a new certificate when the old one has expired. |

They say on the standard error what they do. With `--json`, the result is one object for a script.

### Copy and restore the data

{% tabs %}
{% tab title="Linux" %}
```sh
sudo systemctl stop polarstrike-atlas-indexer
sudo /opt/PolarStrike/Suite/AtlasIndexer/current/bin/polarstrike-indexer snapshot --to /srv/backup/2026-12-24
sudo systemctl start polarstrike-atlas-indexer
```

The program works as the account of the service. So this account must be able to write to `/srv/backup`, and to read a snapshot that you restore.
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
Stop-Service polarstrike-atlas-indexer
& "$env:ProgramFiles\PolarStrike\Suite\AtlasIndexer\current\bin\polarstrike-indexer.exe" snapshot --to D:\Backup\2026-12-24
Start-Service polarstrike-atlas-indexer
```
{% endtab %}
{% endtabs %}

The folder for the snapshot must not exist yet. In place of a folder you can give `s3://<bucket>/<prefix>`. The program then uses the access data in the settings of the Indexer.

A snapshot holds the stored data and the legal holds. Two things are not in it:

- The keys and the identity of the Indexer. Without them nobody can read the snapshot. [Copy them too](../infrastructure/back-up-and-move.md#make-a-snapshot-and-copy-the-keys).
- Records that the Indexer has taken but not stored yet. They stay on the host.

When some hours cannot be copied, the command ends with 1. The file `snapshot.missing.jsonl` in the snapshot names each one and the reason.

`restore` adds what is missing and never replaces data. So for a whole restore, begin with an empty Indexer. See [Restore on a new computer](../infrastructure/back-up-and-move.md#restore-on-a-new-computer). Legal holds come back too, except those that somebody has released here since then.

| The command says | What to do |
| --- | --- |
| It works only while the Indexer is stopped | Stop the service, then run the command again. |
| The folder of the older data is missing | Connect its drive. Without it the snapshot would not be complete. |
| The snapshot has no legal holds | It is from a version that did not keep them, and it cannot be restored. Take a newer snapshot. |
| The folder for the snapshot exists already | Name a new one. |

A running Indexer can also make a snapshot by itself. Set the folder and the time between two of them in its settings file:

```toml
[storage]
snapshot_dest = "/srv/backup/atlas-indexer"
snapshot_interval_hours = 24
snapshot_keep = 7
```

It makes the folder `<Indexer id>/snapshot-<time>` below this one, and always keeps as many complete snapshots as `snapshot_keep` says. The account of the service must be able to write there.

### Check the stored data

`verify-integrity` reads everything, so it can take hours on a large Indexer. When a file does not fit, the result names the file, the problem and what to do, and the command ends with 1. Do not delete the file: it can still be evidence.

After a restore on an Indexer with another identity, the result names the key of the old Indexer once for all data that came from it. This is right: the data is whole, but another Indexer signed it.

### Renew an expired certificate

A running Indexer renews its certificate by itself. When it was off for so long that the certificate expired, the Control Plane no longer accepts it. `recover-identity` keeps the identity and the data:

1. Stop the service and run `polarstrike-indexer recover-identity`. It writes the file `identity-recovery.json` into the folder you are in. `--to <file>` names another one. On Linux the account of the service must be able to write there.
2. Open the Indexer in the Console and go to **Identity renewal**. Under **Public recovery request**, choose the file and approve it before the time that the command showed. The file holds no secret.
3. On Linux, start the service. On Windows the command has started it already. The Indexer takes its new certificate.

## Node

The Node has only the [commands of every component](#commands-of-every-component) and [`find`](#find-a-control-plane-again). Everything else comes from its Node Policy. To join it again, use `polarstrike-setup enroll`.

## Setup commands

Every component with a service brings the program `polarstrike-setup`. All packages and the join command call it, so it knows each installation. Run it as Administrator or `root`.

| System | Where it is |
| --- | --- |
| Windows | `<home>\current\bin\polarstrike-setup.exe` |
| Linux | `<home>/current/bin/polarstrike-setup` |
| In an unpacked ZIP or tar.gz | `polarstrike\setup.cmd` or `polarstrike/setup.sh` |
| After a removal | `<home>/.installer/polarstrike-setup` |

| Command | What it does |
| --- | --- |
| `check` | Says whether the installation would work. Changes nothing. |
| `install` | Installs or updates. The same command does both, and you can run it again at any time. On an installed component it also changes the address, the account and the choice for the firewall. See [Change an installed component](../infrastructure/change-an-installation.md). |
| `enroll` | Joins the Control Plane with a new token. Not for a Control Plane. |
| `status` | Shows version, service, enrollment, ports, the folder of the data, an unfinished step, the update service and an update that runs. `--json` prints it for a script. |
| `status --wait` | Waits first until the service is ready, as long as its start may take, and says so. Then it shows the status. Not together with `--json`. |
| `status --setup-code` | Shows the setup code of a new Control Plane. No log holds it. Not together with `--json`. |
| `repair` | Puts back program, service and rights. Keeps settings, keys and data. |
| `rollback` | Goes back to the version before. Only for ZIP and tar.gz. For an MSI, a DEB or an RPM it names the command that installs the older package. |
| `resume` | Finishes or undoes an interrupted step. Goes on with a version that waits for its turn. |
| `away` | Before a restart of the computer: waits until others do its work, and says when it may go. `--minutes` says how long it is away at most, 60 without it. See [Restart a computer](../infrastructure/restart-computers.md). |
| `back` | Says that the computer is back. After a restart the update service says it. |
| `uninstall` | Removes the program and the service. Keeps settings, keys and data. |
| `erase` | Deletes settings, keys and data after the removal. |
| `version`, `help` | Shows the version, or every command with its options. |

`install`, `repair`, `resume` and `rollback` ask the Control Plane that leads before they stop a component that works, and wait while others need it. `away` does so for the whole computer. With `--now` none of them waits.

For example, on a host with a Node:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup status
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" status
```
{% endtab %}
{% endtabs %}

## Setup options

The same value has three names: an option for `polarstrike-setup`, an entry in the answer file for DEB and RPM, and a property for the MSI.

| Option | Answer file | MSI property | What it sets |
| --- | --- | --- | --- |
| `--control-plane-url` | `control_plane_url` | `CONTROLPLANEURL` | Address of the Control Plane, for example `https://cp.example.com:8443`. With several, see [Several Control Planes](#several-control-planes) |
| `--machine-url` | `machine_url` | `MACHINEURL` | Only when the Control Plane has another address for joined Nodes and Indexers than the same host with port 8453 |
| `--ca-file` | `ca_file` | `CAFILE` | File with the certificate authority of the Control Plane. Leave it out only when the Console has a certificate of a public authority |
| `--token-file` | `token_file` | `TOKENFILE` | File with the enrollment token |
| `--token-stdin` | Not possible | `TOKEN` | The enrollment token itself. The MSI keeps it out of its log |
| `--name` | `name` | `NAME` | Name in the Console. Without it: the name of the computer, for an Indexer with `-atlas` or `-forecast` behind it |
| `--listen` | `listen` | `LISTEN` | Address and port of the service, for example `0.0.0.0:8443` |
| `--machine-listen` | `machine_listen` | `MACHINELISTEN` | Address and port of a Control Plane for Nodes and Indexers |
| `--public-address` | `public_address` | `PUBLICADDRESS` | How others reach this computer, for example `indexer.example.com`. For a Control Plane, the [name of the platform](../infrastructure/install-the-control-plane.md#choose-the-name-of-the-platform). The port can be left out |
| `--https-certificate-file` | `https_certificate_file` | `HTTPSCERTIFICATEFILE` | File with [your own certificate](../infrastructure/install-the-control-plane.md#use-your-own-certificate) for the Console and its chain |
| `--https-key-file` | `https_key_file` | `HTTPSKEYFILE` | File with the key of this certificate. Both are given together |
| `--data-dir` | `data_dir` | `DATADIR` | Folder for the data. On Linux not in `/tmp`, `/var/tmp` or on a memory disk, because the system empties them. See [Data on another drive](services-folders-and-ports.md#data-on-another-drive) |
| `--backup-dir` | `backup_dir` | `BACKUPDIR` | Folder for the daily backup of a Control Plane, on another disk or another computer. Only for the first installation. See [Choose the place for the backup](../infrastructure/install-the-control-plane.md#choose-the-place-for-the-backup) |
| `--database-url-file` | `database_url_file` | `DATABASEURLFILE` | File with the address of [your own PostgreSQL](../infrastructure/install-the-control-plane.md#use-your-own-postgresql) |
| `--service-account` | `service_account` | `SERVICEACCOUNT` | Account of the service |
| `--no-firewall` | Not needed | `FIREWALL=0` | Makes no rule in the firewall of Windows, now and at every update, and takes away the one that setup made |
| `--firewall` | Not needed | `FIREWALL=1` | Lets setup make its rule again |
| `--prepare` | `prepare = true` | `PREPARE=1` | Puts the program in place without settings, keys and a running service, for example in an image |
| `--allow-older` | Not in the answer file. Write the version into `/etc/polarstrike/<component>.allow-older`, see [Go back to an older version](../infrastructure/repair-or-recover-an-installation.md#go-back-to-an-older-version) | `ALLOWOLDER=1` | Allows an older version |
| `--again` | Not possible | Not needed | Tries a version again that did not start before. An MSI that you start again does this by itself |
| `--uninstall-token-file` | `uninstall_token_file` | `UNINSTALLTOKENFILE` | File with the uninstall token, for `uninstall` |
| `--uninstall-token-stdin` | Not possible | Not possible | The uninstall token itself, for `uninstall` |
| `--confirm <component>` | Not possible | `ERASE=<component>` | Names the component whose settings, keys and data go, for `erase` and `uninstall --erase`. In a terminal you can leave it out, and setup asks for the name |

| Component | Values it takes |
| --- | --- |
| Control Plane | `--listen`, `--machine-listen`, `--public-address`, `--https-certificate-file`, `--https-key-file`, `--database-url-file`, `--data-dir`, `--backup-dir` |
| Control Plane that joins others | `--control-plane-url`, `--machine-url`, `--ca-file`, the token, `--listen`, `--machine-listen`, `--public-address`, `--database-url-file`, `--data-dir`. The page **Control Planes** gives it its name and its technologies |
| Atlas Indexer and Forecast Indexer | `--control-plane-url`, `--machine-url`, `--ca-file`, the token, `--name`, `--listen`, `--public-address`, `--data-dir` |
| Node | `--control-plane-url`, `--machine-url`, `--ca-file`, the token, `--name`, `--listen` |
| Keystone Scanner | None. Its packages only copy files |

The other options work for every component with a service. A value that a component does not know is refused. The token decides which Node Policy a Node gets, and which kind of Control Plane a further one becomes.

Some values can be given again later, to `install` or to the MSI: `--control-plane-url`, `--machine-url`, `--ca-file`, `--https-certificate-file` with `--https-key-file`, `--service-account`, `--firewall` and `--no-firewall`. A Control Plane that has joined others knows them by itself, so `--control-plane-url`, `--machine-url` and `--ca-file` do not count there any more. The name, the ports and the public address are changed in the settings file, and the data folder stays. See [Change an installed component](../infrastructure/change-an-installation.md).

Setup uses every value that you give, or it names the ones that do not count and the file where you change them. A component that has joined before does not use a token of `install`: `enroll` joins it again. One command takes one token.

### Several Control Planes

`--control-plane-url` and `--machine-url` take the addresses of all [Control Planes of one deployment](../infrastructure/control-planes.md) in one value, with commas between them. The component asks them in this order, and the next one when one does not answer. Setup needs an answer from one of them, and names the ones before it that were silent.

| Where | How it looks |
| --- | --- |
| Option | `--control-plane-url "https://cp-01.example.com:8443,https://cp-02.example.com:8443"`. You can also repeat the option for each address |
| Answer file | `control_plane_url = "https://cp-01.example.com:8443,https://cp-02.example.com:8443"` |
| MSI property | `CONTROLPLANEURL="https://cp-01.example.com:8443,https://cp-02.example.com:8443"` |

In PowerShell the quotation marks are needed. Without `--machine-url`, setup takes the same hosts with port 8453.

### The answer file

`apt`, `dnf` and `zypper` take no options for a package. So setup reads `/etc/polarstrike/<component>.install`, for example `/etc/polarstrike/node.install`. Write it before you install the package. Only `root` may read and write it, and it never holds a token, only the path of a file.

```toml
control_plane_url = "https://cp.example.com:8443"
token_file = "/root/polarstrike-token"
name = "web-01"
```

A text stands in quotation marks, and every entry stands only once. When something is wrong, setup names the line or the entry and changes nothing.

## Keystone Scanner

The scanner has no service. It runs on the computer of a developer or in a pipeline, as the person who starts it.

| Command | What it does |
| --- | --- |
| `keystone-scanner scan [folder]` | Scans the folder, sends the result, waits for the decision and shows the findings. |
| `keystone-scanner status <scan>` | Shows the decision and the findings of a scan. With `--wait` it waits for the decision. |
| `keystone-scanner report <scan> <format>` | Downloads the result as `sarif`, `cyclonedx`, `cyclonedx-1.6` or `json`. |
| `keystone-scanner doctor [folder]` | Checks the address, the certificate, the API key, the project and Git, without a scan. |
| `keystone-scanner init [folder]` | Writes a project file with which the next scan works. |

For example, in the folder with your code:

```sh
keystone-scanner scan --control-plane-url https://cp.example.com:8443 --api-key-file ~/.keystone-key --project-key payments-api
```

Every option, and complete examples for pipelines, are in [Scanner command line](/docs/keystone/scanning-fabric/scanner-command-line.md).

## Exit codes

A person always sees a sentence with the reason and the next step. These numbers are for scripts.

| Number | Control Plane, Indexer, Node | `polarstrike-setup` | `keystone-scanner` |
| --- | --- | --- | --- |
| 0 | Done | Done | Done, and the scan passed the policy |
| 1 | Failed. The sentence says what to do | Failed. Nothing was changed, the version before runs again, or it could not join. The sentence says which | The scan did not pass the policy |
| 2 | Wrong option. Nothing was done | Wrong option. Nothing was done | Wrong option. Nothing was done |
| 3 | Refused. The same command gives the same answer again | Refused by a check. Nothing was changed | The scan could not read everything or failed, or Keystone refused it |
| 4 | No answer, or busy. Try again later | Another PolarStrike installation is running, the component works on its own files, for example for a backup, or others need the component or the computer right now. Try again later | The Control Plane was not reached |
| 5 | Not used | The computer must restart. When a sentence asks for it, run the same command again afterwards | Not used |
| 6 | Not used | Installed, but not joined yet, because no token was given | Not used |
| 7 | Not used | Not used | Sent, but there is no decision yet |
| 130 | Not used | Not used | Stopped, or somebody cancelled the scan |

`status` ends with 0 whenever it can answer, also when the service does not run. So let a script read the `state`, or ask `polarstrike-setup status`. `password` ends with 4 when the database does not answer. When it says that it does not know whether the password was saved, run it again: only the last password counts.

A service that ends with 86 asks Windows or systemd to start it again, for example after an update. You see this number only in their logs.

| Package | What it returns |
| --- | --- |
| MSI | 0 when it is done, 3010 when it is done and the computer must restart, and 1603 when setup failed or refused. The sentence with the reason is in the log of Windows Installer. See [When an MSI fails](../infrastructure/install-by-hand.md#when-an-msi-fails). Windows itself returns 1618 when another installation is running, and 1619 when it cannot open the file. |
| DEB | 0 when it is done, also when the component has not joined yet. An error when setup failed or refused. |
| RPM | The same, but `rpm` and `dnf` can report success although the last step failed. |

So let a script ask `polarstrike-setup status` at the end. It returns 0 only when the component is installed, has joined, runs, and no step is open. Otherwise it returns 1 and says one sentence. Without the rights of an administrator it returns 3. After a restart of the computer the service needs a moment, so use `status --wait` there.

## Status for scripts

`polarstrike-setup status --json` prints one object:

| Entry | What it says |
| --- | --- |
| `component`, `edition`, `version` | What runs. `version` is `null` when nothing is installed |
| `package_version`, `matches_package` | The version that the package manager knows, and whether both are the same. `null` for a ZIP or a tar.gz |
| `service` | `ready` when the service runs. Otherwise `starting`, `stopping`, `stopped`, `failed`, `absent` when there is none, or `unknown` when setup could not look |
| `enrolled` | `true` when the component has joined the Control Plane. Always `true` for a Control Plane |
| `prepared` | `true` for an installation that was not started yet |
| `open_step` | The step that an interrupted installation reached. Otherwise `null` |
| `waits` | The version that is laid down and changes over when others do not need the component. Otherwise `null` |
| `refused` | A version that did not start here, and why |
| `data_dir` | Where the data is |
| `ports` | The number of each port by its name, for example `listen` and `health` |
| `update_service` | The `version` of the update service, and its `operation` with `component`, `target_version`, `state` (`waiting`, `running` or `checking`) and `started_at`. `null` when the update service does not answer. This alone is no `problem` |
| `problem` | One sentence, when something needs attention. Otherwise `null` |

## Next steps

- [Services, folders and ports](services-folders-and-ports.md)
- [Install a component by hand](../infrastructure/install-by-hand.md)
- [Back up, restore and move a component](../infrastructure/back-up-and-move.md)
- [Repair or recover an installation](../infrastructure/repair-or-recover-an-installation.md)
- [Reset a forgotten password](../account/reset-a-forgotten-password.md)

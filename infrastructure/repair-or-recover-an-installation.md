---
description: "Find out what is wrong with an installed component, repair it, finish an interrupted installation, go back to an older version, and read what to do when setup refuses."
tags: [Platform, Infrastructure, Installation, Recovery]
publishedAt: "2026-12-23"
updatedAt: "2027-01-01"
---

# Repair or recover an installation

Every component with a service brings the program `polarstrike-setup`. It says what is wrong, and puts it right. It never deletes settings, keys or data unless you ask for exactly that.

| You want to | Read |
| --- | --- |
| Know what is wrong | [Ask for the status](#ask-for-the-status) |
| Put back damaged or missing files | [Repair](#repair) |
| Go on after a power cut or a closed window | [Finish an interrupted installation](#finish-an-interrupted-installation) |
| Know why a new version does not run | [When a new version does not start](#when-a-new-version-does-not-start) |
| Install the version before | [Go back to an older version](#go-back-to-an-older-version) |
| Know what to do when setup says no | [When setup refuses](#when-setup-refuses) |
| Bring lost files back, or replace a host | [Back up, restore and move a component](back-up-and-move.md) |
| Sign in again when nobody knows the password | [When no administrator can sign in](../account/reset-a-forgotten-password.md#when-no-administrator-can-sign-in) |

The examples are for a Node. For another component, change the folder. See [Folders](../reference/services-folders-and-ports.md#folders).

## Ask for the status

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

It names the version, the service, the enrollment and an unfinished step. When something needs attention, one sentence says what it is and what to run.

| It says that | What to do |
| --- | --- |
| The service is stopped | Start it with the command in the sentence. When it stops again, [ask the program itself](#ask-the-program-itself). |
| The service does not run | Correct the reason that the sentence names. [The program itself](#ask-the-program-itself) says it too. |
| The component has not joined | Join it with a new token. See [Join later](install-by-hand.md#join-later). |
| A step is open | [Finish it](#finish-an-interrupted-installation). |
| A version waits for its turn | Nothing. It changes over when others do not need the component. See [Update by hand](update-software.md#update-by-hand). |
| The package manager knows another version than the one that runs | Run the command in the sentence. |
| A version was refused | See [When a new version does not start](#when-a-new-version-does-not-start). |
| The update service does not answer | The component works, but the Console cannot update it. Start the service that the line names, or run the command in it. |
| It is prepared and does not run | [Join it](install-by-hand.md#join-later), or run `polarstrike-setup install` for a Control Plane. |

A Control Plane without an administrator still waits for its setup code. `polarstrike-setup status --setup-code` shows the code again.

### Ask the program itself

Each component with a service says itself whether it runs, and why not:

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

Did you change the settings file? Then run the same program with `check-config` before you restart the service. It names a wrong value, and a setting that this version does not know. When the sentence is not enough, read the newest log. See [Logs](../reference/services-folders-and-ports.md#logs).

The programs of the others are under [Commands and exit codes](../reference/commands.md#where-the-programs-are).

## Repair

A repair puts back the program, the service, the account, the rights of all files and the firewall rule. The service stops for a moment. Settings, keys and data stay. A component that is only prepared stays stopped.

A component that works is only repaired when others do not need it right now. Setup says when that is not so. `repair --now` does not wait for that.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup repair
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" repair
```
{% endtab %}
{% endtabs %}

When the setup program itself is damaged, repair with the package:

| Package | Repair |
| --- | --- |
| MSI | **Repair** in the list of installed apps, or `msiexec /fa polarstrike-node-suite-1.0.0-windows-amd64.msi`. When Windows no longer has the package, it asks for this file: use the MSI of the installed version |
| DEB | `sudo dpkg-reconfigure polarstrike-node+suite`, or `sudo apt install --reinstall ./polarstrike-node-suite-1.0.0-linux-amd64.deb` |
| RPM | `sudo rpm -U --replacepkgs ./polarstrike-node-suite-1.0.0-linux-amd64.rpm` |
| ZIP, tar.gz | Unpack the same version again and run its setup with `repair`. See [Install an archive](install-by-hand.md#install-an-archive). |

## Finish an interrupted installation

Setup writes down every step before it takes it. After a power cut, the update service finishes the step or takes it back when the computer starts. After a closed window, run the same installation again, or:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup resume
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" resume
```
{% endtab %}
{% endtabs %}

An unfinished step never blocks a newer version or a removal.

When another PolarStrike installation is running, setup waits for it, and then says so. Wait until the other one is done and run the command again.

## When a new version does not start

Before an update, the new version checks the settings while the old one still runs. When the new version does not become ready afterwards, setup starts the version before and says why. Nothing is lost.

The same happens later, when the Control Plane sees that the new version does not do its work, or when no Control Plane hears it for 10 minutes. When the version before is not heard either, the network is the reason, and the new version can come again.

Setup then leaves this version alone, also when a package manager calls it again. Correct the reason, or install a newer version. To try the same version once more:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup install --again
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" install --again
```
{% endtab %}
{% endtabs %}

An MSI that you start again yourself tries the version again without this option.

A DEB or an RPM ends without an error then, because the component works. It says that the version before runs, and why. When a first installation fails, the package says "is unpacked, but not in use" and prints the command that finishes it.

Sometimes the version before can no longer read the data. Then the new version stays, and the sentence says so. Read its log and correct the reason.

A first installation that does not become ready stays switched off, and keeps its settings and its identity. Correct the reason and run the same command again. The token is not lost.

## Go back to an older version

| Package | Command |
| --- | --- |
| ZIP, tar.gz | `polarstrike-setup rollback` |
| MSI | `msiexec /i polarstrike-node-suite-1.0.0-windows-amd64.msi /qn /norestart ALLOWOLDER=1` |
| DEB | `sudo apt install --allow-downgrades ./polarstrike-node-suite-1.0.0-linux-amd64.deb` |
| RPM with `dnf` | `sudo dnf downgrade ./polarstrike-node-suite-1.0.0-linux-amd64.rpm` |
| RPM with `zypper` | `sudo zypper install --oldpackage ./polarstrike-node-suite-1.0.0-linux-amd64.rpm`, with [our key](../download-software.md#the-key-for-rpm-packages) on the host |

`rollback` goes to the version that ran before, which is still on the host. For the others, download the older package first, and on Linux write its version into `/etc/polarstrike/<component>.allow-older` before the command, for example `echo 1.0.0 | sudo install -D -m 600 /dev/stdin /etc/polarstrike/node.allow-older`: without this file the package refuses to go back, and the installation deletes the file, so it counts once.

Every version knows the oldest one that can still read its data. Setup refuses anything older and names that version. To go further back, bring back a [backup](back-up-and-move.md) of the data that is as old as the program.

Once every Control Plane and Indexer has had a version for 14 days, an older Control Plane no longer starts to work with this database. See [Different versions side by side](update-software.md#different-versions-side-by-side).

## When setup refuses

Setup checks everything before it changes anything. When it refuses, the host is as before. Every sentence says what to do, and this section says more about it. Afterwards run the same command again.

### The host

| Setup says | What to do |
| --- | --- |
| Another program uses a port | Stop that program, or choose another port with the option that the sentence names. For a port that only this computer needs, setup finds another number by itself. |
| The drive has too little space | Free as much as the sentence names. A data folder on another drive helps an Indexer and a Control Plane. |
| Windows still has to delete files, or has not removed the old service yet | Close **Services**, **Task Manager** and **Event Viewer**. When that does not help, restart the computer. |
| The package is for another system, or this Linux is too old | Download the package for this system. For the oldest versions, see [Before you begin](../before-you-begin.md#the-hosts). |
| Another PolarStrike installation is running | Wait until it is done. |

### The package

| Setup says | What to do |
| --- | --- |
| "This folder does not hold the whole package." | Unpack all of it, and start setup from the unpacked folder and not from inside the archive. |
| A file of the package is damaged or missing | Download the package again and [compare its checksum](../download-software.md#check-the-file). |
| Files are damaged or do not belong there | Something else was in the folder. Unpack the package into an empty one. |
| Other users can change the folder of the package | Unpack it where only administrators can write. The commands under [Install an archive](install-by-hand.md#install-an-archive) do that. |
| The component was installed with a package of another kind | Take the kind that the sentence names. To change the kind, remove the component, without erasing it, and install the other package. |

### The removal

| Setup says | What to do |
| --- | --- |
| The component "did not say whether it may be removed" | It did not answer in time, so its removal protection and its legal holds are not known. Nothing was removed. Run the same command again. When it never answers, run `repair` first, then remove it. |

### The version

| Setup says | What to do |
| --- | --- |
| A version cannot follow the installed one directly | Install the version that the sentence names first, then this one. |
| This version is older than the installed one | See [Go back to an older version](#go-back-to-an-older-version). |
| This version cannot read the data | Install the version that the sentence names, or a newer one. |

### The account of the service

| Setup says | What to do |
| --- | --- |
| A person can sign in with this user, or it has all rights of `root` | Name another user with `--service-account`, one that only the service uses. |
| A Group Policy does not let the account log on as a service | Add the account to **Log on as a service** in the policy that the sentence names, or take it out of **Deny log on as a service**. Then run `gpupdate /force` on the host. |
| The managed account cannot be used on this computer | In Active Directory, let the computer retrieve its password (`PrincipalsAllowedToRetrieveManagedPassword`), and run `Install-ADServiceAccount` on it. |

### Data and settings

| Setup says | What to do |
| --- | --- |
| The data folder is a link, is on a network drive, is in `/tmp` or `/var/tmp`, or is only in memory | Name a folder on a drive of this computer that keeps its files. |
| The data folder holds files of something else | Name another folder, or empty this one when you do not need the files. |
| The data of the component is not in its folder | Connect the drive. When the drive is lost, bring the folder back from a [backup](back-up-and-move.md). |
| The folder with the data of the Control Plane is missing, and it names the folder `database` | Bring this folder back from a [backup](back-up-and-move.md). Setup never makes an empty database in the place of a lost one. |
| Setup does not move data | Leave out `--data-dir`. See [Move the data to another drive](back-up-and-move.md#move-the-data-to-another-drive). |
| The settings file is missing | Bring back `etc` from a backup. Setup never makes new settings for a component that has data. |

### The token file

| Setup says | What to do |
| --- | --- |
| The file is missing, empty or not an ordinary file | [Write it again](install-by-hand.md#save-the-token-in-a-file). |
| Other users can read or change the file or its folder | Write it into the place that the page names. A token that others could read is no longer a secret: make a new one. |
| No token came on the standard input | The command before the `|` gave nothing. Use `--token-file`, or paste the token when setup asks for it. |

### The firewall of Windows

| Setup says | What to do |
| --- | --- |
| A Group Policy decides about the firewall | Open the ports that the sentence names in this policy. Setup goes on without a rule of its own. |
| The firewall does not run | Nothing, when another firewall protects the computer. Open the ports there. |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Setup asks to restart the computer | Windows holds a file that must change. | Restart. When the sentence asks for it, run the same command again. |
| Setup says that the service is disabled or masked | Somebody switched it off in Windows, or with `systemctl mask`. | Set it to manual or automatic in **Services**, or run `sudo systemctl unmask` with the name of the service. Then run the same command again. |
| Setup says that the service file was changed by hand | An administrator edited the file that setup writes. | Put your change into `systemctl edit` and the name of the service, then run `repair`. An update keeps it there. |
| An Indexer was off for a long time, and its certificate expired | It could not renew it while it was off. | Nothing. Start it: the Control Plane knows its key and gives it a new certificate at once. |
| An Indexer that worked before says "This Indexer has not joined a Control Plane yet", or that its folder cannot be used | The disk with its data is not connected, or the folder was emptied. The Indexer does not start, so that nobody mistakes an empty folder for its data. | Connect the disk and start the service. When the data is gone for good, bring it back from a [snapshot](back-up-and-move.md#restore-on-the-same-computer). Without one, let it join as a new Indexer with a new token, and [remove the old one](manage-an-indexer.md#remove-an-indexer) in the Console. |
| An Indexer says that its key is gone or damaged | A file below `identity` in its folder is missing. Its records are signed with this key, so it makes no new one. | Bring the file back from a backup, or restore a snapshot. |
| An Indexer says that a restore is not over | `restore` was cut off. | Run the same `restore` again. |
| The disk is full | Setup or the service has no room. | Free the space that the sentence names, then run the same command again. |
| The same problem comes back | The reason is in the log. | Take `<home>/.installer/installation.log` and the newest log in `<home>/var/log` along, and open a case under **Support** in PolarStrike Cloud. Neither holds a token or a key. |

## Next steps

- [Back up, restore and move a component](back-up-and-move.md)
- [Change an installed component](change-an-installation.md)
- [Remove software from a host](remove-software.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md)
- [Commands and exit codes](../reference/commands.md)
- [Services, folders and ports](../reference/services-folders-and-ports.md)

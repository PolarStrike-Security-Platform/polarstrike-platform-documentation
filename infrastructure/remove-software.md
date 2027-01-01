---
description: "Remove the Control Plane, an Indexer, a Node or the Keystone Scanner from a host, give an uninstall token when Tamper Protection is on, and erase what a removal keeps."
tags: [Platform, Infrastructure, Installation, Tamper Protection]
publishedAt: "2026-12-23"
updatedAt: "2027-01-01"
---

# Remove software from a host

A removal takes the program, the service and the firewall rule from the host. The database of a Control Plane is a service too and goes with it. Settings, keys and data stay until you erase them, so you can install the component again and go on.

| You want to | Read |
| --- | --- |
| Remove a component | [Remove it](#remove-it) |
| Remove a Node or an Indexer under Tamper Protection | [Give the uninstall token](#give-the-uninstall-token) |
| Delete settings, keys and data too | [Erase what is left](#erase-what-is-left) |

## Before you begin

- Administrator or `root` rights on the host.
- For a Node: end its access first. Select **Revoke access** or **Revoke and remove** on its page. See [Manage a Node](manage-a-node.md).
- For an Indexer: remove it in the Console first. See [Remove an Indexer](manage-an-indexer.md#remove-an-indexer).
- For a Control Plane: remove its Nodes and Indexers first. They cannot be managed without it.

## Remove it

Use the way it was installed with. The examples are for a Node. The names of the others are under [Components and packages](../reference/services-folders-and-ports.md#components-and-packages).

| Installed with | Remove it with |
| --- | --- |
| MSI | **Uninstall** in the list of installed apps, or `msiexec /x polarstrike-node-suite-1.0.0-windows-amd64.msi /qn /norestart` |
| DEB | `sudo apt remove polarstrike-node+suite` |
| RPM with `dnf` | `sudo dnf remove polarstrike-node+suite` |
| RPM with `zypper` | `sudo zypper remove polarstrike-node+suite` |
| tar.gz | `sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup uninstall` |
| ZIP | `& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" uninstall` |
| The join command | The way of the package that you chose in the sheet |

On Windows, setup closes the ports it had opened. On Linux it shows the command that closes them, because it never changes the firewall there.

The last component with a service takes the update service with it. The Keystone Scanner is gone at once. A scanner that you unpacked by hand has no removal: delete its folder.

At the end setup says where settings and data are, and shows the command that erases them.

## Give the uninstall token

When a Node Policy or an Indexer Policy asks for an uninstall token, the removal is refused without one. This is also true for the list of installed apps and for `apt` and `dnf`. A token works once, and the Control Plane checks it, so the host must reach the Control Plane at that moment.

The easiest way is the command from the Console. Open **Nodes**, **Uninstall Tokens** for a Node, or **Indexers**, **Uninstall Tokens** for an Indexer. Generate a token for it, choose the component and what it was **Installed with**, and copy the command. It asks for the token on the host, so the token is in no command and no history. See [Manage enrollment and uninstall tokens](manage-tokens.md#generate-an-uninstall-token).

With a deployment tool, write the token into a file that only administrators can read, and name this file:

| Installed with | Where to name the file |
| --- | --- |
| MSI | `msiexec /x polarstrike-node-suite-1.0.0-windows-amd64.msi /qn /norestart UNINSTALLTOKENFILE="C:\Program Files\PolarStrike\Enrollment\token"` |
| DEB, RPM | The line `uninstall_token_file = "/root/polarstrike-token"` in `/etc/polarstrike/node.install`, before you remove the package |
| ZIP, tar.gz | `polarstrike-setup uninstall --uninstall-token-file <file>` |

To make such a file, see [Save the token in a file](install-by-hand.md#save-the-token-in-a-file).

## Erase what is left

{% hint style="warning" %}
Erasing deletes the settings, the keys, the logs and the data of the component. Nothing can bring them back. For an Indexer, this is every Index that was only there.
{% endhint %}

Run this after the removal. The name of the component is the confirmation:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/.installer/polarstrike-setup erase --confirm node
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\.installer\polarstrike-setup.exe" erase --confirm node
```
{% endtab %}
{% endtabs %}

To remove and erase in one step:

| Installed with | Command |
| --- | --- |
| MSI | `msiexec /x polarstrike-node-suite-1.0.0-windows-amd64.msi /qn /norestart ERASE=node` |
| DEB, RPM | Not possible. Remove the package, then erase. `apt purge` keeps the data too |
| ZIP, tar.gz | `polarstrike-setup uninstall --erase --confirm node` |

Here too the name of the component is the confirmation. With another name nothing is removed.

A data folder on another drive goes with it, when it belongs to this component. The database of a Control Plane goes with it too, but not its backups. Your own PostgreSQL stays: delete its database yourself.

An Indexer that keeps data under a legal hold is neither removed nor erased. Release the hold in the Console first, under **Indexes**. When you released it while the Indexer could not hear it, remove it with an [uninstall token](#give-the-uninstall-token).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The removal needs an uninstall token | Tamper Protection is on in the policy. | [Give the uninstall token](#give-the-uninstall-token). |
| The token is refused | It was used, expired or was revoked, or it is for another host or tenant. | Generate a new token. Nothing was removed. |
| The uninstall token cannot be checked | The host does not reach the Control Plane. | Check the network, then run the same command again with the same token. |
| Setup keeps the data and refuses to erase it | The component does not start any more, so nobody can ask it for a legal hold. | Install the component again, remove it while it runs, then erase. |
| Windows says only that the removal failed | Windows shows no reason of its own. | Read the last lines of `<home>\.installer\installation.log`. |
| Setup asks to restart the computer | Windows holds a file of the component. | Restart. You can install the component again before or after it. |
| The setup program is missing | Somebody deleted files of the component. | Install the same package again, then remove it. |

## Next steps

- [Manage enrollment and uninstall tokens](manage-tokens.md)
- [Install a component by hand](install-by-hand.md)
- [Back up, restore and move a component](back-up-and-move.md)
- [Services, folders and ports](../reference/services-folders-and-ports.md)

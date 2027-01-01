---
description: "Restart a computer with a Control Plane, an Indexer or a Node so that others do its work meanwhile: ask in the Console or with a command, restart, and see that it is back."
tags: [Platform, Infrastructure, Operations]
publishedAt: "2026-12-25"
updatedAt: "2027-01-01"
---

# Restart a computer

Before you restart a computer with a Control Plane, an Indexer or a Node, for example for updates of its system, ask first: in the Console, or with one command on the computer. The Control Plane that leads then waits until others do the work of this computer. So two computers that stand in for each other are never away together.

## Restart it from the Console

1. Open the computer where you see it:

   - a Control Plane: **Infrastructure > Control Planes**, select it, then **More actions** and **Restart its computer**
   - an Indexer or a Node: its page, section **Software**, then **Restart its computer**

2. Read what runs on this computer, and what nobody can do while it is away.
3. Choose how long it may be away, and select **Restart this computer**.
4. Leave the computer on until the page says **Restart it now**. Then restart it. The page says when it is away. The turn ends by itself as soon as everything on the computer began again.

When you change your mind, select **Do not restart** or **It stays on**. A computer that still works 15 minutes after its turn began counts as one that stays on.

You need the permission **Plan and apply updates** (`updates:manage`). An administrator of a tenant can do it for a computer on which only Nodes and Indexers of this tenant run.

When the computer of the leader restarts, the lead moves to a replica while the Control Plane stops. You see the next pages from that one.

## Restart it with a command

### 1. Ask

Run it as Administrator or `root`, with the setup program of any component on the computer.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup away
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" away
```
{% endtab %}
{% endtabs %}

It waits up to an hour, says what it waits for, and ends with 0 as soon as the computer may go. You can stop it with Ctrl+C.

### 2. Restart the computer

Restart it or switch it off. `--minutes 120` with the command before says that it will be away longer than the usual hour, up to one day.

### 3. Let it come back

After the start, the update service says that the computer is back, and the next one can go. When the computer stays on after all, run `polarstrike-setup back`.

In a script, let the restart follow only when the command ends with 0. It ends with 4 when others still need the computer after an hour.

## Let a patch tool do it

Tell your tool to install updates without a restart, and restart with one of these scripts afterwards. It can run on all computers at the same time: each one waits for its turn. When a computer gets no turn within an hour, the script ends without a restart and tries again at its next run.

{% tabs %}
{% tab title="Debian, Ubuntu" %}
With `unattended-upgrades`, set `Unattended-Upgrade::Automatic-Reboot "false";` and start this script with a timer after it:

```sh
#!/bin/sh
set -e
[ -e /var/run/reboot-required ] || exit 0
/opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup away
systemctl reboot
```
{% endtab %}
{% tab title="Red Hat, Rocky, Alma" %}
`needs-restarting` is in the package `dnf-utils`. With `dnf-automatic`, start this script with a timer after it:

```sh
#!/bin/sh
set -e
needs-restarting -r > /dev/null && exit 0
/opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup away
systemctl reboot
```
{% endtab %}
{% tab title="Windows" %}
Run it as a scheduled task with the account SYSTEM, after the updates of Windows:

```powershell
$waits = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired'
if (-not (Test-Path $waits)) { exit 0 }
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" away
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
Restart-Computer -Force
```
{% endtab %}
{% tab title="Ansible" %}
```yaml
- name: Ask for the turn of this computer
  ansible.builtin.command: /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup away
  become: true
  async: 3900
  poll: 15
- name: Restart it
  ansible.builtin.reboot:
  become: true
```
{% endtab %}
{% endtabs %}

On a computer with a Control Plane or an Indexer, write its folder in place of `Node`: `ControlPlane`, `AtlasIndexer` or `ForecastIndexer`.

## When it has to go now

On the page, **Restart without cover** appears while the computer waits. It asks you to prove again who you are.

`polarstrike-setup away --now` does not wait. It says what stands still until the computer is back. This is also the way when nothing can stand in: with a single Control Plane nobody can sign in meanwhile, but Nodes keep their logs and send them afterwards.

A computer that restarts without the command loses nothing either. Others notice after a few seconds that it is gone. But nobody keeps a second one from going at the same time. When Control Planes or Indexers on several computers begin again within five minutes and nobody asked before, the administrators of the platform get a notification that names them.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "This computer cannot go yet." | Others need it, or no Control Plane answers. The sentence says which. | Run the command again later, or add `--now`. |
| "No Control Plane waits for this computer." | No component on it works right now, or it belongs to no deployment. | Restart it. |
| "No Control Plane heard that this computer is back." | The network is not there yet, or every Control Plane is down. | Nothing. The update service tells it as soon as one answers. |

## Next steps

- [Several Control Planes](control-planes.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Commands on the host](../reference/commands.md)

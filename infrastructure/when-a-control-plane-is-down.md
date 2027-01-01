---
description: "What goes on when a Control Plane is down, who does its work, what people, Nodes and Indexers notice, and what to do when nobody leads."
tags: [Platform, Infrastructure, High availability]
publishedAt: "2026-12-24"
updatedAt: "2026-12-24"
---

# When a Control Plane is down

The others notice it by themselves and do its work. In most cases you have nothing to do except repair the host. This page says what happens, and what to do in the few cases that need a person.

| You want to | Read |
| --- | --- |
| Know who does the work now | [What happens by itself](#what-happens-by-itself) |
| Know what people notice | [What people see](#what-people-see) |
| Know what Nodes and Indexers do | [What the other computers do](#what-the-other-computers-do) |
| Get the platform back when nobody leads | [When nobody leads](#when-nobody-leads) |
| Start a technology that rests | [A technology that does not run](#a-technology-that-does-not-run) |
| Get a lost host out of the list | [When it never comes back](#when-it-never-comes-back) |

## What happens by itself

| What is down | What happens | How long it takes |
| --- | --- | --- |
| The program of a Control Plane, on a host that runs | The one named at **If this one is down** does its technologies | A few seconds |
| A whole host, its power or its network | The same | About 25 seconds |
| One technology, while the rest works | Only this technology goes to the stand-in | About 25 seconds |
| The leader | The first complete High replica leads. A technology of the former leader runs at another one at once | About 30 seconds |
| The leader, when no High replica answers | The next replica leads, after it has put all changes into its database | Up to 1 minute more for a Normal one, some minutes for a Low one |
| The line to a whole building | Both go on, each with its own leader, and are joined afterwards. See [Two buildings](two-buildings.md) | One to two minutes |
| The leader, and there is no replica | The others go on with their technologies as long as the data can be reached. Nobody can sign in | Until the host is back |

- **Nothing that was saved is lost** when a complete replica takes over. A change counts as saved only when a replica has it on its disk too.
- **Work that was interrupted goes on.** A stand-in ends what the lost host held and does it again, or says that it was not finished.
- **The work goes back by itself.** When the Control Plane is well again for a minute, it gets its technologies back. One that fails again and again waits longer each time, up to one hour.
- **The lead does not go back.** The replica that took over keeps it. Use [Make leader](control-planes.md#make-another-one-the-leader) when you want the old order again.

All administrators of the platform get a message that names the Control Plane, the technologies and who does the work now.

## What people see

| What happens | What a person sees |
| --- | --- |
| A Control Plane stops while it reads something | Another one with the technology answers, after four seconds at most. |
| A Control Plane stops while it changes something | The change is not sent a second time. The Console says that nobody knows whether it was done, and the audit trail says the same. Look before you repeat it. |
| The leader changes | What is open stays on the screen. What was saved in this moment waits for up to one minute and goes to the new leader. Whoever opens a page sees "The platform moves to another Control Plane. This page opens again by itself." |
| No Control Plane runs a technology | Its pages say so and open again by themselves. The rest of the platform works. |
| A file is being uploaded | The upload goes on when the platform answers again within two minutes. After that, choose the same file again within a day. Only the missing part is sent. |

The browser takes the next address of the platform by itself, when [the name leads to every replica](control-planes.md#the-name-of-the-platform). After the loss of a whole host the first page can take up to 20 seconds.

## What the other computers do

| Who | What happens |
| --- | --- |
| A Node that has joined | It notices the silence at its next report and sends the one after it to the next Control Plane. That takes less than a minute. Telemetry goes on to the Indexers all the time. |
| An Indexer that has joined | It notices nothing. It takes records and answers searches with the settings that it has. The Control Plane that leads next calls it. |
| A host that joins | The join command names the leader and every replica. The host asks the next one when one is silent, and names the silent ones when none answers. |
| The Keystone Scanner | It asks the next one when you [name several addresses](/docs/keystone/scanning-fabric/scanner-command-line.md). |
| The License | It goes on, also when the Control Plane it was activated on never comes back. The next request file takes it over. See [Import a License](../administration/import-a-license.md#when-the-computer-of-the-license-is-gone). |
| Packages and detection models | Each Control Plane keeps its own copy of every file, so any of them can give it to a host. |

## When nobody leads

In three cases the platform waits for a person, because only a person can see what is true:

- The leader is gone, and the only replica cannot know whether it still works somewhere behind a broken line.
- The leader is gone, and the replica that is left does not have the last changes.
- There is no replica.

The Console then shows the page "Waiting for an administrator" with the command that lets the platform go on.

1. Go to the host of the leader. When it can run again, start it. That is always the best way, because nothing is lost.
2. When it cannot, **switch it off** and make sure that it stays off.
3. On the replica, run `lead`:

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

The command shows the name of the leader and the time of the last change that this host has. Everything after this time is missing when you go on. Type the word `yes`, and this replica leads.

{% hint style="warning" %}
Two leaders at the same time would both take changes. So never type `yes` while the former leader can still run.
{% endhint %}

When the former leader starts again later, it follows the new one by itself. What only it had saved is not lost: it lies in a folder on its computer for a month, and the page **Control Planes** names the folder.

When the former leader answers, `lead` asks it to give the work away, and nothing is lost. A federated Control Plane cannot lead, because it has neither the data nor the keys.

Without a replica and without the host of the leader, [bring everything back from the last backup](backup.md#bring-everything-back) on a new host.

## A technology that does not run

| The page says | Why | What to do |
| --- | --- | --- |
| "Polaris does not run at the moment", and nobody stands in for it | **If this one is down** is **Nobody**, or no Control Plane is left that has it | Give the technology to a Control Plane that works, in **Change** |
| "Polaris ended cp-2 and cp-3. It rests. Start it again." | It ended the program of two Control Planes shortly after they began with it. It stops, so that it does not take the rest of the platform with it | Read the message, repair the reason, for example a full disk or an update that is missing. Then select **Start it again** |

## When all addresses change at once

A Node and a replica know where every Control Plane is. When all of them get new addresses at the same time, for example with a new network, they know none of the new ones. Tell each computer one of them. Nobody joins again: the key of the Control Plane proves who answers, and it says where the others are.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-node find cp-1.example.com
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-node.exe" find cp-1.example.com
```
{% endtab %}
{% endtabs %}

1. Correct the address of the leader first, in the settings on its host. See [Change a name or a port](change-an-installation.md#change-a-name-or-a-port).
2. Run the command on each replica and each federated Control Plane, with the address of the leader.
3. Run it on the Nodes, with the address of any Control Plane. An Indexer needs nothing: the Control Plane calls it.

The command is the same for every program: see [Commands](../reference/commands.md#find-a-control-plane-again). When you change one address after the other, you do not need it. With names in your DNS you never do.

## When it never comes back

1. When it was the leader, make sure that a replica leads now.
2. Select it, then **More actions** and **Remove**. See [Remove a Control Plane](control-planes.md#remove-a-control-plane).
3. Take its address out of the name of the platform.
4. Give the hosts that name only this one the address of another. They stay joined. See [Name several Control Planes](change-an-installation.md#name-several-control-planes).
5. Add a new one, so that the next loss is covered too.

## Next steps

- [Several Control Planes](control-planes.md)
- [Two buildings](two-buildings.md)
- [Repair or recover an installation](repair-or-recover-an-installation.md)
- [The backup of the Control Plane](backup.md)
- [Smart LLM Pools](smart-llm-pools.md)

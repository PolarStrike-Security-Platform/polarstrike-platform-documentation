---
description: "Let several Control Planes share one platform: which kinds there are, how to add, change and remove one, and which computer takes over."
tags: [Platform, Infrastructure, High availability]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Several Control Planes

One deployment has one set of users and one or more Control Planes, each on its own host. **Administration**, **Control Planes** shows them all. You need nothing more for it: one License covers every Control Plane of the deployment, whatever its kind.

| You want to | Read |
| --- | --- |
| Know which kind you need | [Three kinds](#three-kinds) |
| Know how many hosts to take | [How many hosts](#how-many-hosts) |
| Add a Control Plane | [Add a Control Plane](#add-a-control-plane) |
| Know which technology runs where | [Technologies](#technologies) |
| Choose who takes over first | [Levels of a replica](#levels-of-a-replica) |
| Change the leader, or restart its host | [Make another one the leader](#make-another-one-the-leader) |
| Take a Control Plane away | [Remove a Control Plane](#remove-a-control-plane) |
| Know what happens when one fails | [When a Control Plane is down](when-a-control-plane-is-down.md) |

A second deployment with its own users and its own data is something else. See [Link a deployment](link-a-deployment.md).

## Three kinds

| Kind | What it does |
| --- | --- |
| **Leader** | People sign in here. It keeps users, keys and settings, and its data is the one that counts. There is always one. |
| **Replica** | An exact copy of the leader: its program, its settings, all keys and all data. It takes over when the leader is lost. It can run technologies too. |
| **Federated Control Plane** | It only runs technologies. It keeps no data and no keys, and nobody signs in there. It works with the data of the leader, so it has to stand close to it. |

Only a replica can become the leader. Without one, the page says all the time: "There is no replica. When cp-1 is lost, nothing takes over."

## How many hosts

| Hosts | A good way to use them |
| --- | --- |
| One | The leader runs everything. You add nothing, and nothing takes over when it is lost. |
| Two | The second one is a replica, and both run every technology. Both work all the time. |
| Three | A second replica, or a federated Control Plane for a technology that needs much, such as Polaris. |
| Five | The leader and one replica run no technology. Three federated Control Planes share Atlas, Forecast, Frontier, Keystone and Polaris. |

- **Three computers in one building make the takeover safe.** The leader and two others decide together who leads, so never two of them lead when a line breaks. The third one can be a Control Plane or an Indexer. Nobody has to set this up.
- **With a replica in a second building, both go on when the line between them breaks.** They are joined by themselves afterwards. See [Two buildings](two-buildings.md).
- **Keep the leader and the replicas to two or three hosts.** Each of them has all keys and all data. Take no replica on a host in a less safe place.
- **All replicas have the same system as the leader**, Windows or Linux, and the same processor type. For a federated Control Plane the system does not matter.

### What is separated, and what is not

A federated Control Plane reaches only the tables of the technologies that it runs. When somebody takes over the host of Polaris, the findings of Keystone stay closed, and nobody can make a user, a key or a certificate there. Polaris may search the logs through Atlas, so that way stays open to an intruder too.

The leader and its replicas have everything of every technology and every tenant. To keep the data of one technology away from the administrators of the platform, take a deployment of its own and [link it](link-a-deployment.md).

## Add a Control Plane

### Before you begin

- A host that meets the [requirements](../before-you-begin.md#the-hosts), and Administrator or `root` rights on it. Nothing of the Control Plane is installed there yet.
- A name in your DNS for the new host, or an address that never changes. The other computers find it there also after a restart of your network.
- The [open ports](#open-the-ports) between the hosts.
- The package of the version that your deployment has, for the system of the new host, on the page **Updates**. See [Publish installer artifacts](publish-installers.md).

### Create the command

Select **Add Control Plane** on the page **Control Planes**. The sheet opens with values that fit most deployments.

1. **Name**: how lists, records and messages call it, for example `cp-2`.
2. **Building**: computers in one building can be lost together. Choose the real one, because it decides who may take over. **New building** adds one.
3. **It runs**: its technologies. See [Technologies](#technologies).
4. **If this one is down**: who does its work until it is back: the leader, another Control Plane or nobody.
5. **Replica of the leader**: **No** makes it a federated Control Plane. See [Levels of a replica](#levels-of-a-replica).
6. **Create command**: shows one command for Linux and one for Windows. It works once and for one hour.

{% hint style="warning" %}
The command holds a secret. Copy it to the new host over a way that only administrators can read. The sheet shows it once.
{% endhint %}

### Run it and enter the code

1. Run the command on the new host, in a root shell or in PowerShell as Administrator. It downloads the package from the leader, checks it, installs it and prepares the host.
2. The command then shows a **code of 8 characters**, made from the key of this host: "The code of this computer is ABCD-EFGH. Enter it on the page Control Planes in the Console within an hour."
3. The sheet shows the name, the address and the system of the computer that used the command, and how long the way to the leader takes. Compare them with your host.
4. Read the code on the new host and type it into **Code on the computer**. Select **Add it**. For a replica the Console asks who you are again, because it gets all keys.

Whoever steals the command cannot join with it, because you type the code of your own host. After three wrong codes the command ends. When two computers use the same command, neither is added, and all administrators of the platform get a message.

The new Control Plane gets its certificate, the list of the other ones and exactly the keys that it needs. A replica copies the data of the leader first. The list shows how far it is.

**Take the command back** ends a command that you do not need any more.

### When the connection breaks in between

Run the same command again on the same host. It goes on where it stopped. When the hour is over, create a new command.

### With your own PostgreSQL

When the leader uses [your own PostgreSQL](install-the-control-plane.md#use-your-own-postgresql), every Control Plane uses it. Put the file with its address on the new host first and name it at the end of the command: on Linux write `--database-url-file /root/database-url` behind `--token-stdin`, on Windows `-DatabaseUrlFile C:\Secure\database-url` behind the token.

With your own PostgreSQL, copies of the data and their takeover are the work of your PostgreSQL. **Replica of the leader** then only says who gets the keys and who leads next. The address must always lead to the server that writes.

### With your own key service

When a key service of yours holds the keys of the tenants (`key_provider = "command"` under `[crypto]`), set the command up on every replica too. Each replica tries it every minute with one key. One that cannot open the key does not lead, and the page says "cp-2 cannot open keys with the key service. It cannot lead."

While your key service is silent, the keys that were open go on for 24 hours. When the command ends with the exit code 77, it says that a key is withdrawn: nothing is opened with it any more, from that moment on.

### Open the ports

| From | To | Port | For |
| --- | --- | --- | --- |
| People | Leader and replicas | 8443 | The Console |
| Nodes and hosts that join | Leader and replicas | 8443 and 8453 | Joining, settings and reports |
| Leader and replicas | Indexers | 8444 for Atlas, 8445 for Forecast | Settings, orders, searches and the health of each Indexer |
| Every Control Plane | Every other Control Plane | 8453 | Requests that they pass to each other, and the data of the platform where port 8454 is closed |
| Every Control Plane | Every other Control Plane | 8454 | The data of the platform |

Setup opens them in the firewall of Windows. On Linux it shows the commands. Everything between the hosts is encrypted, and both sides show their certificate. See [Ports](../reference/services-folders-and-ports.md#ports).

### The name of the platform

People, passkeys and links in emails use one name, for example `security.example.com`. Give it one address entry for the leader and one for each replica. Every one of them shows the same platform, because a replica passes everything to the leader. When a host is lost, the browser takes the next entry by itself.

The page says which replica the name does not lead to. A federated Control Plane needs no entry.

- **A certificate of your own** has to lie on every replica too. See [Use your own certificate](install-the-control-plane.md#use-your-own-certificate). Without one, each replica gets a certificate for this name from the platform.
- **A load balancer** is not needed. When you have one, let it ask `/readyz`, and let it try the next Control Plane only when no connection could be opened. A request that was already sent must not go to another one, because the request itself can be the reason why the first one stopped. HAProxy works this way by itself. For nginx, set `proxy_next_upstream off;`.

## Technologies

Atlas, Forecast, Frontier, Keystone and Polaris run where you want them. Select a Control Plane, then **More actions** and **Change**.

- **When several have the same technology**, all of them work on it, for people and in the background. The one with more free room takes more.
- **A technology that you take away** ends its open work there first. Then the host loses its rights in the database.
- **Each technology needs memory.** The sheet says under a choice how much it is, and when a stand-in would have too little.
- **A language model at an address such as `localhost`** can be used only by the Control Plane on the same host. Choose it under **Runs on the computer of**, or give the model an address that all of them reach. See [Smart LLM Pools](smart-llm-pools.md).
- **Distance counts.** A page of a federated Control Plane needs many small answers of the leader. Above 5 milliseconds the sheet warns that its pages will be slow.

## Levels of a replica

Every replica gets every change at once and has it on its disk. The level says when it puts the changes into its own database, and so who takes over first.

| Level | Takes over | Can bring back |
| --- | --- | --- |
| **High** | First, in about 30 seconds | Nothing. It repeats a mistake at once |
| **Normal** | When no High one answers. It needs up to 1 minute more | What was deleted or changed by mistake in the last hour |
| **Low** | When no High and no Normal one answers. It needs some minutes more | Any moment of the last day. It needs more room on its disk |

Fill the levels from above: at least one High replica comes before a Normal one, and at least one Normal one before a Low one. A choice that does not fit yet is off, and says why: "Set another replica to High first."

When the last High replica does not answer, the next one counts as High until it is back. The row says so: "Replica, Normal, now High". When you remove the last High replica or give it another level, the next one moves up for good, and the page asks first.

A Normal or Low replica can also lead with an earlier state of the whole platform, for example the one before an update. See [Go back to an earlier state](../reference/commands.md#go-back-to-an-earlier-state).

A replica that leads does everything that the leader did. So each replica tries once a day whether it reaches the directory servers, sign-in providers, mail servers, webhooks, Telemetry servers, the place of the backups and the Indexers. The page names what is closed for it: "If cp-2 leads, ... cp-2 does not reach ldap.example.com:636." Open the way in your firewall. The sentence goes away with the next try, after one hour at most.

## Read the list

The rows stand in the order in which the Control Planes would lead.

| Column | What it shows |
| --- | --- |
| **Control Plane** | Its name and its address |
| **State** | **Works**, or what is wrong and since when |
| **Kind** | Leader, replica with its level, or federated. A replica also says how far it is behind |
| **Runs** | Its technologies, and how much work is under way |
| **Stands in for** | Technologies that it does for another one at the moment |
| **Building** | Where it stands, as soon as there is more than one building |
| **Version** | The version of its program |

Above the list stands only what you should do something about, one sentence each. When nothing stands there, nothing has to be done.

`polarstrike-control-plane status` on a host shows who leads, what runs there and how old its copy of the data is. See [Commands of the installed programs](../reference/commands.md#control-plane).

## Make another one the leader

Select a replica, then **More actions** and **Make leader**, for example before you repair the host of the leader. The leader gives the work away in order. Nothing is lost, and for a few seconds nothing can be saved. What people have open stays on their screens.

The lead does not go back by itself. Whoever leads keeps the work until you change it or its host is lost.

A leader whose service stops in order, for an update or a restart of its host, gives the lead away by itself first. So you need the button only when you want another leader for longer.

## Remove a Control Plane

Select it, then **More actions** and **Remove**. The page says what changes, and asks once.

- Its technologies go to the ones that have them too. One that nobody else has goes to its stand-in. When the stand-in is **Nobody**, the page tells you before that this technology will not run any more.
- It may be switched off already. Remove a host that never comes back, or that you do not trust any more.
- **A replica had all keys.** When you do not trust its host any more, change the keys afterwards. The page reminds you.
- To use the host again as a Control Plane, create a new command and run it there. To use it for something else, [remove the software](remove-software.md).

Make another Control Plane the leader before you remove the leader.

## Change the keys

Do this after a theft, or when you removed a replica and do not trust its host any more. Every key of the platform becomes another one while everything runs: the authority for the certificates, the keys that sign orders and settings, and those that lock the data.

You need the [recovery code](backup.md#keep-the-recovery-code). A thief who has a computer with all keys does not have it, so only you can do this.

1. Select **Change the keys** on the page **Control Planes**, type the recovery code and confirm that it is you.
2. Each Control Plane that has the keys starts again. This takes about a minute, and people wait for that long.
3. Nodes and Indexers take the new keys by themselves within minutes, and none has to join again. The sheet names those that have not taken them.
4. The certificates from before count for 14 more days at most, for machines that are away. They end by themselves earlier when every machine has a new one, but not before a day has gone. When you know that a thief has a key, select **End the former keys** as soon as the list is empty.
5. The sheet names the passwords of connected systems. Whoever had the keys could read them, so change them there and then in PolarStrike.
6. Select **End all sessions** when somebody can have a session or an API key that is not theirs. Everybody chooses a new password and sets up the app for codes again, and passkeys stay.
7. When a thief had the keys, make a new recovery code on the page **Backup**. Whoever had the keys can make a file that opens with the old code.

A machine that was off during the whole time joins again. So does one that you bring back from a backup of the time before.

A new recovery code that you make without the old one can change the keys only after 14 days, and every administrator is told about it. When you did not make it, change the keys with your code within this time: this ends the other one.

When your own key signs the certificates, it stays as it is. Change it as in [Change the certificate authority](../administration/change-the-certificate-authority.md).

## When a clock is wrong

The leader compares its clock with the clocks of the other Control Planes, and with the time at which the platform ran last. When they do not fit, a sentence stands above the list, `status` says it too, and the people who get messages about the platform get one: "The clock of cp-1 is 2 hours ahead of most other Control Planes."

Until this is settled, **nothing is deleted because of its age**: no old alerts, no finished runs, no history. Everything else goes on. A person who signs in with a code from an app reads that the clock may be wrong, because a right code can be refused then.

1. Compare the clock of the host that the sentence names with another clock.
2. When it is wrong, set it right on the host and switch on the time service of the system. The sentence goes away within a minute.
3. When it is right, for example because the platform was off for some weeks, select **The clock is right** and confirm. From then on old data is deleted again, and nobody can bring it back.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Control Planes** | `control_plane:read` |
| Add, change, remove a Control Plane or make one the leader, or say that its clock is right | `control_plane:manage` |
| Change the keys | `backup:manage` |

The page belongs to **Platform administration**. See [Tenants and scopes](../concepts/realms-and-scopes.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "This command does not count. Make a new one on the page Control Planes in the Console." | The command was used, taken back, or its hour is over. | Create a new command. |
| "This is not the code of cp-2." | The code on the new host is another one. | Read it again on the host itself. If it still does not fit, somebody else used the command: take it back and create a new one. |
| "This computer has the version 1.0.0 of the Control Plane, and the deployment has 1.1.0." | The host has an older package. | Copy a new command. It brings the right version. |
| "A replica needs the same system as the leader." | One is Windows and the other one Linux. | Choose **No** at **Replica of the leader**, or take a host with the same system. |
| "This computer says that others reach it at localhost" | The host does not know its own name. | Run the command again with the name or the address of this host at its end: `--public-address cp-02.example.com` on Linux, `-PublicAddress cp-02.example.com` on Windows. |
| "The clock of cp-2 and the one of the leader are more than two minutes apart." | One of the two clocks is wrong. | Set both right and run the command again. |
| "This deployment does not have the package of the Control Plane" | The package for this system was not downloaded yet. | Download it on the page **Updates**. |
| "cp-2 had saved changes that the next leader did not have. They are added to the platform by themselves." | It led, was lost, and another replica led without its last changes. | Nothing. When a value was changed on both sides, a person decides on the page [Conflicts](two-buildings.md). |
| "The platform was taken back to an earlier moment. What cp-2 had saved after it is in the folder …" | A person brought back an earlier state, so later changes do not come back. | Nothing, when you do not need them. Otherwise copy the folder that the sentence names: it is deleted after a month. |
| "The data of this computer is older than what it had before" | The disk of this host was put back, for example from a snapshot of the virtual machine, or it lost its last changes. The Control Plane changes nothing, so that no newer data is lost. | Nothing. A replica with the newer data leads after about a minute. When there is none, this Control Plane goes on after some minutes, and what another one has is added as soon as that one is back. |
| "This Control Plane asks the others first whether one of them has newer data. Not heard: cp-3." | It started, and one of the three computers that decide who leads does not answer. It could know something newer. | Start that host, or check the network. After a minute without an answer the Control Plane goes on by itself, and what the other one has is added as soon as it is back. |
| "The disk of cp-1 is 96 percent full." | The database, its log or something else on this host needs the room. The platform's administrators hear of it at 90, 95 and 99 percent. | Free some space on this host, or give the disk more room. When the disk of the leader is all but full and a replica has more room, the replica leads before anybody gets an error. |
| "The disk with the database is full, so nothing was saved." | Nothing is left on the disk of the leader, and no replica with room could take over. | Free some space there. Everything that was saved before is still there, and saving works again by itself. |
| "A file with changes is missing on this computer. This Control Plane copies all data of cp-1 again." | Somebody or a program deleted a file of the database service on this host, or its disk lost it. | Nothing. It is a complete replica again after the copy. Exclude the folder of the database from programs that delete or lock files. |
| "cp-2 cannot open keys with the key service." | The command for your key service is missing on this host, or the service refuses it. | Run the command by hand on this host. See [With your own key service](#with-your-own-key-service). |
| "The license was activated on another computer. Take it over on the page License first" | The new keys need a license that belongs to this computer. | Take the license over, then change the keys. |
| "The last change of the keys is not over yet." | The certificates from before still count. | Wait, or select **End the former keys**. |
| "Is cp-2 really in another building?" | It answers as fast as a computer beside the leader. | Choose the right building in **Change**. |

## Next steps

- [When a Control Plane is down](when-a-control-plane-is-down.md)
- [Two buildings](two-buildings.md)
- [Back up, restore and move a component](back-up-and-move.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Name several Control Planes](change-an-installation.md#name-several-control-planes)

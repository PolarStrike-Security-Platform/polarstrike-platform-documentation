---
description: "What happens when two buildings cannot reach each other: both go on, both are joined afterwards, and a person chooses only where both changed the same."
tags: [Platform, Infrastructure, High availability]
publishedAt: "2026-12-25"
updatedAt: "2026-12-25"
---

# Two buildings

With a Control Plane replica in a second building, the platform works on in both when the line between them breaks. Later both are joined by themselves. You choose only where people of both changed the same thing.

| You want to | Read |
| --- | --- |
| Know what goes on while the line is broken | [While both work alone](#while-both-work-alone) |
| Block somebody meanwhile | [Block a person or a key in both](#block-a-person-or-a-key-in-both) |
| Know how both become one again | [How they are joined](#how-they-are-joined) |
| Choose between two values | [Settle conflicts](#settle-conflicts) |
| Know what customers may get twice | [What can happen twice](#what-can-happen-twice) |
| Give an order about a building | [Orders about a building](#orders-about-a-building) |

You need a replica in each building. Each building also needs an Indexer that takes new records, so that its Nodes can send there, and one that keeps a copy of everything. Give the two copies different numbers, so that each building has a whole one. See [Keep a copy on another computer](plan-your-indexers.md#keep-a-copy-on-another-computer). [Several Control Planes](control-planes.md) says how to add a replica and how to choose its building.

## While both work alone

The building with the leader goes on. In the other one a replica takes over in one to two minutes. From then on both have a leader, both take logs from their own Nodes, run Detection Rules, and let people sign in and work.

A line over every page says since when, and in which building you work. People of a tenant read only that some changes may not be visible yet.

- **You see what your building knows.** A case that somebody opens in Amman is not in Berlin before both are joined.
- **New cases get a letter in one of the two**, for example CASE-4711-B, so no number is given twice.
- **Nothing is deleted for good.** What you delete is gone from the pages, and its data goes after both are joined.
- **Updates wait.**
- **Whoever is signed in stays signed in**, also when the browser reaches the other building.

Select **Buildings** in the line to see how many records each side changed and how often the line broke today.

## Block a person or a key in both

A building cannot know what the other one did while the line is broken. When you block a person, or revoke a key or a certificate, the Console says "Berlin does not know this yet. Do it there too." Sign in to the other building with its own address and do the same there.

A block at your sign-in provider works for both at once.

When the buildings reach each other again, a block of one counts in both within seconds, before anything else is joined. What the person changed after it, in either building, does not count until somebody decides on the page **Conflicts**: people whom the person blocked can sign in again, and accounts that the person made are switched off.

When a block would leave no platform administrator who can sign in, it does not count either, and waits on the same page.

## How they are joined

It begins by itself when the line was steady for a minute. Everybody goes on working meanwhile. At the very end nobody can save anything for a few seconds. Then one leader is left, and the Control Planes of the other building follow it.

| What both did | What counts afterwards |
| --- | --- |
| Only one building changed a record | That change |
| Both changed different fields of it | Both changes |
| Both changed the same field | The later change, until a person chooses |
| Both added comments, alerts or files | All of them |
| Both opened an alert for the same problem | One alert. An alert that somebody already worked on is never closed. |
| One blocked a person or took a permission away | The block |
| One set a legal hold | The hold |
| Both changed the password of the same person | Neither. The person sets a new one. |
| One deleted what the other one worked with | It is there again and switched off, until a person chooses |

What an interrupted joining had done stays done, and it goes on from there.

## Settle conflicts

The page **Administration > Conflicts** is in the menu while something waits there, and for 90 days after a joining. You need the permission **Settle conflicts**, and for each record the permission that you need to change it on its own page. Administrators of a tenant do not have it by themselves. A platform administrator adds it to a role.

1. Open **Conflicts**. Each row names the record, the field, and the value of each building with the person and the time.
2. Open a row to see both values beside each other and who changed them.
3. Choose what counts from now on: the value of one building, or what counts now. For some lists you can keep both.
4. Select **Settle**.

For many rows at once, choose them in the table and take one building for all of them. A case, an alert and a Detection Rule also show their own conflicts on their page.

- **Joined by itself** lists the changes of people that needed no choice. **Put back** takes one of them back.
- **A secret is never shown.** Set it again on its own page.
- **Somebody else decides about your own permissions.** You cannot settle a line that gives you one.
- The value that you did not take is kept for 90 days, unless its record is deleted before that.

People with the permission get a message after a joining, and once a week while something waits.

## What can happen twice

Both buildings act outside of the platform while they work alone. So a scheduled report can arrive twice, a playbook can block the same address twice, and a ticket can be opened twice. Emails from this time end with "You may get this message twice."

The view **Happened twice** on the page Conflicts lists what both sent.

A join token, a recovery code or a sign-in code that works only once can be used once in each building. The page then shows it as **Used twice**, with the names of the computers that joined with the token. Nothing is switched off by itself. Remove what does not belong to you.

## Orders about a building

Platform administrators find them under **Infrastructure > Control Planes > Buildings**, and in the line over every page.

| Order | Use it when | What it does |
| --- | --- | --- |
| **Join now** | You do not want to wait for a steady line | The joining begins at the next contact. |
| **Do not trust it** | Somebody else may have worked in that building | Nothing of it counts by itself. Every change waits on the page Conflicts. You can say it before the line is back. |
| **It will not come back** | The building is lost | Nobody waits for it any more, and what only it had is lost. With two or more platform administrators, two have to say so. You can take it back for 7 days. |
| **Let it lead afterwards** | You want the leader in that building | It leads after the joining. Without an order the building with more changes leads. |

When a computer was stolen or somebody broke into a building, also remove its Control Planes and change the keys. See [When it never comes back](when-a-control-plane-is-down.md#when-it-never-comes-back).

## When it does not begin

The sheet **Buildings** says what the joining waits for.

| It says | What to do |
| --- | --- |
| The other building has a newer version, or this one has | [Update](update-software.md) the older one. |
| Each building says that the other one is not trusted | Take one of the two orders back with **Trust it**. |
| The line was not steady | Nothing. After six hours it needs only ten seconds. **Join now** does not wait at all. |
| The other building belongs to another deployment | They were never one. Join the computers again as new replicas. |

A computer that was only switched off is joined in the same way when it starts again. You have nothing to do.

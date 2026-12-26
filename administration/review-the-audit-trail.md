---
description: "Find who did what and when, check that nobody changed the records, and read the change history of a record or the questions asked of Vela."
tags: [Platform, Administration, Audit]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Review the audit trail

The Control Plane records every change made with a signed-in session, and named events such as a Security Policy change, a secret rotation or a job that was queued. Each record is bound to the one before it, so a removed or altered record shows. A tenant has its own trail. **Platform administration** has the trail of the platform itself, for example of a tenant that was created or deleted.

| You want to | Read |
| --- | --- |
| See what happened | [Read the audit trail](#read-the-audit-trail) |
| Know that nobody changed the records | [Check the trail](#check-the-trail) |
| See who changed one record | [Read a record's change history](#read-a-records-change-history) |
| See what one person did | [Read a user's activity](#read-a-users-activity) |
| Search the records with StrikeQL | [Search the audit Index](#search-the-audit-index) |
| See the questions asked of Vela | [Review Vela runs](#review-vela-runs) |

## Before you begin

- The tenant whose trail you want to read, or **Platform administration**, chosen in the scope menu. See [Switch tenant or platform scope](../realms/switch-scope.md).

## Read the audit trail

Open **Administration**, **Audit Trail**. The list shows the last 7 days, the newest record first.

1. The time range shows older records.
2. **Result** shows only what was **Done**, has **Failed** or was **Refused**. **Not known** is a change after which the Control Plane stopped before it could say how it ended.
3. **Who** shows what one person did.
4. The search finds a word in what happened and in its details, for example the name of a tenant.

Select a record to open it: who did it, from which address, with which result, and what changed.

## Check the trail

**Check the trail** reads every record of the tenant or of the platform again and compares it with the one before it. A long trail takes minutes, and the page says how far it is. **Stop** ends the check.

When two buildings led alone for a time, each kept records of its own, and both are in the trail after they are joined. Both are checked. While the records of the other building are still arriving, the page says so and checks them when all of them are here.

When the page says **The audit trail was changed in the database**, somebody changed a record, or removed or added one, with access to the database. The Console and the API cannot do that. The page names the first record that does not fit, and **Show the records around it** lists what was recorded in the minutes before and after. Compare them with the copy in the audit Index or on your syslog server, and look at who can reach the database.

## Read a record's change history

A record with a **Change history**, such as a Node Policy, lists each change with **When** it happened, the **Actor**, the **Action** and its **Result**. **Open in the audit trail** shows the same changes with all their details.

## Read a user's activity

Open the user's page and select **View audit trail** under **Audit**. The audit trail opens with what this person did. See [Manage a user account](../identity/manage-a-user.md).

## Search the audit Index

The records are also delivered to the Atlas Index named audit. This needs Atlas and an Indexer that holds the Index. See [Enroll an Indexer](../infrastructure/enroll-an-indexer.md). In Atlas Discover, choose the audit Index. Each record holds who acted, the action, its outcome, the record it changed, and when. Filter by the actor or the action to follow one person or one kind of change. See the [StrikeQL quickstart](/docs/strikeql/guides/getting-started.md) for the query language.

## Review Vela runs

**Administration**, **Vela Audit** lists every question asked of Vela in the tenant. Select a run to see the answer, the tools Vela used, its citations and the changes it staged. **Show only this person's runs** keeps the runs of the person who asked it.

## Retention

The Control Plane keeps the audit trail for good, also that of a tenant that was deleted. The audit Index keeps its copy for a year. Its retention sets how long. To keep them longer elsewhere, send a copy to another system. See [Send records to a syslog server](send-records-to-a-syslog-server.md).

## Who can do what

| You want to | Permission |
| --- | --- |
| Read the audit trail and change histories, and check the trail | `audit:read` |
| Choose a person under **Who** | `users:read` |
| Search the audit Index in Discover | `discover:read` |
| Read every Vela run in the tenant | `vela:runs:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No recorded changes** | Nobody changed the record yet. | Nothing. |
| **Nothing recorded matches** | No record fits to the time and the filters. | Choose a longer time, or select **Clear filters**. |
| Discover finds no audit records | No Atlas Indexer holds the audit Index. | Place the audit Index on an Atlas Indexer. See [Manage an Indexer](../infrastructure/manage-an-indexer.md#place-indexes). |
| "Reading Vela runs needs the Vela: read run history permission. Ask an administrator for it." | You cannot read other people's Vela runs. | Ask an administrator. |

## Next steps

- [Manage a user account](../identity/manage-a-user.md)
- [Run an access review](../identity/run-an-access-review.md)
- [Send records to a syslog server](send-records-to-a-syslog-server.md)
- [Change Control Plane configuration](change-configuration.md)

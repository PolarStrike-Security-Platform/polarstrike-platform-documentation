---
description: "Group Nodes so the group's default Node Policy applies to its members, manage the members, and see how a Node's policy is resolved."
tags: [Platform, Infrastructure, Nodes, Groups]
publishedAt: "2026-11-20"
updatedAt: "2026-12-08"
---

# Group Nodes

A Node group places Nodes together so one default Node Policy applies to every member that has no policy of its own. Every tenant has a **Default Group** that each Node joins at enrollment unless you choose another, and a Node can belong to several groups.

## How a Node's policy is resolved

1. A policy chosen for the Node itself wins.
2. Otherwise the default policy of its highest priority group applies. On a tie, an ordinary group wins over the Default Group.
3. Otherwise the Default Group's policy applies.
4. Otherwise the Node runs the built-in defaults.

The Node's page says which of these applies, under **Policy**, **How it applies**. See [Manage a Node](manage-a-node.md#check-or-change-its-policy).

## Find a group

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-groups-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-groups.webp" alt="The Node Groups tab with seven groups, their description, default Node Policy, priority, members and Security Policies"></picture><figcaption><p>Node Groups</p></figcaption></figure>

Open **Infrastructure**, **Nodes** and select the **Node Groups** tab. Each row shows the group's description, its Node Policy, its **Priority** and how many Nodes are **Members**.

1. **Default node policy**: the filter that keeps the groups that hand out one policy.
2. **Create group**: starts a new group. See [Create a group](#create-a-group).
3. **Group name**: opens the group to edit it and manage its members.
4. **Default node policy**: the policy members receive when they have none of their own. **None** means members fall back to the next rule.

When a Node belongs to several groups, the higher **Priority** wins.

## Create a group

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-group-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-group-create.webp" alt="The Create node group sheet with the name, description, priority and default Node Policy of the group"></picture><figcaption><p>Create a Node group</p></figcaption></figure>

1. **Name**: a short name, for example `edge-gateways`.
2. **Description**: what the group is for, for example "Nodes fronting LLMs".
3. **Priority**: 100 unless you change it. The higher number wins.
4. **Node Policy of the members**: choose a published policy, or **No Node Policy** when another group decides on it. A default group always has one.
5. **Create group**: creates the group. Then add members.

You can also place a Node in a group when you enroll it, under **Node group (optional)** in the Add Node sheet.

## Manage the members

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-group-manage-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-group-manage.webp" alt="The Manage node group sheet on its Members tab, with a field to add a Node and the table of members"></picture><figcaption><p>Manage a Node group</p></figcaption></figure>

Select the group's name. **Manage node group** opens.

1. **Details**: the name, description, priority and default policy, saved with **Save changes**.
2. **Members**: the Nodes in the group.
3. **Add a Node**: search a Node by its name and select **Add**.
4. **Its Node Policy**: where the policy of a member comes from. **Its own** means that the policy of the group does not count for it.
5. Select a member and **Remove from this group** to take it out. A Node that took the policy of this group gets the one of another group right away.
6. **Done**: closes the sheet.

## Delete a group

Select groups with their checkboxes and choose **Delete**. The Nodes stay. Those that took the policy of the group get the one of another group. The Default Group and the default groups of the technologies cannot be deleted.

## Who can do what

| You want to | Permission |
| --- | --- |
| See Node groups | `nodes:read` |
| Create, change or delete a group, or manage members | `nodes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Changing the Default Group, or adding members to it, is refused | The Default Group needs an active fallback policy first. | Give the Default Group an active default policy, then try again. |
| The default policy cannot be chosen for the group | The policy runs roles of another technology than the group's Nodes. | Choose a policy for the same technology. |
| Deleting the Default Group is refused | Every tenant keeps one Default Group. | Delete other groups only. |
| A member does not run the group's policy | It has a policy of its own, or a group with a higher priority. | Open the group's **Members**: **Its Node Policy** says it for each one. |

## Next steps

- [Manage a Node](manage-a-node.md)
- [Create and publish a Node Policy](publish-a-node-policy.md)
- [Enroll a Node](enroll-a-node.md)

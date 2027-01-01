---
description: "Create an Indexer Policy, set field types, what each role sees and what an Indexer tells about itself, publish it, and apply it through Indexer groups."
tags: [Platform, Infrastructure, Indexers, Indexer Policy]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Publish an Indexer Policy

An Indexer Policy says how Indexers read the values of a record, what each role sees of the records, and what an Indexer tells about itself. Each policy is for the Indexers of all technologies, or only for those of Atlas or Forecast. Saving creates a draft and changes no running Indexer; only publishing does.

An Indexer looks by itself after its memory, its files and the free room on its disk, so there is nothing to set for them. How long records stay is set on each [Index](/docs/atlas/data-management/indexes.md).

| You want to | Read |
| --- | --- |
| See every Indexer Policy | [Find an Indexer Policy](#find-an-indexer-policy) |
| Start a new policy | [Create the policy](#create-the-policy) |
| Change what a policy sets, and publish it | [Edit, save and publish](#edit-save-and-publish) |
| Publish a policy that an earlier version of the platform saved | [A policy from an earlier version](#a-policy-from-an-earlier-version) |
| Apply one policy to many Indexers | [Apply it through a group](#apply-it-through-a-group) |

## Find an Indexer Policy

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexer-policies-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexer-policies.webp" alt="The Indexer Policies tab listing the Indexer Policies with their technology, status, revision and assigned Indexers"></picture><figcaption><p>Indexer Policies</p></figcaption></figure>

Open **Infrastructure**, **Indexers** and select the **Indexer Policies** tab.

1. **Technology**: shows only the policies for **All technologies**, Atlas or Forecast. The Default Indexer Policy is for all of them. **Status** beside it keeps **Active**, **Draft** or **Inactive** policies.
2. **Create indexer policy**: starts a new policy. See [Create the policy](#create-the-policy).
3. **Policy name**: opens the policy editor.

To take an active policy out of use, open it, select **More actions**, then **Switch off**, and confirm. Its Indexers follow the general policy again. The policy stays in the list as **Inactive**, and publishing it again puts it back in use.

To delete policies, select them and choose **Delete**. Policies that Indexers use are skipped.

## Create the policy

1. Select **Create indexer policy**.
2. Choose the **Technology**: **All technologies**, Atlas or Forecast. Enter the **Name**.
3. Set what you want to differ from the defaults, or nothing, then select **Create policy**.

The technology cannot change later. Everything else can, on the page of the policy.

## Edit, save and publish

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexer-policy-editor-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexer-policy-editor.webp" alt="The Indexer Policy editor with its sections for information, records, access, log and measurements, protection, usage and change history, and its Publish and Save draft buttons"></picture><figcaption><p>The Indexer Policy editor</p></figcaption></figure>

1. **Records**: one of the editor's sections. The table below lists them all.
2. **Publish to**: sends the saved draft to the Indexers that run the policy. A review of every changed value and every target opens first; confirm it to publish.
3. **Save draft**: saves your changes as a new draft revision.

| Section | What it sets |
| --- | --- |
| **Information** | Name and description. |
| **Records** | **Field types**: the type of a field in an Index. An Indexer brings a value to its type before it stores the record. **Table of countries**: see [Give Indexers a table of countries](#give-indexers-a-table-of-countries). |
| **Access** | What each role sees of the records, and whether it is written down who searched what. See [Limit what a role sees](#limit-what-a-role-sees). |
| **Log and measurements** | The Indexer's own log and measurements: what is kept on its host, what goes into the built-in Indexes, and which syslog servers get a copy. See [Send records to a syslog server](../administration/send-records-to-a-syslog-server.md#choose-the-servers-in-a-policy). |
| **Protection** | Whether an Indexer is uninstalled only with an [uninstall token](manage-tokens.md). |
| **Usage** | How many Indexers follow the policy. |
| **Change history** | Every recorded change to the policy, by whom and from where. |

An Indexer follows a published policy as soon as it has it, without a restart. The Control Plane sends it at once, or when the Indexer is back. What is already stored does not change: a field type counts for the records that come after it.

**Publication reports** shows which Indexers report the published revision. **Staged rollouts** releases a change to a few Indexers at a time, and **Revision history** brings back an earlier revision as a new draft, as for Node Policies. See [Create and publish a Node Policy](publish-a-node-policy.md#publish-in-staged-batches).

### Limit what a role sees

Without any rule, everybody who may search sees every record. Add a rule for each role in **Access**:

| In a rule | What it does |
| --- | --- |
| The role | Its name, for example `analyst`. As soon as one rule exists, a role without one sees nothing. |
| **Hidden fields** | The role cannot show, search, sort or count them. A hidden field also hides everything inside it: `user` hides `user.email`. |
| The filter | A condition in StrikeQL, for example `device.hostname STARTSWITH "eu-"`. The role sees only the records that fit. It cannot use a macro or a search of its own. |
| **Highest classification** | The role sees records up to this level. |

A person with several roles sees what any of them may see. The rules hold for every search: in Discover, on dashboards, in reports and in exports. When a tenant has several Indexers with different policies, the rules of all of them hold together.

### Give Indexers a table of countries

Parsers and searches can add the country of a public address when they have a table of them. PolarStrike ships none.

1. Put a CSV file on the computer of the Control Plane. With several Control Planes, put it at the same path on each. Each row is a first address, a last address and the two letters of a country:

   ```csv
   192.0.2.0,192.0.2.255,US
   2001:db8::,2001:db8::ffff,DE
   ```
2. Enter its path in **Records**, **CSV file**, save and publish the policy.

The account of the Control Plane must be able to read the file. You type the path because the file is on that computer, not on yours. When the file changes, the Indexers get the new one by themselves.

## A policy from an earlier version

An Indexer Policy that an earlier version of the platform saved can hold a setting that this version no longer has.

| What you do | What happens |
| --- | --- |
| Nothing | The Indexers get their settings as before. The Control Plane does not read the setting when it sends them. |
| Save the policy | The save takes the setting out. Everything else stays as it was. |
| Publish a saved draft that still holds the setting | The review refuses it and asks you to open the policy and save it again. |
| Add a setting that this version does not know | The save refuses it and names it, as before. |

To publish such a policy:

1. Open the policy. A notice above **Policy controls** names the settings that this version no longer has.
2. Select **Save draft**. While the notice shows, you can save without changing anything else. The save takes the named settings out, and the notice goes away.
3. Select **Publish to** and confirm the review.

A policy without such a setting shows no notice, and **Save draft** can be selected only after a change.

An earlier revision that you restore from **Revision history** is saved without such a setting. A policy that comes back from a [backup](backup.md#bring-one-thing-back) is accepted with it. Save it once before you publish it.

## Apply it through a group

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexer-groups-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexer-groups.webp" alt="The Indexer Groups tab listing the Indexer groups with their technology, default Indexer Policy, priority and members"></picture><figcaption><p>Indexer Groups</p></figcaption></figure>

An Indexer group hands its default policy to every member without a policy of its own. Every Indexer joins the default group at enrollment, whatever its technology.

1. **Create group**: asks for the **Name**, for example `berlin-indexers`, the **Priority**, the **Technology** and the **Default Indexer Policy**. **All technologies** takes every Indexer, and only a policy for all technologies fits it. This choice cannot change later.
2. **Group name**: opens the group to edit its details and manage its members in one place.

When an Indexer belongs to several groups, the group with the higher priority decides. An Indexer with its own policy keeps it. See [Manage an Indexer](manage-an-indexer.md#change-its-policy).

## Who can do what

| You want to | Permission |
| --- | --- |
| See Indexer Policies | `indexer_policies:read` |
| Create policies and save drafts | `indexer_policies:manage` |
| Publish, stage, restore or switch off | `indexer_policies:activate` |
| Assign a policy to an Indexer | `indexers:configure` |
| Create and change Indexer groups | `indexer_groups:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "Correct the field types before you save." or "Correct the access rules before you save." | A value in that section is not valid. | Open the section. A list under the fields names what is wrong. |
| A policy cannot be deleted | Indexers use it. | Assign another policy to them first. |
| Searches of a role find nothing | The policy has rules, and none for this role. | Add a rule for the role in **Access**, without anything in it when it may see everything. |
| Records have no country | The policy names no table, or the Control Plane cannot read it. It [records](../reference/events/atlas.md) why. | Correct the path or the file. |
| A target never reports the new revision | The Indexer is offline or could not apply the policy. | Open the Indexer's **Policy** section. |
| "These settings are not known", the names of the settings, and "Open the policy and save it again. That takes out what another version saved." | You publish a saved draft that holds a setting of another version of the platform. | Open the policy, select **Save draft**, then publish. See [A policy from an earlier version](#a-policy-from-an-earlier-version). |
| "These settings are not known" and the names of the settings, when you save | You added a setting that this version does not know. | Correct the names, or remove the settings. |
| "These settings have a value that would be stored differently" and the names of the settings | The value of a named setting is not one that this version keeps as it is. | Correct the values that the message names. |

## Next steps

- [Manage an Indexer](manage-an-indexer.md)
- [Enroll an Indexer](enroll-an-indexer.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)

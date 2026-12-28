---
description: "Create an Indexer Policy, set storage, tiers and query limits, publish it, and apply it through Indexer groups."
tags: [Platform, Infrastructure, Indexers, Indexer Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Publish an Indexer Policy

An Indexer Policy is the whole configuration of the Indexers that run it: storage, data tiers, security, query and ingest limits, and operations. Each policy is for the Indexers of all technologies, or only for those of Atlas or Forecast. Saving creates a draft and changes no running Indexer; only publishing does.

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
2. Choose the **Technology**: **All technologies**, Atlas or Forecast. Enter the **Name**. **Description**, **Environment** and **Log level** are optional.
3. Read the note on when settings apply, then select **Create policy**.

The technology cannot change later. Open the policy to set the rest.

## Edit, save and publish

<figure><picture><source srcset="../.gitbook/assets/platform-ops-indexer-policy-editor-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-indexer-policy-editor.webp" alt="The Indexer Policy editor with its sections for information, storage, cold tier and integrity, security, query and ingest, operations and change history, and its Publish and Save draft buttons"></picture><figcaption><p>The Indexer Policy editor</p></figcaption></figure>

1. **Storage**: one of the editor's sections. The table below lists them all.
2. **Publish to**: sends the saved draft to the Indexers that run the policy. A review of every changed value and every target opens first; confirm it to publish.
3. **Save draft**: saves your changes as a new draft revision.

| Section | What it sets |
| --- | --- |
| **Information** | Name, description and environment. |
| **Storage** | The storage format, compression, retention, flush and write-ahead log. |
| **Cold tier & Integrity** | The folder for older data, the integrity check of each read, and the segment catalog. |
| **Security & Schema** | Connection security, field mappings and field and document restrictions. |
| **Query & Ingest** | Ingest limits, query limits and memory, background jobs, search macro limits and query audit. |
| **Operations** | Replication, snapshots, the names of the host settings that hold secrets, and the Indexer's own log and measurements: what is kept on the machine, what goes to the Index, and which syslog servers get a copy. See [Send records to a syslog server](../administration/send-records-to-a-syslog-server.md#choose-the-servers-in-a-policy). |
| **Change history** | Every recorded change to the policy, by whom and from where. |

Settings take effect at two moments:

| Takes effect | Settings |
| --- | --- |
| At the Indexer's next policy check | Log and measurements, syslog servers, sync intervals, ingest limits and query limits |
| At the Indexer's next restart | Storage and write-ahead log format, security, search macro limits, snapshots and replication |

**Publication reports** shows which Indexers report the published revision. **Staged rollouts** releases a change to a few Indexers at a time, and **Revision history** brings back an earlier revision as a new draft, as for Node Policies. See [Create and publish a Node Policy](publish-a-node-policy.md#publish-in-staged-batches).

{% hint style="info" %}
A secret is never stored in the policy. The field holds the name of the setting on the Indexer host that carries it.
{% endhint %}

### Folders for cold data and snapshots

A folder that you name in **Cold tier & Integrity** or for snapshots must exist on the host of every Indexer that runs the policy, and the account of the Indexer must be able to write there. Setup gives rights only on the folders that it made itself. The example is for an Atlas Indexer and the folder `/data/cold` or `D:\Cold`:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo install -d -m 0700 -o polarstrike-atlas-indexer -g polarstrike-atlas-indexer /data/cold
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
New-Item -ItemType Directory -Force D:\Cold | Out-Null
icacls D:\Cold /inheritance:r /grant 'NT SERVICE\polarstrike-atlas-indexer:(OI)(CI)M' '*S-1-5-32-544:(OI)(CI)F' '*S-1-5-18:(OI)(CI)F'
```
{% endtab %}
{% endtabs %}

For a Forecast Indexer, use `polarstrike-forecast-indexer`. Use a new, empty folder: the command for Windows takes the rights of everybody else away.

You type these paths. They are folders on the host of the Indexer, not on your computer, so the Console offers no file dialog for them.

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

1. **Create group**: asks for the **Name**, for example `cold-tier-indexers`, the **Priority**, the **Technology** and the **Default Indexer Policy**. **All technologies** takes every Indexer, and only a policy for all technologies fits it. This choice cannot change later.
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
| "Fix the field mapping errors before saving." or another "Fix the ..." message | A value in that section is not valid. | Open the section the message names and correct the marked fields. |
| A policy cannot be deleted | Indexers use it. | Assign another policy to them first. |
| A setting did not change on the Indexer | It takes effect at the next restart. | Restart the Indexer, or wait for its planned restart. |
| An Indexer cannot write to a folder of the policy | Its account has no right there, or the folder does not exist on that host. | [Make the folder and give the right](#folders-for-cold-data-and-snapshots). |
| A target never reports the new revision | The Indexer is offline or could not apply the policy. | Open the Indexer's **Policy** section. |
| "These settings are not known", the names of the settings, and "Open the policy and save it again. That takes out what another version saved." | You publish a saved draft that holds a setting of another version of the platform. | Open the policy, select **Save draft**, then publish. See [A policy from an earlier version](#a-policy-from-an-earlier-version). |
| "These settings are not known" and the names of the settings, when you save | You added a setting that this version does not know. | Correct the names, or remove the settings. |
| "These settings have a value that would be stored differently" and the names of the settings | The value of a named setting is not one that this version keeps as it is. | Correct the values that the message names. |

## Next steps

- [Manage an Indexer](manage-an-indexer.md)
- [Enroll an Indexer](enroll-an-indexer.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)

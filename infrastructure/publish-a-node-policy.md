---
description: "Create a Node Policy with the roles a host runs, set each role's settings, and publish it to its Nodes at once or in staged batches."
tags: [Platform, Infrastructure, Node Policy]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Create and publish a Node Policy

A Node Policy is everything a Node runs: its roles and the settings of each role. The Control Plane keeps it, every Node fetches its own policy and applies it, and changes made on the host are put back. Saving changes nothing on a Node: only publishing does.

| You want to | Read |
| --- | --- |
| See every Node Policy | [Find a Node Policy](#find-a-node-policy) |
| Start a new policy | [Create the policy](#create-the-policy) |
| Change what a policy sets | [Edit and save a draft](#edit-and-save-a-draft) |
| Choose the Index that the records go into | [Where the records go](#where-the-records-go) |
| Send a change to the Nodes | [Publish to Nodes](#publish-to-nodes) |
| Send it to a few Nodes at a time | [Publish in staged batches](#publish-in-staged-batches) |
| Go back to an earlier revision | [Restore an earlier revision](#restore-an-earlier-revision) |
| Publish a policy that an earlier version of the platform saved | [A policy from an earlier version](#a-policy-from-an-earlier-version) |
| Take a policy out of use | [Switch a policy off](#switch-a-policy-off) |

## Find a Node Policy

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-policies-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-policies.webp" alt="The Node Policies tab with four Node Policies, their description, status, number of Nodes and revision"></picture><figcaption><p>Node Policies</p></figcaption></figure>

Open **Infrastructure**, **Nodes** and select the **Node Policies** tab. Each row shows the policy's description, **Status**, how many **Nodes** run it and its **Revision**, which grows by one with each save.

1. **Status**: shows only the policies in the states you pick. Only an active policy with published roles can be chosen for a Node.
2. **Create node policy**: starts a new policy. See [Create the policy](#create-the-policy).
3. **Policy name**: opens the policy editor.

A policy that Nodes use, or the default policy, cannot be deleted. Reassign its Nodes first.

## Create the policy

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-policy-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-policy-create.webp" alt="The Create node policy sheet with Frontier included, Polaris marked as not able to share the host, the compatibility matrix button, the policy name and the Create policy button"></picture><figcaption><p>Create a Node Policy</p></figcaption></figure>

1. **Node roles**: tick a role on the card of each technology the host serves. Ticking one includes the whole card with all its roles, and the card reads **Included**. A technology appears only when the License covers it.
2. **Compatibility**: opens **Role compatibility**, which shows which technologies can share one host.
3. **Not with**: a card that cannot share a host with one you included names the one that blocks it, and cannot be ticked.
4. **Name**: the policy name, for example `edge-gateways`. **Description** and **Log level** are optional.
5. **Create policy**: creates the policy. Then open it to set what it does.

For one host that collects Atlas Telemetry, scans for Keystone and guards AI traffic, include Atlas, Keystone and Frontier. The policy then runs the collector, scanner, gateway and engine roles. See [Node roles](../reference/node-roles.md).

## Edit and save a draft

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-policy-editor-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-policy-editor.webp" alt="The Node Policy editor with its sections grouped under Core and each included technology, and the Publication reports, Revision history, Staged rollouts, Publish and Save draft buttons"></picture><figcaption><p>The Node Policy editor</p></figcaption></figure>

1. **Core**: the sections every Node has, at the top of the section list. A group follows for each included technology, with the settings of its roles.
2. **Publication reports**: which Nodes report the published revision.
3. **Revision history**: earlier revisions and their restoration.
4. **Staged rollouts**: publishes to a few Nodes at a time.
5. **Publish to**: sends the saved draft to the Nodes. The button names its targets.
6. **Save draft**: saves your changes as a new draft revision. **Discard changes** beside it drops them.

| Group | Sections |
| --- | --- |
| **Core** | **Information** (name, roles and description), **Core Runtime** (Telemetry, collection and sync), **Request Limits**, **Updates** (when these Nodes may be updated), **Tamper Protection**, **Usage** (where the policy is assigned) and **History** (its change trail). |
| **Atlas** | The collector role. |
| **Keystone** | The scanner role. |
| **Frontier** | **Gateway** (its **Routes** are the upstream providers every Gateway Node of the policy forwards AI traffic to), **Conversations**, **Resilience**, **Engine** and **Detection models**. |

### Where the records go

You never choose an Indexer: each Node gets the list of them from the Control Plane and uses the next one when one is away. What you choose is the Index. An input of a pack or a source has its own. For all other records, such as the decisions of a gateway, use **Telemetry** under **Core Runtime**:

| Setting | What it does |
| --- | --- |
| **Default Index** | The Index for records that nothing else has an Index for. With **No Index** they wait on the Node until you choose one. |
| **Add a rule** | Sends some records to another Index. **Goes into the Index** names it. **Minimum severity** and **Dataset, * for any text** say which records the rule is for. The first rule that fits counts, from the top. |
| **Room for waiting logs (bytes, 0 = what the disk leaves)** | How much may wait on a Node while no Indexer takes it. See [When logs wait on a Node](manage-a-node.md#when-logs-wait-on-a-node). |

{% hint style="info" %}
Without a rule, a Node puts what it says about itself into the built-in Indexes `internal`, `metrics` and `audit`. As soon as there is one rule, the rules decide about these records too. Add rules for the datasets `polarstrike.node.metrics`, `polarstrike.node.audit` and `polarstrike.node.*` first when they shall stay there, and let the last rule take everything else.
{% endhint %}

### Records of the Nodes themselves

Under **Core Runtime**, **Log of the Node** sets what the Nodes report about themselves:

| Part | What you set |
| --- | --- |
| **On the host** | From which severity the log is written, as text or JSON, whether it is kept in files, and for how many days and megabytes. |
| **In the internal Index** | Whether the log is also sent to the Index of the tenant, and from which severity. |
| **Own records on syslog servers** | Which syslog servers of the tenant get a copy of the logs, metrics and audit records of these Nodes. See [Send records to a syslog server](../administration/send-records-to-a-syslog-server.md#choose-the-servers-in-a-policy). |

**Collect system metrics** and **Collect process metrics**, above it, choose what the Nodes measure.

**Updates** says when these Nodes may be updated. At first that is the window of their building. Select **Change time** for computers that must not restart then, and choose the days, when the window opens and closes, and the time zone. The window lasts at least 20 minutes, and an end before the beginning is on the next day. It counts at once, without publishing the policy. See [Update the software](update-software.md).

In **Tamper Protection**, **Require an uninstall token to remove assigned Nodes** stops anyone removing the software from a host without an uninstall token.

Values that belong to one host, such as its addresses and its buffer folder, are set on the page of the Node, never in the policy. Publish and history buttons stay unavailable while you have unsaved changes.

## Publish to Nodes

1. Select **Publish to** followed by the targets.
2. In the review, read **Policy field changes**, every value that changes, and **Targets**, every Node that receives the new revision.
3. Select **Publish reviewed change**.

The bar reports how many targets already run the new revision. **Publication reports** shows each Node's answer.

{% hint style="success" %}
On **Infrastructure**, **Nodes**, each target shows the new revision under **Node policy** and **Reported applied** under **Policy application**.
{% endhint %}

## Publish in staged batches

1. Save the draft, then select **Staged rollouts**.
2. Set **Targets per batch**: how many Nodes receive the revision in each batch, from 1 to 1000.
3. Set **Stabilization (seconds)**: how long each batch must report the new revision before the next one may start, up to one day.
4. Select **Review and start rollout**. The same review as a publication opens. Select **Start reviewed rollout** to release the first batch.

**Active rollouts**, in the same dialog, lists the rollouts of the policy; **Include completed** adds the finished ones.

After each batch, check the reports, enter the reason and select **Advance one batch**. **Pause releases**, **Resume releases** and **Withdraw staged changes** are there at every step.

## Restore an earlier revision

Select **Revision history**, choose a revision, select **Review restoration**, then **Restore reviewed draft**. The old revision becomes a new draft. Publish it to send it to the Nodes.

## A policy from an earlier version

A Node Policy that an earlier version of the platform saved can hold a setting that this version no longer has. The same is true for a setting that only a newer version knows.

| What you do | What happens |
| --- | --- |
| Nothing | The Nodes get their settings as before. The Control Plane leaves the setting out when it sends them. |
| Save the policy | The save takes the setting out. Everything else stays as it was. |
| Publish a saved draft that still holds the setting | The review refuses it and asks you to open the policy and save it again. |
| Add a setting that no technology here knows | The save refuses it and names it, as before. |

To publish such a policy:

1. Open the policy. A notice above the buttons names the settings that this version no longer has. A name with dots is a setting inside another one.
2. Select **Save draft**. While the notice shows, you can save without changing anything else. The save takes the named settings out, and the notice goes away.
3. Select **Publish to** and go on as in [Publish to Nodes](#publish-to-nodes).

A policy without such a setting shows no notice, and **Save draft** can be selected only after a change.

An earlier revision that you restore from **Revision history** is saved without such a setting. A policy that comes back from a [backup](backup.md#bring-one-thing-back) is accepted with it. Save it once before you publish it.

## Switch a policy off

Open an active policy, select **More actions**, then **Switch off**, and confirm. Its Nodes follow the general policy again. The policy stays in the list as **Inactive**, and publishing it again puts it back in use.

## Who can do what

| You want to | Permission |
| --- | --- |
| See Node Policies | `nodes:read` |
| Create a policy and save drafts | `nodes:manage` |
| Choose when the Nodes of a policy are updated | `nodes:manage` |
| Publish, stage, restore or switch off | `policies:activate` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Two technologies cannot run on the same Node | You included technologies that cannot share a host. | Remove one card, or use two policies on two hosts. Select **Compatibility** to check. |
| "A newer revision is available. Discard changes to load it, then review before saving." | Someone saved the policy after you opened it. | Select **Discard changes**, then make your change again on the newest revision. |
| A role cannot change on an active policy | The roles of a policy in use cannot change in place. | Create a new policy with the roles you need and assign it to the Nodes. |
| The sections of a technology are read-only | The License keeps that technology read-only. | See [Troubleshoot licensing](../troubleshooting/troubleshoot-licensing.md). |
| A target never reports the new revision | The Node is offline, or could not apply a part of the policy. | Open the Node's **Policy** section. See [Manage a Node](manage-a-node.md). |
| "These settings of the Node Policy are not known here, or their values are not valid", the names of the settings, and "Open the policy and save it again. That takes out what another version saved, and names what has to be corrected." | You publish a saved draft that holds a setting of another version of the platform. | Open the policy, select **Save draft**, then publish. See [A policy from an earlier version](#a-policy-from-an-earlier-version). |
| The same first sentence and the names, and "Correct or remove them." when you save | You added a setting that no technology on this Control Plane knows, or one of the named settings has a value that is not valid. | Correct the settings that the message names, or remove them. |

## Next steps

- [Enroll a Node](enroll-a-node.md)
- [Group Nodes](group-nodes.md)
- [Node roles](../reference/node-roles.md)

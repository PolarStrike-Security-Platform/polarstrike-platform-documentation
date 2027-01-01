---
description: "Find a Node, read its health and whether it runs its Node Policy, change its policy or roles, run commands, and disable, revoke or remove it."
tags: [Platform, Infrastructure, Nodes]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Manage a Node

**Infrastructure**, **Nodes** lists every enrolled Node of the tenant. A Node's page shows whether it is healthy and runs its Node Policy, and holds every action you can take on it.

| You want to | Read |
| --- | --- |
| Find a Node and read its state | [Find a Node](#find-a-node) |
| Read one Node's health and identity | [Open a Node's page](#open-a-nodes-page) |
| See which policy it runs, or change it | [Check or change its policy](#check-or-change-its-policy) |
| Start work again that the Node set aside | [Start work again that a Node set aside](#start-work-again-that-a-node-set-aside) |
| Rename it, change roles, update, disable or remove it | [Act on a Node](#act-on-a-node) |

## Find a Node

<figure><picture><source srcset="../.gitbook/assets/platform-ops-nodes-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-nodes-list.webp" alt="The Nodes tab listing five Nodes with their roles, host, version, Node Policy, policy application, health, reported config state, status and last heartbeat"></picture><figcaption><p>The Nodes list</p></figcaption></figure>

The **Nodes** tab lists every enrolled Node; the other tabs hold Node Policies, Node Groups, **Enrollment Tokens** and **Uninstall Tokens**. **Search nodes** finds a Node by name, host or role.

1. **Status**: shows only Nodes in the states you pick: Online, Degraded, Offline, Unknown, Enrolling, Disabled or Revoked.
2. **Add Node**: enrolls a new host. See [Enroll a Node](enroll-a-node.md).
3. **Node name**: opens the Node's page.
4. **Policy application**: whether the Node reports that it runs its policy. See the table below.
5. **Health**: the Node's health as the Control Plane computed it from the last heartbeat.

Select Nodes with their checkboxes to act on several at once: **Revoke access** or **Revoke and remove**.

When a Node is offline, degraded, of unknown health, drifted from its configuration, or its certificate expired or is overdue for renewal, a **Node health** banner above the list counts them. Sort by **Health** or **Reported config state** to find them.

| Column | What it shows |
| --- | --- |
| **Roles** | The roles the Node runs, such as collector, scanner or gateway. |
| **Host** | The host name the Node reports. |
| **Node policy** | Where its policy comes from, the policy name and its revision. |
| **Policy application** | **Reported applied**: every part of the policy is in use. **Awaiting policy**: a part is not loaded yet. **Recovered**: a part failed and came back. **Degraded**: a part failed to apply. **Last known**: the Node is offline, so this is its last report. **Not reported**: the Node has not reported yet. |
| **Health** | Healthy, degraded or unknown for an online Node, otherwise its status. A certificate that expired or is overdue for renewal adds a badge. |
| **Reported config state** | Whether the Node runs the configuration version it should, such as synced or pending. |
| **Status** | Online, Degraded, Offline, Unknown, Enrolling, Disabled or Revoked. |
| **Last heartbeat** | When the Node last reported. |

A Node is offline when its last heartbeat is older than 90 seconds or three heartbeat intervals, whichever is longer. Its health turns degraded when it reports a configuration error or drift, a part of its policy fails to apply, or its certificate is expired or overdue for renewal.

## Open a Node's page

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-page.webp" alt="A Node's page with its status, the vitals band for health, uptime, configuration, policy and last heartbeat, the section list and the Overview section"></picture><figcaption><p>A Node's page</p></figcaption></figure>

1. **Actions**: every action on this Node. See [Act on a Node](#act-on-a-node).
2. **Health**: the live health of the host and its resources. **Uptime** beside it says how long the Node has run.
3. **Configuration**: whether the Node runs the configuration version its policy sets.
4. **Policy**: the Node Policy it runs and the revision. Select the name to open the policy.
5. **Overview**: the sections of the page. **Overview** shows status, identity, host and roles. **Policy** shows the one policy it runs. **Network** lists its interfaces and where its services listen. **Telemetry** shows its logs and the Indexers it sends Telemetry to. **Security** lists recent Security Events. **Operations** holds its identity, lifecycle, commands and updates. **Diagnostics** shows the install context and host diagnostics. The roles of a technology can add sections of their own.
6. **Edit**: changes the Node's roles. A Node keeps at least one role.

The band also shows **Last heartbeat**, **Identity events (24h)** and **Posture**, the enforcement state the Node reports.

## Check or change its policy

Open the **Policy** section of the Node's page.

| Row | What it says |
| --- | --- |
| **Policy** | The Node Policy it runs. Select it to open the policy. When none resolves, the built-in defaults apply. |
| **Revision** | The published revision in use. |
| **How it applies** | **Chosen for this node**, **From its node group**, **From the default node group** or **Built-in defaults, no policy**. |
| **On the node** | Whether the Node runs that configuration, for example "Up to date, configuration version 9". **Sync now** asks the Node to fetch its policy now. |

To change it, select **Change policy** (or **Choose a policy** when none is chosen for this Node), and choose a published policy, or let the Node inherit from its group again. Only published policy configuration is applied. Every setting applies while the Node runs, except a new buffer folder or a new set of roles, which wait for its next restart.

What the policy sets is shown on the policy's own page, never on the Node's. See [Create and publish a Node Policy](publish-a-node-policy.md).

## Start work again that a Node set aside

A Node that ends by itself starts again and goes on where it was. Work that ran at that moment runs apart from other work then. When the Node ends with the same work again, it sets this work aside and goes on with everything else. A power cut, a restart of the computer, a stop of the service or an update does not count.

The Node's page then shows **Set aside** above its sections, and a notification tells you about it. Open a row for the reason.

- An input that reads again and again skips its turns for 15 minutes, then for 1 hour, 4 hours and a day. **Runs again** says when it tries once more.
- A new version of the Node Policy is not used. The Node keeps the last version that worked.
- A backfill waits until you start it again.
- A scan of Keystone fails with the reason, and an investigation of Polaris goes back with it. You start them again where you started them first.
- A detection model, Detection Rules, indicators or Security Policies of Frontier are not used. The Node keeps the ones before, and when it has none, those it brings along.
- Logs that wait on the Node stay there, and all others are sent.
- A command is answered with the reason and does not run again.
- **All of its work** stands there when the Node ended several times in a row shortly after its start. It still reports, takes a new Node Policy and answers commands, so you can correct it from here. A changed Node Policy starts the work at once.

Correct the cause first. A very large or damaged file, and an input or a rule with an extreme value, are the most frequent reasons. Then select **Start again**. The Node does all of this work once more, and sets a piece aside again when it ends with it again.

## When logs wait on a Node

A Node keeps its logs on its own disk while no Indexer takes them. When one Indexer is away, the Node sends to the next one of the same technology, so logs wait only when none of them takes any. What waits is sent when one takes logs again.

- **Room**: as much as the disk leaves. A fifth of the disk, and at least 2 GB, stays free, so a Node never fills the disk of the system. On a disk that is fuller than that, waiting logs still get up to 512 MB, but never more than half of what is free.
- **Less room**: enter a number in **Room for waiting logs (bytes, 0 = what the disk leaves)**, in the Node Policy under **Core Runtime**. A number above what the disk leaves changes nothing.
- **Another drive**: on the page of the Node, under **Telemetry**, select **Change settings** and enter a **Buffer folder on the host**. It counts from the next restart. The Node then copies what waits into the new folder and deletes the old one. With the logs it moves how far each input was read, so nothing is read twice. A folder that cannot be used changes nothing. While a drive is away, new logs wait in the Node's own folder, and the inputs that can wait are read again when the drive is back.

A Node deletes no waiting log. When three times as much waits for the Indexers of one technology as there is room left, the inputs that send to them and can wait stop reading. That is at three quarters of the room when nothing else waits. They go on at the same place later, and the inputs for another technology go on all the time. Syslog is still taken. When there is no room for it either, new logs that cannot wait are lost. The Node counts them and writes into its log how many were lost, and of which input or dataset (`ATLAS-3044` and `NODE-4004`).

The last tenth of the room is only for what the Node reports about itself, and this makes no input wait. When that is used up too, its newest reports are lost after a while, and `NODE-4004` says how many. See [When logs wait on the Node](/docs/atlas/data-ingest/collector-inputs.md#when-logs-wait-on-the-node) for each kind of input, and for the choice to delete the oldest logs instead.

## Act on a Node

<figure><picture><source srcset="../.gitbook/assets/platform-ops-node-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-node-actions.webp" alt="The Actions menu of a Node: Rename, Edit roles, Commands on the host, View audit in Discover, Disable, Revoke access and Revoke and remove"></picture><figcaption><p>The Actions menu of a Node</p></figcaption></figure>

1. **Rename**: changes the name shown everywhere.
2. **Edit roles**: changes the roles the Node runs. A new set of roles takes effect when the Node restarts.
3. **Commands on the host**: shows commands to copy and run on the host yourself: the status, a restart of the service, the newest log lines, and a repair of program, service and rights. The Console never runs a command there.
4. **View audit in Discover**: opens the audit records of this Node in Atlas Discover.
5. **Disable**: ends the Node's access to the Control Plane and keeps it out of new work. **Enable** gives the access back.
6. **Revoke access**: ends access for good and removes its policy and group bindings. The record and its history stay. The host is not stopped or uninstalled; to connect again it needs a new enrollment.
7. **Revoke and remove**: revokes access, then deletes the record and its history. Type the Node's name to confirm. Unfinished commands or updates block the removal.

The section **Software** shows the version of the Node and what comes next. With **Update now** it gets the version of the platform before its window. See [Update one of them now](update-software.md#update-one-of-them-now). **Restart its computer** asks for a turn to restart it. See [Restart a computer](restart-computers.md).

Remote commands, such as collecting diagnostics, draining or restarting the service, and rotating the Node's identity, are in the **Operations** section, where each one is tracked in the command history.

{% hint style="warning" %}
No action uninstalls the software from the host. See [Remove software from a host](remove-software.md). When Tamper Protection is on in the Node Policy, the removal needs an uninstall token. See [Manage enrollment and uninstall tokens](manage-tokens.md).
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| See Nodes and their pages | `nodes:read` |
| Rename, change roles or policy, run commands, start work again, disable, revoke or remove | `nodes:manage` |
| Update a Node | `updates:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Node health** banner with nodes offline | Their heartbeat stopped. | Check that the host runs and reaches the Control Plane on port 8453. Open the Node for its last report, and **Commands on the host** for its status and its log. See [Repair or recover an installation](repair-or-recover-an-installation.md). |
| **Policy application** reads **Degraded** | A part of the policy could not be applied on the Node. | Open the Node's **Policy** section for the part that failed and the reason. Fix the policy and publish it again. |
| **On the node** reads "Could not apply version …" | The Node refused the configuration. It keeps running the last version that worked, shown under **Runs instead**. | Read the **Error** row, correct the policy, and publish it again. |
| The log of the Control Plane has the record `CP-3045` for a request of this Node | The Control Plane refused the request as not valid. The Node does not get what it asked for and tries again. Until then it works with what it has. A setting that an earlier version saved in its Node Policy is no reason for this. | Read the sentence in the record and correct what it names. When the versions differ, update the older side. See [When the Control Plane refuses a request](../troubleshooting/troubleshoot-enrollment.md#when-the-control-plane-refuses-a-request). |
| The page shows **Set aside** | The Node ended again and again with this work. | See [Start work again that a Node set aside](#start-work-again-that-a-node-set-aside). |
| A certificate badge in **Health** | The Node's identity certificate expired or is overdue for renewal. | Rotate its identity in **Operations**. If it expired, [join the Node again](change-an-installation.md#join-again). |
| **Revoke and remove** is refused | The Node has commands or updates that have not finished. | Follow them in **Operations** until they finish, then try again. |

## Next steps

- [Group Nodes](group-nodes.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Change an installed component](change-an-installation.md)
- [Repair or recover an installation](repair-or-recover-an-installation.md)
- [Remove software from a host](remove-software.md)
- [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md)

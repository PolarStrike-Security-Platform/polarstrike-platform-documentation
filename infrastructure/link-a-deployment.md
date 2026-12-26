---
description: "Link a deployment with its own users and its own data to a main deployment, read what its state means, and end the link again."
tags: [Platform, Infrastructure, Licensing]
publishedAt: "2026-12-24"
updatedAt: "2026-12-24"
---

# Link a deployment

A linked deployment is a complete PolarStrike of its own: its own database, tenants, people, Nodes and Indexers. It works under the License of a main deployment and reports to it: its state, its components and what it uses. Take it for a site or a company that runs a platform of its own under one License.

| You want to | Read |
| --- | --- |
| Decide between a linked deployment and another Control Plane | [Linked deployment or another Control Plane](#linked-deployment-or-another-control-plane) |
| Link a deployment | [Create the invitation](#create-the-invitation) and [Accept it on the other deployment](#accept-it-on-the-other-deployment) |
| See the linked deployments | [Read the list](#read-the-list) |
| End a link | [End a link](#end-a-link) |
| Stop waiting for a deployment that is gone | [End without an answer](#end-without-an-answer) |

## Linked deployment or another Control Plane

| | Another Control Plane | Linked deployment |
| --- | --- | --- |
| Database | The one of the deployment | Its own |
| Tenants, people, Nodes, Indexers | The same | Its own |
| Sign in | At the leader, or at a replica of it | In its own Console |
| When the main side stops | A replica of the leader takes over | It works on by itself, with the last License state it got |

If you want the platform to go on when a computer fails, [add a Control Plane](control-planes.md) instead. A linked deployment can have several Control Planes of its own.

## Before you begin

- The License of the main deployment includes linked deployments. See [Licensing states](../concepts/licensing-states.md).
- The other deployment runs the same version and has its first administrator. See [Install the Control Plane](install-the-control-plane.md). When you update later, update the main deployment first.
- The other deployment has no linked deployments of its own and no open invitation.
- The other deployment reaches the main one on the ports 8443 and 8453. The main one never opens a connection to it.
- The main deployment has a name that other computers find. An installation that was made for `localhost` refuses to create an invitation. See [Rename the Control Plane](change-an-installation.md#rename-the-control-plane).
- The clocks of both sides are right.
- You are a platform administrator on both. The page opens in Platform administration. See [Tenants and scopes](../concepts/realms-and-scopes.md).

## Create the invitation

On the main deployment:

1. Open **Platform settings**, **Configuration** and there **Linked deployments**. As soon as one is linked, the page is also in the menu.
2. Select **Link a deployment**.
3. **Name of the other deployment**: how the list calls it, for example `berlin`. No other linked deployment may have the name, in any tenant.
4. **Address for the connection**: where the other deployment reports, for example `https://cp.example.com:8453`. The field holds the address of this Control Plane with port 8453.
5. **Tenant**: the tenant of the main deployment that the other one belongs to. With a single tenant it is chosen already.
6. Select **Create invitation** and copy the whole text, from the first brace to the last.

The invitation holds a one-time token and the certificate authority of the main deployment. The other deployment trusts that authority for this connection only, so there is no certificate to copy.

{% hint style="warning" %}
The invitation is shown once and works once, for one hour. Whoever has it can take the place of the other deployment, so send it only over a protected way.
{% endhint %}

## Accept it on the other deployment

1. Open **Platform settings**, **Configuration** and there **Linked deployments**.
2. Under **Main deployment**, select **Link to a main deployment**. When it is linked already, the button is **Change the main deployment**.
3. Paste the invitation and select **Prepare**. Nothing has changed yet. The page shows how far it is, until it reads **Ready to switch**.
4. Select **Switch** and confirm.

**Main deployment** now shows the address of the main one. This deployment reports every few seconds and gets its License state with the answer. The main deployment renews the certificate of the connection while both are connected.

You can still go back before step 4 with **Cancel change**. If the main deployment lists this one already, it first confirms that it removed it.

## Read the list

On the main deployment, the list shows the linked deployments of every tenant:

| Column | What it shows |
| --- | --- |
| **Name** | The name from the invitation, and the address of its Console. |
| **Tenant** | The tenant that it belongs to. |
| **State** | Whether it reported in the last 90 seconds. |
| **Runs** | The technologies that its last report named. |
| **Last contact** | When the last report came. |

Select a deployment, then **More actions** and **Components**, to see its Control Planes, Nodes and Indexers with their state and version.

The tenants, people, events and settings of a linked deployment stay there. You manage them in its own Console.

## End a link

On the linked deployment, under **Main deployment**:

1. Select **Stand alone**, then **Prepare**.
2. Select **Switch** and confirm.

The main deployment confirms that the link is over. All data stays. The deployment needs a License of its own from now on. See [Import a License](../administration/import-a-license.md).

To move it to another main deployment, use **Change the main deployment** with an invitation of the new one. Until you select **Switch**, it stays with the old one.

**Remove** in the list of the main deployment ends the link from there and withdraws its certificate. The data of the other deployment stays. Then use **Stand alone** on it, so that it stops asking for the old main deployment.

### End without an answer

A change waits when the other side has to confirm something and does not answer. It tries again by itself, and the page shows the reason. When the other side will never answer again, for example because its computer is lost, select **End without an answer**. The button appears after a first attempt in vain.

{% hint style="warning" %}
This ends the change on this side only, and you cannot undo it. If the other deployment still exists, it may still list this one. Remove it there, or the same name cannot be linked again.
{% endhint %}

The audit trail records who ended the change.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Linked deployments** | `control_plane:read` |
| Create an invitation, accept one, end a link, or remove a deployment | `control_plane:manage` |

## If something goes wrong

While a link waits, the page of the deployment that asks shows the reason. It tries again by itself as soon as you corrected it.

| You see | Why | What to do |
| --- | --- | --- |
| **Verify your identity** | The deployment asks for a fresh proof before it creates or prepares a link, switches it, ends it or removes a deployment. | Confirm with your passkey or authenticator app, then do it again. |
| "The own address of this Control Plane is https://localhost:8443, which no other computer can reach." | The main deployment was installed without a name for other computers. | Enter its name in the settings that the message lists, restart it and create the invitation. See [Rename the Control Plane](change-an-installation.md#rename-the-control-plane). |
| "A deployment with this name is already linked, here or in another tenant." | Another one has the name, or this one was linked before and not removed. | Remove the old one, or choose another name. |
| "This is not a complete invitation." | A part of the text is missing. | Copy it again. When the sheet is closed, create a new invitation. |
| "The main deployment did not accept the invitation." | It is older than an hour, was used already, or was made for another name. | Select **Cancel change**, create a new invitation and prepare the link again. |
| "The connection failed" or "It gives no answer" | The name leads nowhere, a firewall is in between, or the service does not run. | Open the address of the main deployment in a browser on the other computer. Open the ports 8443 and 8453. |
| "Its certificate is not valid at this moment." | The clock of one side is wrong, or the certificate has run out. | Set the date and the time on both sides. Then look at the certificate of the main deployment. |
| "Its certificate is made for another address." | The invitation names an address that the certificate does not hold. | Create the invitation with an address from the certificate of the main deployment. |
| "This Control Plane does not know the authority that issued its certificate." | The main deployment has a new authority since the invitation was made, or a proxy in between shows a certificate of its own. | Create a new invitation. Let the proxy pass the connection through, or give it a certificate from a public authority. |
| "The license of the main deployment does not include linked deployments." | The License lacks this feature, or it has run out. | Check **Licensing** on the main deployment. |
| "A deployment with linked deployments of its own cannot be linked to another one." | The deployment is a main deployment itself. | Remove the linked deployments, or link each one to another main deployment. |
| "The main deployment does not list this one." | It was removed there. | Use **Stand alone** on this deployment. If you want it back, link it again with a new invitation. |
| A deployment stays **offline** | It did not report for 90 seconds. | Check its service and its connection to port 8453. A deployment that was off for a few months connects again by itself. After a year its certificate has run out: [end the link](#end-a-link), with **End without an answer** when the main one does not confirm, remove it there and link it again. |

## Next steps

- [Add a Control Plane](control-planes.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Licensing states](../concepts/licensing-states.md)
- [Review the audit trail](../administration/review-the-audit-trail.md)

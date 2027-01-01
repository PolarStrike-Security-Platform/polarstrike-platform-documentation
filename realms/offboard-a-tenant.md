---
description: "Offboard a tenant to block every sign-in, bring it back within 30 days, or delete it with a receipt for each part of the platform."
tags: [Platform, Tenants, Deletion]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Offboard and delete a tenant

Offboarding a tenant stops everyone in it from signing in and puts it in the bin for 30 days. Until then it keeps everything it has, and you can bring it back. After 30 days the platform deletes its data for good. You can also delete it earlier. All of this happens in **Platform administration**.

## Before you begin

- The **Platform administrator** role. See [Tenants and scopes](../concepts/realms-and-scopes.md).
- **Platform administration** chosen in the scope menu. Inside a tenant, these actions are not offered. See [Switch tenant or platform scope](switch-scope.md).
- An account that does not belong to the tenant. You cannot offboard the tenant that your own account belongs to.
- Everything the tenant wants to keep, exported: its reports, the results of its searches, and its people and audit trail with **Export records**. See [Hand out the records of a tenant](create-a-tenant.md#hand-out-the-records-of-a-tenant). After offboarding nobody can sign in to it.
- A second sign-in factor on your account, in case the deployment asks you to confirm it is you. See [Set up multi-factor authentication](../account/set-up-mfa.md).

{% hint style="warning" %}
A deletion cannot be undone. Once it has begun, the tenant cannot be brought back, whether you started it or the 30 days were over.
{% endhint %}

## Offboard the tenant

<figure><picture><source srcset="../.gitbook/assets/platform-access-tenant-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-tenant-actions.webp" alt="A tenant sheet with its overview and the More actions menu open on Offboard tenant"></picture><figcaption><p>Offboard a tenant</p></figcaption></figure>

On the **Tenants** page, select the tenant to open its sheet, then select **More actions**.

1. **Overview** shows the tenant's name, slug and status. Check that it is the tenant you mean.
2. **Deleted together with it** counts its users, groups, roles, service accounts, API keys and sign-in providers, and the tenants below it.
3. **Offboard tenant** opens a confirmation that names the tenant. Read what offboarding does, then select **Offboard tenant**.

The sheet then shows until when the tenant is **In the bin**. The list of tenants shows the same time. While it is there, its rules and jobs stand still, and its Nodes keep their logs.

## Bring the tenant back

1. On the **Tenants** page, select the tenant.
2. Select **Bring tenant back**, read what it does, then select **Bring tenant back** again to confirm.

The tenant has everything it had and the status from before. One that was suspended is suspended again.

## Delete the tenant

After 30 days in the bin the platform deletes the tenant by itself. A legal hold keeps it in the bin until the hold is released. To delete it earlier:

<figure><picture><source srcset="../.gitbook/assets/platform-access-tenant-delete-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-tenant-delete.webp" alt="The sheet of an offboarded tenant with the notice that its data is retained until deletion, and the Delete tenant button"></picture><figcaption><p>Delete an offboarded tenant</p></figcaption></figure>

1. On the **Tenants** page, select the tenant, then select **More actions**.
2. **Delete tenant now** opens a confirmation that names the tenant. Type the tenant's name to confirm, then select **Delete tenant**.

Deletion purges the tenant's data and issues a receipt for each part of the platform. Audit records, the deletion receipts and the archived tenant record they refer to are kept. An active legal hold or a retention window that has not ended refuses the deletion before anything is removed.

The deletion also removes what still waits to be sent for the tenant: notifications, emails, webhooks, tickets, records for an Indexer, and the records for syslog servers on the disk of every Control Plane. The receipt of **Delivery** names each Control Plane and when nothing was left on it. What a syslog server already has stays there.

A Control Plane that is switched off during the deletion can still hold the result of a Keystone scan that waited for the database. It removes the file when it starts again.

## Read the result

| The sheet shows | Meaning | What to do |
| --- | --- | --- |
| **Complete** | Every part purged its data. Each receipt shows what was removed. | Nothing. |
| **Outstanding** | Purges are still running. An Indexer begins one hour after the order. One that is away keeps the deletion open until it is back. | Select **Check again** later. Start an Indexer that is off. |
| **Incomplete** | Some items failed. | Select **Resume deletion**. It skips what is already deleted and retries the rest. |
| **Incomplete**, and records are still on the disk of a Control Plane | That Control Plane does not run, so it could not remove them. | Start it, then select **Resume deletion**. When it is gone for good, remove it under **Administration**, **Control Planes** first. The receipt then names it as left out. |
| **The deletion waits** | Another Control Plane is away. It can have changes for this tenant that would come back later. Nothing was removed. | Bring that Control Plane back, then delete again. When a law or an order demands the deletion now, select **Delete by law** and name it. The audit trail keeps the reason. |
| A refusal that lists blockers | A legal hold or a retention window stopped the deletion. Nothing was removed. | Resolve the blockers, then delete again. |

## Attest that a host was wiped

A tenant's Nodes and Indexers keep data on their own hosts. The receipt lists each host and whether it erased its data. When a host could not erase itself, wipe it yourself and record that you did. This is so for an Indexer that was removed before the deletion, because nobody can send it an order any more:

1. Next to the host, select **Attest wiped**. The sheet **Attest Node host wiped** or **Attest Indexer host wiped** opens.
2. Choose how the host was wiped, for example **Disks securely erased** or **Host reimaged or reinstalled**.
3. Enter when it was wiped, and the reason and where the evidence is kept.
4. Confirm that the record is accurate, then select **Record attestation**.

The deletion runs again and the host shows as **Attested**.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **This page belongs to Platform administration** | You opened **Tenants** from inside a tenant. | Choose **Platform administration** in the scope menu. |
| **Delete tenant** is greyed out | The tenant list could not reload, or another step must come first. Point at the button to read why. | Reload the page, then try again. |
| **The tenant cannot be brought back** | It is in use already, or its deletion has begun. | Open the tenant again to see its state. |
| **Verify your identity** | The deployment asks for a fresh proof before a deletion. | Confirm with your passkey or authenticator app, then delete again. |

## Next steps

- [Tenants and scopes](../concepts/realms-and-scopes.md)
- [Review the audit trail](../administration/review-the-audit-trail.md)
- [Manage a Node](../infrastructure/manage-a-node.md)

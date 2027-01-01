---
description: "Review and revoke the enrollment tokens that bring in Nodes and Indexers, and generate the uninstall tokens that Tamper Protection asks for before software is removed from a host."
tags: [Platform, Infrastructure, Enrollment, Tamper Protection]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Manage enrollment and uninstall tokens

An enrollment token enrolls hosts. Add Node creates a one-time token for one host or, with **Many hosts**, one token for a set number of Nodes. Add Indexer creates a one-time token. An uninstall token lets someone remove the software from a host when Tamper Protection is on. Both have their own tab on **Infrastructure**, **Nodes** for Nodes and on **Infrastructure**, **Indexers** for Indexers.

## Review enrollment tokens

<figure><picture><source srcset="../.gitbook/assets/platform-ops-install-tokens-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-install-tokens.webp" alt="The Enrollment Tokens tab listing the enrollment tokens of Nodes with their roles, uses, status and expiry, and the Revoke button of the active token"></picture><figcaption><p>Enrollment Tokens</p></figcaption></figure>

Open **Infrastructure**, **Nodes** and select the **Enrollment Tokens** tab. It lists every enrollment token of the tenant with its name, roles and **Expires** time. Tokens are created only by Add Node and Add Indexer, so the tab has an **Add Node** button and no other way to make one.

1. **Status**: the filter that keeps tokens in the states you pick: **Active**, **Used**, **Revoked** or **Expired**.
2. **Uses**: how many hosts the token admitted, out of how many it allows. A one-host token allows one use and lasts one hour. A **Many hosts** token allows the count and lasts the lifetime chosen in Add Node.
3. **Status**: **Active** until every use is taken (**Used**), the token is revoked, or it expires.
4. **Revoke**: stops an active token at once. Confirm with **Revoke token**.

A revoked token can no longer enroll a host. Nodes already enrolled with it keep their identities, and the enrollment history stays. Revoke a **Many hosts** token as soon as its rollout is done: closing Add Node does not end it. See [Deploy Nodes at scale](deploy-nodes-at-scale.md). On the Indexers tab, **Delete** removes a token that was never used.

## Review uninstall tokens

<figure><picture><source srcset="../.gitbook/assets/platform-ops-uninstall-tokens-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-uninstall-tokens.webp" alt="The Uninstall Tokens tab listing uninstall tokens by prefix, the Node each one is for, status, expiry and creation time"></picture><figcaption><p>Uninstall Tokens</p></figcaption></figure>

Select the **Uninstall Tokens** tab. It lists every uninstall token by the first characters of the token only, with its expiry and creation time.

1. **Generate token**: creates a token for one Node or for any Node, for 1 to 90 days. See [Generate an uninstall token](#generate-an-uninstall-token).
2. **Node**: the Node the token is for, or any Node of the tenant.
3. **Status**: **Active**, **Used**, **Revoked** or **Expired**.
4. **Revoke**: stops the token at once. To revoke several, select them and use the bulk action; tokens that are not active are skipped.

## Generate an uninstall token

1. On **Uninstall Tokens**, select **Generate token**.
2. Under **Node** or **Indexer**, choose what the token removes. **Any Node** or **Any Indexer** removes one of this tenant, whichever uses the token first.
3. Under **Can be used for**, choose from 1 to 90 days. Then select **Generate token**.
4. **Uninstall token generated** shows the token once. Copy it now.
5. For an Indexer, choose the **Component**: the Atlas Indexer or the Forecast Indexer.
6. Under **Installed with**, choose the package of the host, such as **MSI installer** or **DEB package**. The dialog shows the command for it.
7. Run the command on the host, in PowerShell as Administrator on Windows or in a root shell on Linux. It asks for the token, so the token is never a part of the command.
8. Select **Done**.

A token works once. A token for one Node or Indexer removes no other one, and no token works in another tenant. A token that was refused for this reason is not used up.

Settings, keys and data stay on the host until you erase them. See [Remove software from a host](remove-software.md).

{% hint style="info" %}
An uninstall token is needed only when the policy of the host asks for one. In a Node Policy this is **Require an uninstall token to remove assigned Nodes** under **Tamper Protection**, and in an Indexer Policy **Uninstall an Indexer only with an uninstall token** under **Protection**. An Indexer also takes one when you released a legal hold and it could not hear it. While the hold counts, no token removes it. See [Create and publish a Node Policy](publish-a-node-policy.md#edit-and-save-a-draft).
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| Revoke an enrollment token of Nodes, or generate and revoke Node uninstall tokens | `nodes:manage` |
| The same on the Indexer tabs | `indexers:enroll` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The removal on the host is refused | Tamper Protection is on and the token is missing, expired, revoked, used up or for another Node or tenant. | Generate a new token and run the command again. Nothing was removed. |
| **Uninstall** in the list of installed apps, `apt` or `dnf` asks for a token | These ways cannot ask for a token themselves. | Use the command that the Console shows for the package. See [Give the uninstall token](remove-software.md#give-the-uninstall-token). |
| **Generate token** cannot be selected | You lack the permission to manage Nodes. The tooltip says so. | Ask an administrator. |
| A token you need was revoked | Revoking cannot be undone. | Start a new Add Node or Add Indexer for a new enrollment token, or generate a new uninstall token. |

## Next steps

- [Enroll a Node](enroll-a-node.md)
- [Deploy Nodes at scale](deploy-nodes-at-scale.md)
- [Manage a Node](manage-a-node.md)
- [Remove software from a host](remove-software.md)
- [How enrollment works](../concepts/how-enrollment-works.md)

---
description: "Create a tenant in Platform administration, choose its slug and starting status, and find it in the scope menu."
tags: [Platform, Tenants]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Create a tenant

A tenant holds one organization's people, hosts and data apart from every other tenant. Platform administrators create tenants in **Platform administration**, on the **Tenants** page.

## Before you begin

- The **Platform administrator** role. See [Tenants and scopes](../concepts/realms-and-scopes.md).
- **Platform administration** chosen in the scope menu. See [Switch tenant or platform scope](switch-scope.md).

## Open the Tenants page

<figure><picture><source srcset="../.gitbook/assets/platform-access-tenants-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-tenants.webp" alt="The Tenants list in Platform administration with search, Create tenant and each tenant with its slug and status"></picture><figcaption><p>Tenants</p></figcaption></figure>

Open the navigation menu and select **Tenants** under **Identity & Access**.

1. **Platform administration** in the scope button confirms that you are working on the deployment. Inside a tenant, the page says **This page belongs to Platform administration** instead.
2. **Search tenants** finds a tenant by name, slug or status.
3. **Create tenant** opens the sheet that creates one.
4. **Status** shows whether people of the tenant can sign in: **Active**, **Suspended** or **Archived**.

Select a tenant to open its sheet with its name, slug, status, the tenant it stands below and the technologies it may use.

## Create the tenant

<figure><picture><source srcset="../.gitbook/assets/platform-access-create-tenant-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-create-tenant.webp" alt="The Create tenant sheet with the tenant name, its slug and its starting status"></picture><figcaption><p>Create a tenant</p></figcaption></figure>

1. **Name** is how the tenant appears in the scope menu and across the Console, up to 160 characters.
2. **Slug** is a short unique name made of lowercase letters, numbers and dashes, for example `research-division`. It cannot be changed later.
3. **Status** is **Active** to let its people sign in at once, or **Suspended** to prepare the tenant first.
4. **Parent tenant** puts it below another one, for example a division below its company. People whose role holds for the tenants below theirs reach it. **None** keeps it by itself.
5. **Create tenant** creates it. A banner confirms it, and the list shows the new tenant.

A new tenant has no users and no hosts yet. Choose it in the scope menu, then add its users and identity providers. See [Add a user](../identity/add-a-user.md) and [Configure OIDC single sign-on](../identity/configure-oidc.md).

## Change, suspend or reopen a tenant

Select the tenant in the list, then **Edit** in its sheet.

1. **Name** can be changed at any time.
2. **Status** set to **Suspended** ends the access of everybody of the tenant with their next request. Their data stays. The Console asks you to verify yourself again when that is switched on.
3. **Status** set to **Active** opens the tenant again. Only an administrator of the platform can do this, because nobody can enter a suspended tenant.

You cannot suspend the tenant that your own account belongs to.

## Choose the technologies of a tenant

A new tenant may use every technology of the deployment. To change that, select the tenant, then **More actions**, **Choose technologies**. Take away the ones that its people must not see, then select **Save changes**. What a technology has stored for the tenant stays, and is there again when you allow the technology again.

While every technology is allowed, one that you install later is allowed too. As soon as you take one away, a technology that is installed later has to be allowed here first.

## Put a tenant below another one

Select the tenant, then **More actions**, **Change parent tenant**. Choose the new parent, or **None**, then select **Save changes**. The tenants below it move with it. People whose role holds for the tenants below theirs reach the tenant from its new place, and those of its former place no longer do.

## Hand out the records of a tenant

Select the tenant, then **More actions**, **Export records**. The browser saves a file with the users, groups, roles, sessions and the audit trail of the tenant, for the organization that they belong to. The export is recorded in the audit trail of the tenant.

{% hint style="info" %}
To retire a tenant, offboard it. It lies in the bin for 30 days, and until then you can bring it back whole. A tenant is never archived by changing its status. See [Offboard and delete a tenant](offboard-a-tenant.md).
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Enter a name and a lowercase, dash-separated slug of up to 160 characters each.** | The name or the slug is missing, too long, or the slug has other characters. | Use only lowercase letters, numbers and single dashes in the slug. |
| A message that the slug is already taken | Another tenant already uses this slug. | Choose a different slug. |
| **A tenant cannot be below itself or below a tenant that is below it. Choose another one.** | The parent you chose stands below this tenant. | Choose another parent. |
| **Export records** is greyed out | The file holds people and the audit trail. Point at the entry to read which permission is missing. | Ask an administrator for `users:read` and `audit:read`. |
| **This page belongs to Platform administration** | You are inside a tenant. | Choose **Platform administration** in the scope menu. |

## Next steps

- [Switch tenant or platform scope](switch-scope.md)
- [Add a user](../identity/add-a-user.md)
- [Offboard and delete a tenant](offboard-a-tenant.md)

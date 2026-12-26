---
description: "Add an OpenID Connect provider for single sign-on, decide who may sign in and what they get, test it, and change or remove it."
tags: [Platform, Identity, OIDC, SSO]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Configure OIDC single sign-on

An OIDC provider lets people sign in with their company account. The Console can create their account the first time they sign in, and give roles from the groups the provider sends.

You add the provider here, register the address it shows at your identity provider, test it, and enable it. People then sign in at the provider's own address, or with a button on the sign-in page when you show the provider there.

| You want to | Read |
| --- | --- |
| See your providers | [Find your OIDC providers](#find-your-oidc-providers) |
| Connect a provider | [Add the provider](#add-the-provider) |
| Decide who may sign in and what they get | [Set accounts and roles](#set-accounts-and-roles) |
| Check that it works, or change it | [Test and change the provider](#test-and-change-the-provider) |

## Before you begin

- A License that includes enterprise authentication. See [Licensing states](../concepts/licensing-states.md).
- The right to register an application at your identity provider. It asks for the redirect URI, which the Console shows, and gives you a client ID and a client secret.

## Who can do what

| Action | Permission |
| --- | --- |
| View OIDC providers | `integrations:oidc:read` |
| Add, change, test or remove an OIDC provider | `integrations:oidc:manage` |

## Find your OIDC providers

<figure><picture><source srcset="../.gitbook/assets/platform-access-oidc-providers-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-oidc-providers.webp" alt="The OIDC section of Identity Providers with search, Add OIDC provider, and each provider with its issuer and status"></picture><figcaption><p>OIDC providers</p></figcaption></figure>

In the navigation menu, under **Identity & Access**, select **Identity Providers**.

1. **OIDC** lists the providers people sign in with over OpenID Connect. **SAML**, **LDAP** and **SCIM** sit below it.
2. **Search providers** finds a provider by name or issuer.
3. **Add OIDC provider** connects a new provider.
4. **Status** is **enabled** when people can sign in with the provider.

## Add the provider

<figure><picture><source srcset="../.gitbook/assets/platform-access-add-oidc-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-add-oidc.webp" alt="The Add OIDC provider sheet with the redirect URI and the sign-in address to copy, provider name, issuer URL, client ID, client secret and the Enabled, Show on the sign-in page and Default provider switches"></picture><figcaption><p>Add an OIDC provider</p></figcaption></figure>

Select **Add OIDC provider**. Under **Addresses**, copy the **Redirect URI** and register an application with it at your identity provider. Keep the sheet open until you save it: the next one shows a new address.

1. **Provider name** is the name on the sign-in button, after **Continue with**.
2. **Issuer URL** is the address of your identity provider that issues identities.
3. **Client ID** is the ID of the application you registered there.
4. **Client secret** is the secret of that application. Store it with **Create new secret**, or choose it from the secrets the Console keeps. See [Store and rotate secrets](../administration/manage-secrets.md).
5. **Enabled** lets people sign in with the provider. It is off by default, so you can finish the setup first.
6. **Show on the sign-in page** gives the provider a button there. It is off by default, because anyone who opens that page can read the names on it. Leave it off when several tenants or customers use this deployment.
7. **Default provider** offers this provider first. It must be enabled.

Under **Connection**, the addresses come from the provider's discovery document when you leave them empty. **Scopes (separated by spaces)** starts with the usual scopes.

## Set accounts and roles

<figure><picture><source srcset="../.gitbook/assets/platform-access-add-oidc-accounts-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-add-oidc-accounts.webp" alt="The Security and accounts part of the Add OIDC provider sheet with allowed email domains, the default role and the account switches"></picture><figcaption><p>Who may sign in, and what they get</p></figcaption></figure>

Lower in the sheet:

1. **Allowed email domains** limits sign-in to people whose email is in these domains. Leave it empty to allow any domain.
2. **Default role** is the role everyone who signs in through the provider gets. **No default role** gives none.
3. **Create accounts on first sign-in** creates the account the first time a person signs in. Off, only people who already have an account may sign in.
4. **Require a verified email** refuses people whose provider has not verified their email. When **Claim mappings** takes the field `email` from another claim, add a mapping for the field `email_verified` too, with the claim that speaks of that address.

People who already have an account with a password keep it when you move them to the provider. See [Move people to single sign-on](move-people-to-single-sign-on.md).

**Enforce PKCE** and **Validate the nonce** protect the sign-in exchange: keep both on. **Claim mappings** decides which value from the provider fills each part of an account.

**Group roles** gives a role to the members of a provider group: select **Add mapping**, enter the exact **External group** name and choose the **Role**. With no mapping, people get the default role alone. Select **Create provider** at the bottom of the sheet.

## Test and change the provider

<figure><picture><source srcset="../.gitbook/assets/platform-access-oidc-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-oidc-sheet.webp" alt="An OIDC provider sheet with its state, last test and default provider, Edit configuration, and the More actions menu open on Test discovery"></picture><figcaption><p>An OIDC provider</p></figcaption></figure>

Select the provider in the list.

1. **Last test** shows the result of the latest test.
2. **Default provider** says whether the sign-in page offers this provider first.
3. **Edit configuration** opens the settings. For a disabled provider, this button is **Enable**.
4. **Test discovery** and **Test JWKS**, under **More actions**, check that the Console can read the provider's discovery document and signing keys.
5. **Remove provider** stops single sign-on through this provider and signs its people out. Their accounts and sign-in history are kept.

The sheet also shows the **Redirect URI** again. **Sign-in address** opens the sign-in with this provider directly. Copy it and give it to your people when the sign-in page does not show the provider.

**More actions** also holds **Set default** and **Disable**. Saving a change that the sign-in depends on, such as the client secret, a mapping or an allowed domain, signs out everyone who signed in through the provider. A new name, **Show on the sign-in page** and **Default provider** sign nobody out. Once accounts exist, the issuer and client ID cannot change: add a new provider for a different identity source.

{% hint style="success" %}
To check the whole flow, open the **Sign-in address** of the provider in a private window. Signing in there opens the Console.
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **This feature is not in your license** | The License does not include enterprise authentication. | Add it to your License. See [Licensing states](../concepts/licensing-states.md). |
| **The identity provider changed or the edit has no saved revision. Reload the provider before applying configuration changes.** | Someone else saved the provider first. | Select **More actions**, then **Reload configuration**, and make your change again. |
| **Confirm your identity with multi-factor authentication to complete this action.** | Changing a provider needs a fresh check that it is you. | Verify your identity, then save again. |
| **Single sign-on was not completed** | The person stopped at the provider, took longer than 10 minutes or came back in another browser, or the account here is turned off. | Start the sign-in again. If it fails again, check the account under **Users**. |
| **The sign-in provider did not confirm the sign-in** | The client secret is wrong, or the Control Plane cannot reach the provider. | Check **Client ID** and **Client secret**, and that the **Redirect URI** in the sheet of the provider is the one registered there. |
| **You have no account for this way to sign in** | Another account has the person's email address, or **Create accounts on first sign-in** is off. | [Move the account](move-people-to-single-sign-on.md) to this provider, or turn the switch on. |
| **You have no role here** | No group of the person gives a role, and the provider has no **Default role**. | Add a mapping under **Group roles**, or choose a **Default role**. |
| **Last test** shows a failure | The Console cannot reach the issuer, or its keys. | Check the **Issuer URL** and that the Control Plane can reach it. |
| **Add OIDC provider** is greyed out | You lack the permission to manage OIDC providers. Point at the button to read why. | Ask an administrator. |

## Next steps

- [Move people to single sign-on](move-people-to-single-sign-on.md)
- [Configure SAML sign-in](configure-saml.md)
- [Provision users with SCIM](provision-with-scim.md)
- [Set the tenant Security Policy](../administration/set-the-security-policy.md)

---
description: "Let accounts with a password change over to an OIDC, SAML or LDAP provider and keep their roles and content, take the move back, and give a password again."
tags: [Platform, Identity, SSO, Users]
publishedAt: "2026-12-24"
updatedAt: "2026-12-24"
---

# Move people to single sign-on

A person has one account in a tenant. When you connect an identity provider, the people who already sign in with a password keep that account: you choose the provider for them, and their next sign-in through it takes the account over. Roles, groups, dashboards, cases, saved searches and API keys stay with the account.

Nothing is linked by itself. A person whom you did not choose is refused at the provider while an account with a password has their email address.

| You want to | Read |
| --- | --- |
| Let people change over | [Choose the people and the provider](#choose-the-people-and-the-provider) |
| Know what the sign-in changes | [What happens at the next sign-in](#what-happens-at-the-next-sign-in) |
| See who still waits, or stop it | [Follow the move or take it back](#follow-the-move-or-take-it-back) |
| Let somebody in with a password again | [Give a password again](#give-a-password-again) |

## Before you begin

- An enabled provider of the tenant. See [Configure OIDC single sign-on](configure-oidc.md), [Configure SAML sign-in](configure-saml.md) or [Connect an LDAP directory](connect-ldap.md).
- The email address of each account is the one that the provider sends. Upper and lower case make no difference.
- An OIDC provider says that the address is verified. When **Claim mappings** takes the field `email` from another claim, add a mapping for the field `email_verified` too, with the claim that speaks of that address.
- At least one Platform administrator who keeps a password, for the day when the provider does not work.

{% hint style="warning" %}
Move people to a directory only if they cannot change their own email address in it. Who can write another address there could take over an account that waits for the move.
{% endhint %}

## Who can do what

| Action | Permission |
| --- | --- |
| Move people, take the move back, or give a password again | `users:update` |

You can do this only for people whose rights you hold yourself.

## Choose the people and the provider

1. In the navigation menu, under **Identity & Access**, select **Users**. Tick the people and select **Move to single sign-on**. For one person, open the user instead and find it under **Security**.
2. Choose the **Provider**.
3. Select **Move**.

Nothing changes for the people yet, and their password still works. Tell them the **Sign-in address** of the provider, or show the provider on the sign-in page.

When no other Platform administrator would keep a password, the Console asks you to confirm. Without one, only the [emergency password](../account/reset-a-forgotten-password.md#when-no-administrator-can-sign-in) on the host of the Control Plane opens the platform when the provider does not work.

## What happens at the next sign-in

The next sign-in through this provider, with the email address of the account, takes the account over:

- The password, open reset links and all other sessions of the account end. The person signs in through the provider from now on.
- Roles, groups, content and API keys stay. The provider adds its **Default role** and the roles of its groups.
- Passkeys, the authenticator app and recovery codes stay, and the second step is asked for as before. A passkey also opens the account without the provider, until the Security Policy turns sign-in with a password off.

When the provider refuses the person, for example because no group gives a role, nothing changes and the password still works. A synchronization of a directory takes no account over. Leave **When identity data conflicts** on **Skip conflicting records** until everybody has changed over.

## Follow the move or take it back

In **Users**, **waits for** and the name of the provider marks each person who has not signed in through it yet. The filter **Single sign-on** lists only them.

To take the move back, tick the people and select **Take the move back**, or use the same button on the page of the user. They keep their password. Removing the provider takes the move back for everybody who waits for it. A provider that is only disabled moves nobody until you enable it again.

## Give a password again

When a provider is broken or removed, open the person in **Users** and select **Give a password again** under **Security**. Confirm with **Generate password** and pass the temporary password on. The account leaves the provider and signs in with a password. It keeps its roles, also those that the provider gave: look through them under **Access**.

The provider refuses this person from now on, until you move the account again. Take the person out of a directory that synchronizes, or leave **When identity data conflicts** on **Skip conflicting records**.

When no administrator can sign in, use the command on the host. See [When no administrator can sign in](../account/reset-a-forgotten-password.md#when-no-administrator-can-sign-in).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **You have no account for this way to sign in** | At the provider: an account with a password has the person's email address and does not wait for this provider, or the provider did not prove the address. | [Choose the person and this provider](#choose-the-people-and-the-provider). For OIDC, check that the provider says that the address is verified. |
| **Another account has this email address** | The same, for a SAML provider. | [Choose the person and this provider](#choose-the-people-and-the-provider). |
| **No platform administrator with a password would be left** | Everybody who administers the platform would sign in through a provider. | Leave one Platform administrator out, or confirm the move. |
| **"maria" has no password here, so there is nothing to move.** | The person signs in through a provider or SCIM already. | Leave the person out. To change the provider, give a password first, then move the account. |
| **"maria" is a temporary account and keeps its password until it ends.** | A temporary account cannot move. | Leave it out. |
| No provider to choose | No provider of this tenant is enabled. A provider for the whole platform cannot take an account over. | Enable a provider in the tenant. |
| **The Security Policy of this tenant does not allow the sign-in with a password. Allow it first.** | You give a password again, but nobody could use it. | Allow it in the Security Policy. See [Set the tenant Security Policy](../administration/set-the-security-policy.md). |

## Next steps

- [Manage a user account](manage-a-user.md)
- [Set the tenant Security Policy](../administration/set-the-security-policy.md)
- [Review the audit trail](../administration/review-the-audit-trail.md)

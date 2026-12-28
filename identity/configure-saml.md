---
description: "Let people sign in through a SAML identity provider: what it has to send, how to set up Entra ID, Okta, Google Workspace, AD FS, Keycloak and Ping, and what a refusal means."
tags: [Platform, Identity, SAML, SSO]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Configure SAML sign-in

A SAML provider lets people sign in through an identity provider that speaks SAML 2.0. You give your identity provider the addresses the Console shows, then give the Console the metadata it publishes, as a file or as pasted text. People sign in at the provider's own address, or with a button on the sign-in page when you show the provider there.

| You want to | Read |
| --- | --- |
| Set up your identity provider | [Set up the identity provider](#set-up-the-identity-provider) |
| Connect it | [Add the provider](#add-the-provider) |
| Send signed requests | [Sign the requests](#sign-the-requests) |
| Replace its certificate, change or remove it | [Change or remove the provider](#change-or-remove-the-provider) |
| Find out why a sign-in was refused | [If something goes wrong](#if-something-goes-wrong) |

## Before you begin

- A License that includes enterprise authentication. See [Licensing states](../concepts/licensing-states.md).
- The metadata file of your identity provider, an XML document with its endpoints and signing certificates.
- People open the Console with HTTPS. A browser sends the cookie that protects a SAML sign-in over nothing else.

## Who can do what

| Action | Permission |
| --- | --- |
| View SAML providers | `saml:read` |
| Add, enable, change or delete a SAML provider | `saml:manage` |

## Find your SAML providers

<figure><picture><source srcset="../.gitbook/assets/platform-access-saml-providers-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-saml-providers.webp" alt="The SAML section of Identity Providers with each provider, its status, its default role, its addresses and the row actions"></picture><figcaption><p>SAML providers</p></figcaption></figure>

In the navigation menu, under **Identity & Access**, select **Identity Providers**, then **SAML**.

1. **Add SAML provider** registers a new identity provider.
2. **Default role** is the role everyone who signs in through the provider gets. **No role granted** gives none.
3. **Addresses** shows the addresses of the provider, each with a button that copies it. **ACS** is where the identity provider sends people back after sign-in, **Metadata** is where it reads the Console's own settings, and **Sign-in** is the address that opens the sign-in with this provider.
4. **The row actions** open when you select a provider's row: enable or disable the provider, edit its configuration, or delete it.

## Set up the identity provider

The Console accepts an answer only when it can check every part of it. Your identity provider has to send this:

| Setting | Value |
| --- | --- |
| Reply address, also called ACS | The **ACS** address of the provider in the Console. |
| Audience, also called entity ID | The **SP entity ID** of the provider in the Console. |
| Name ID | The email address of the person. It becomes the name of the account. Upper and lower case are the same. |
| Signature | On the assertion, on the response, or on both. RSA with SHA-256, SHA-384 or SHA-512, or ECDSA with P-256 and SHA-256 or P-384 and SHA-384. SHA-1 is refused. |
| Signing certificate | An RSA key from 2048 bits, or a P-256 or P-384 key. |
| Encryption of assertions | Off. The answer already travels over HTTPS. |

A sign-in always begins at the Console: on its sign-in page, or at the **Sign-in** address of the provider. An answer that nobody asked for is refused, so a tile in the portal of your identity provider has to open the **Sign-in** address.

These providers need a setting that is not their default:

| Provider | What to set |
| --- | --- |
| Microsoft Entra ID | Under **Attributes & Claims**, set the **Unique User Identifier (Name ID)** to the format **Email address** and to the attribute with the person's email address, such as `user.mail`. Leave token encryption off. |
| Okta | Set **Name ID format** to **EmailAddress** and **Application username** to **Email**. Leave the assertion unencrypted. |
| Google Workspace | Set **Name ID format** to **EMAIL** and **Name ID** to the primary email. The metadata name the day they end: save new ones before it. |
| AD FS | Add two claim rules: one that sends the email address of Active Directory as **E-Mail Address**, and one that turns it into the **Name ID** with the format **Email**. Without them AD FS sends no Name ID. Set the secure hash algorithm to SHA-256 and no encryption certificate. |
| Keycloak | Set **Name ID format** to **email** and turn off **Encrypt assertions**. The metadata of Keycloak always ask for signed requests, so [set a signing key](#sign-the-requests). |
| PingFederate, PingOne | Set the subject to the email address with the format `emailAddress`, the signing algorithm to RSA with SHA-256, and no encryption. |

## Add the provider

<figure><picture><source srcset="../.gitbook/assets/platform-access-add-saml-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-add-saml.webp" alt="The Add SAML provider sheet with the ACS and sign-in addresses to copy, provider name, service provider entity ID and the identity provider metadata XML"></picture><figcaption><p>Add a SAML provider</p></figcaption></figure>

Select **Add SAML provider**. Under **Addresses**, copy **ACS** and enter it in the application settings of your identity provider. Keep the sheet open until you save it: the next one shows a new address.

1. **Provider name** is how people see the provider.
2. **SP entity ID** is the name your identity provider knows the Console by. Use the same value in both places.
3. **IdP metadata XML** takes the metadata your identity provider publishes. Paste the whole document, or select **Choose a file** below the field to read it from the XML file on your computer. The line beside the button then names the file.

Choose a **Default role** if everyone who signs in should get one.

**Show on the sign-in page** gives the provider a button there, **Continue with** and its name. It is off by default, because anyone who opens that page can read the names on it. Leave it off when several tenants or customers use this deployment, and give people the **Sign-in** address instead.

Select **Add provider**. The new provider appears in the list with its addresses and is enabled at once. An identity provider that reads the settings of the Console itself takes the **Metadata** address there.

The first sign-in of a person creates their account. An email address that another account already has is refused, unless you [move that account](move-people-to-single-sign-on.md) to the provider.

To keep a person out, disable their account or take them out of the application at your identity provider. Deleting the account is not enough: their next sign-in creates a new one.

{% hint style="success" %}
To check the whole flow, open the **Sign-in** address of the provider in a private window. Signing in there opens the Console.
{% endhint %}

## Sign the requests

Some identity providers accept only signed requests. When their metadata say so, the Console asks for a **Signing key** before it saves the provider. Make a key and its certificate in one file:

```bash
openssl req -x509 -newkey rsa:3072 -nodes -sha256 -days 1095 \
  -subj "/CN=PolarStrike" -keyout saml.pem -out saml-certificate.pem
cat saml-certificate.pem >> saml.pem
```

In the field **Signing key**, select **Create new secret** and paste the whole content of `saml.pem`. Then delete both files. The **Metadata** address of the provider now shows the certificate: give it to your identity provider.

To replace the key, give the new certificate to the identity provider first. Then choose a secret with the new key in **Edit configuration**.

## Change or remove the provider

- **Edit configuration**, in the row actions, changes the **Default role**, **Show on the sign-in page** or the **Signing key**, or replaces the metadata with **Replacement IdP metadata XML**. Paste the new document there, or select **Choose a file** below it. Leave the metadata empty to keep the current one. Select **Save configuration**. Changing the metadata or the role signs out the people who signed in through the provider.
- **A new certificate** of the identity provider needs its new metadata. Metadata may hold the old and the new certificate at the same time, and both count. Save them before the provider changes over, and nobody is stopped.
- **Enable** and **Disable** turn sign-in through the provider on and off.
- **Delete** stops sign-in through the provider at once. Confirm with **Delete**.

## If something goes wrong

Every sign-in through the provider is in the audit trail as **Signed in**. A refused one has the exact reason, such as an audience that does not fit. The person sees only what they can do. See [Review the audit trail](../administration/review-the-audit-trail.md).

| You see | Why | What to do |
| --- | --- | --- |
| **PolarStrike did not accept the answer of the identity provider** | A setting of the identity provider does not fit, or the signature is not one of the saved metadata. | Read the reason in the audit trail and compare it with [Set up the identity provider](#set-up-the-identity-provider). |
| **Single sign-on did not complete** | The sign-in took longer than 15 minutes, began at the identity provider, or ended in another browser. | Start again from the sign-in page of the Console or from the **Sign-in** address. |
| **This sign-in was already used** | The browser sent the same answer twice. | Start again from the sign-in page of the Console or from the **Sign-in** address. |
| **The sign-in provider did not send your email address** | The Name ID is missing or is not an email address. | Set the Name ID as described in [Set up the identity provider](#set-up-the-identity-provider). |
| **The sign-in provider refused the sign-in** | The person cancelled, or is not assigned to the application at the identity provider. | Assign the person there. |
| **The metadata of the identity provider cannot be used** | They are incomplete, have ended, or hold a key that is too weak. | Download the current metadata from the identity provider and give them unchanged, with **Choose a file** or as pasted text. |
| A file name followed by "is not a .xml file." or "is not a text file." below the metadata | The chosen file is not the XML document of the identity provider. | Choose the metadata file that the identity provider gave you. |
| **This way to sign in is turned off** | The Security Policy of the tenant does not allow SAML. | Turn on **SAML** under **Sign-in methods**. See [Set the tenant Security Policy](../administration/set-the-security-policy.md). |
| **The signing key for SAML cannot be used** | The metadata ask for signed requests and no key is set, or the secret does not hold an RSA key and its certificate. | [Set a signing key](#sign-the-requests). |
| **This feature is not in your license** | The License does not include enterprise authentication. | Add it to your License. See [Licensing states](../concepts/licensing-states.md). |
| **The default role is not available in this tenant. Choose an existing role id or name.** | The role you chose no longer exists in this tenant. | Choose another role. |
| **This SAML provider changed after you loaded it. Reload and review its current configuration before saving.** | Someone else saved the provider first. | Close the sheet, open it again and make your change. |
| **Another account has this email address** | An account with a password, or one of another provider, uses the address already. | [Move the account](move-people-to-single-sign-on.md) to this provider. An account of another provider needs a password first. |
| **Your single sign-on account cannot be used** | The account is disabled, or the directory that manages it has withdrawn it. | Enable the account. See [Manage a user account](manage-a-user.md). |

## Next steps

- [Move people to single sign-on](move-people-to-single-sign-on.md)
- [Configure OIDC single sign-on](configure-oidc.md)
- [Provision users with SCIM](provision-with-scim.md)
- [Assign a role](assign-a-role.md)

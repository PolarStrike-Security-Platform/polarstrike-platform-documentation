---
description: "Store the encrypted secrets that integrations, identity providers and components use, see who uses each one, rotate or revoke them, and see how they are protected."
tags: [Platform, Administration, Secrets]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Store and rotate secrets

**Administration**, **Secrets** holds the encrypted secrets of a tenant: passwords, API keys, files and certificates that integrations, identity providers and components use. A form never holds a secret itself, only a reference to one stored here. A stored value is never shown again.

| You want to | Read |
| --- | --- |
| See the tenant's secrets | [Find a secret](#find-a-secret) |
| Store a new secret | [Add a secret](#add-a-secret) |
| See what a secret is and who uses it | [Open a secret](#open-a-secret) |
| Change its name, its expiry or the reminder to rotate it | [Edit a secret](#edit-a-secret) |
| Replace a value, or stop a secret from working | [Rotate or revoke a secret](#rotate-or-revoke-a-secret) |
| Know which technology can open a secret | [Which technology may use a secret](#which-technology-may-use-a-secret) |
| See how secrets are protected | [Read the cryptography](#read-the-cryptography) |

## Before you begin

- The tenant selected in the scope menu. See [Tenants and scopes](../concepts/realms-and-scopes.md).

## Find a secret

<figure><picture><source srcset="../.gitbook/assets/platform-ops-secrets-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-secrets.webp" alt="The Secrets page listing the secrets of the tenant with their kind, status, expiry, last rotation and creation time, and the Cryptography button"></picture><figcaption><p>Secrets</p></figcaption></figure>

Each row shows the secret's **Name**, **Kind**, **Status**, when it **Expires**, when it was **Rotated** and **Created**.

1. **Status**: keeps the secrets that are **Active**, **Expired** or **Revoked**.
2. **Kind**: keeps one kind of secret.
3. **Add secret**: stores a new secret. See [Add a secret](#add-a-secret).

**Cryptography**, above the filters, shows how secrets are protected. See [Read the cryptography](#read-the-cryptography).

A secret with **From the platform** belongs to the deployment, and Platform administration lets your tenant use it. One with **Kept by** and the name of a technology was made by this technology, for example the key of a certificate that Keystone renewed. The technology replaces it itself, so nobody else can change it.

## Open a secret

Select a row. The sheet shows what is kept beside the value, such as the username, the file name or the public key, when the secret expires, when it was last rotated, and the reminder to rotate it. The value itself is never shown.

**Where it is used** lists the technologies that somebody chose the secret for, and when each one last opened it. **Integrations and language models** stands for the connections that every technology uses. Settings of the Control Plane itself, such as mail accounts and sign-in providers, are not in this list.

**More actions** holds **Edit**, **Rotate** and **Revoke**.

## Add a secret

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-secret-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-secret.webp" alt="The Add secret sheet with API key chosen as the kind, the name, the key, the optional identifier hint and expiry, and the Save secret button"></picture><figcaption><p>Add a secret</p></figcaption></figure>

1. **Name**: a name others recognize, for example `siem-hec-token`.
2. **Kind**: **Username and password**, **API key**, **Secret text**, **Secret file**, **SSH private key** or **Certificate**. The fields below follow the kind.
3. **API key**: the secret itself, under **Material**. Each kind names it in its own words: **Password**, **Secret value**, **File**, **Private key** or **Private key (PEM)**. It is encrypted and never shown again. An API key also takes an **Identifier hint (optional)**, such as its prefix, so people can recognize it.
4. **Expires (optional)**: at the end of this day the secret expires and nothing can use it.
5. **Remind to rotate after (days, optional)**: administrators get a reminder when the value is older than this. The secret keeps working.
6. **Save secret**: stores the secret.

Two kinds take their value from a file of your computer:

| Kind | How you give the value |
| --- | --- |
| **Secret file** | Under **File**, select **Choose a file** and choose it, or drop it there. The sheet shows the name and the size of the file, and the button beside them takes it away again. |
| **SSH private key** and **Certificate** | Paste the key or the certificate into its field, or select **Choose a file** below the field to read the text from its file. A file that is no text is not taken. |

Administrators also get a notice 14 days before a secret expires. A secret that expired more than 30 days ago is revoked.

A secret picker in any form also offers **Create new secret**, which opens the same sheet. The sheet keeps an unsaved draft in this page only; leaving or reloading the page clears it.

## Edit a secret

Open the secret and select **More actions**, **Edit**. You change the **Name**, the expiry and the reminder. The value stays, and everything that uses the secret goes on. An empty expiry means that it never expires.

## Rotate or revoke a secret

To replace the value, open the secret, select **More actions**, **Rotate**, enter the **New material**, and select **Rotate secret**. A file, a key or a certificate is given as in [Add a secret](#add-a-secret). Every reference keeps working with the new value. A secret that has expired needs a new expiry with it.

To stop a secret from working, select **More actions**, **Revoke**. The question names the technologies that work with it. After you confirm, they lose it at once, and it cannot be brought back.

{% hint style="warning" %}
Revoking a secret breaks every integration and provider that uses it. Rotate it instead when you only need a new value.
{% endhint %}

## Which technology may use a secret

Atlas, Forecast, Frontier, Keystone and Polaris each open only the secrets that are meant for them:

| Secret | Who opens it |
| --- | --- |
| One you choose in a form of a technology, such as the password of a scan target in Keystone | This technology |
| One you choose for an integration under **Integrations**, or for a language model | Every technology that uses the connection |
| One that a technology stored itself, such as the key of a certificate that Keystone renewed | This technology |
| The password of a mail account, a directory or a sign-in provider | Only the platform, never a technology |

You choose nothing for this: choosing the secret in the form is enough. The audit trail names every technology that opened a secret, once a day for each secret. See [Review the audit trail](review-the-audit-trail.md).

## Read the cryptography

Select **Cryptography**. The sheet shows whether secrets are protected with **Post-quantum** or **Classical only** algorithms, the **Suites in use**, whether FIPS mode is on, the **Certificate authority** that signs the certificates of the components with its end, and the **Key inventory**.

**Rotate wrapping key** and **Rotate attestation key** start using new key material for future operations. The previous key is kept, so existing secrets and certificates stay valid.

In Platform administration, **Secrets** lists the **Platform secrets** owned by the deployment, and the secrets of every tenant. Under **More actions**, **Tenants**, you choose for each platform secret which tenants may use it, also see its details, or also rotate it, and you see which technologies of a tenant work with it and when they last did. **Copy reference** copies how a setting names the secret.

## Who can do what

| You want to | Permission |
| --- | --- |
| See secrets | `secrets:read` |
| Save a connection, a source, a Node Policy or anything else that names a secret | `secrets:read`, and the permission for what you save |
| Add, edit, rotate or revoke a secret | `secrets:manage` |
| Rotate the wrapping or attestation key | `crypto:rotate` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Add secret** is missing | You can read secrets but not manage them. | Ask an administrator. |
| "You cannot save this" | What you save names a secret, and your roles do not let you read secrets. Whoever saves it decides where the secret is sent. | Ask an administrator for `secrets:read`, or let somebody who has it save it. |
| "Changing where the secret is sent needs the View secret metadata permission. Ask an administrator for it." beside an address | The saved entry holds a secret, and your roles do not let you read secrets. Whoever changes the address decides where the secret is sent. | Ask an administrator for `secrets:read`, or let somebody who has it change the address. |
| An integration stopped working after a change | The secret it uses was revoked or expired. | Store a new secret and choose it in the integration. |
| "This secret was not chosen for Keystone.", or another technology | The secret stands in no form of this technology, for example because the entry was copied or changed through the API. | Open the entry in the technology, choose the secret again and save. |
| "Keystone made this secret for itself and keeps it up to date.", or another technology | The technology replaces it itself. | Change it on the page of this technology that uses it. |
| "This secret has expired, so nothing could use the new value." | The secret kept its old expiry. | Choose a new expiry with the new value, or remove the expiry with **Edit**. |
| "This credential kind cannot be rotated with this form." | That kind of secret is replaced, not rotated. | Add a new secret and choose it where the old one was used. |
| "Select a tenant with secret read access." | No tenant is selected, or you cannot read its secrets. | Choose the tenant in the scope menu. |

## Next steps

- [Configure email delivery](configure-smtp.md)
- [Add an integration from the Catalog](add-an-integration.md)
- [Configure OIDC single sign-on](../identity/configure-oidc.md)

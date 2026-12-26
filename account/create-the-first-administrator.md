---
description: "Create the first administrator account on a new deployment with the setup code, in the setup form or with a temporary credential."
tags: [Platform, Onboarding, Account]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Create the first administrator

A new deployment has no accounts. The first time you open the Console, at `https://<name of the host>:8443`, it shows **Set up PolarStrike**: "Create your first administrator account to get started." You either fill in the setup form, or generate a temporary administrator for someone else to finish. Once the first administrator exists, setup closes for good.

## Before you begin

- A Control Plane whose database is ready. Until it is, the page says **Account creation is unavailable until the database is ready.** See [Before you begin](../before-you-begin.md).
- The setup code of ten characters. The installation shows it at its end, and an administrator of the host can show it again. See [Open the Console](../infrastructure/install-the-control-plane.md#open-the-console).
- A password that meets the rules: at least 12 characters, at most 256, an uppercase letter, a lowercase letter, a number and a symbol or space.

## Fill in the setup form

<figure><picture><source srcset="../.gitbook/assets/platform-access-onboarding-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-onboarding.webp" alt="The Set up PolarStrike page with the administrator account fields, the account security fields, Create administrator and Generate temporary administrator"></picture><figcaption><p>Set up PolarStrike</p></figcaption></figure>

Enter the **Setup code** into its ten boxes first. Under them the page shows the command that reads it on the host, for Linux and for Windows. The code proves that you may set up this deployment, and it is gone afterwards.

1. **Organization name (optional)** names your first tenant, up to 120 characters. Leave it empty to keep **Default Tenant**.
2. **Email** is the administrator's email address.
3. **Username** is the name the administrator types to sign in. **Display name** is how the administrator appears to others.
4. **Password** takes the administrator's password. Enter it again in **Confirm password**. The rules below tick off as you type.
5. **Create administrator** creates the account and opens the sign-in page. Sign in with the new account. See [Sign in to the Console](sign-in.md).
6. **Generate temporary administrator** creates a one-time credential instead. See [Use a temporary administrator](#use-a-temporary-administrator).

## Use a temporary administrator

A temporary administrator suits a deployment you set up for someone else: you hand over a credential, and that person chooses the real password.

1. Enter the **Setup code** and select **Generate temporary administrator**.
2. Under **Store this credential now**, copy the **Username** and the **Temporary password**, and note when it **Expires**. The password is shown only this once.
3. Select **Continue to sign in** and sign in with the temporary credential.
4. **Change temporary password** opens. Enter the **Current temporary password**, then a **New password** and **Confirm new password**.
5. Select **Change password and complete onboarding**.

The page says **Onboarding complete**: "The temporary credential is disabled and normal console access is available." Select **Open workspace**.

{% hint style="warning" %}
If the page is opened again after the credential was generated, it says that a temporary administrator already exists and that its password cannot be displayed again. Sign in with the stored credential before it expires.
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **This setup code is not right.** | A character is wrong, or the code is from another installation. | Show the code again on the host with the command on the page. |
| The command on the host shows no code | There is an administrator already, or the file of the code is damaged. | Open the sign-in page. When setup still asks for a code, restart the service of the Control Plane: it writes a new one. |
| **Account creation is unavailable until the database is ready.** | The Control Plane cannot reach its database yet. | Wait for the database to start, then reload the page. |
| **This temporary administrator password has expired. Ask for a new onboarding credential.** | The temporary credential was not used in time. | Ask the person who installed the deployment for a new credential. |
| **This temporary administrator credential cannot be used. Check the password, or ask for a new onboarding credential.** | The temporary password is wrong, or the credential was already used. | Check the password you stored, or ask for a new credential. |
| **Passwords do not match** | **Confirm password** differs from **Password**. | Enter the same password in both fields. |

## Next steps

- [Set up multi-factor authentication](set-up-mfa.md)
- [Configure email delivery](../administration/configure-smtp.md)
- [Getting started](../getting-started.md)

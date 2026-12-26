---
description: "Send emails through your mail server, Amazon SES or Gmail: add a mail account, choose which emails it sends, and test it."
tags: [Platform, Administration, Email]
publishedAt: "2026-11-20"
updatedAt: "2026-12-25"
---

# Configure email delivery

The platform sends invitations, activation links, password resets, sign-in codes, reports and notifications by email. **Administration**, **Email** holds the mail accounts that carry them: a mail server, Amazon SES or Gmail. The emails of every tenant leave through these accounts, so a tenant has nothing to set up. An account sends its emails once it is on and its test succeeded.

| You want to | Read |
| --- | --- |
| See every mail account and what it sends | [Find a mail account](#find-a-mail-account) |
| Send through a mail server | [Add a mail server](#add-a-mail-server) |
| Send through Amazon SES | [Add Amazon SES](#add-amazon-ses) |
| Send through Google Workspace | [Add Gmail](#add-gmail) |
| Make an account usable | [Test an account](#test-an-account) |
| Change or remove an account | [Change or delete an account](#change-or-delete-an-account) |

## Before you begin

- **Email** opens in Platform administration. See [Tenants and scopes](../concepts/realms-and-scopes.md).
- Have the password or key of the account at hand. It is kept in **Secrets** and never shown again; you can store it from the sheet of the account. See [Store and rotate secrets](manage-secrets.md).

## Find a mail account

<figure><picture><source srcset="../.gitbook/assets/platform-ops-smtp-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-smtp.webp" alt="The Email page listing three mail accounts with what they send through, sender, status, the emails each one sends and the last test"></picture><figcaption><p>Mail accounts</p></figcaption></figure>

Each row shows the **Account** name, what it is **Sent through**, the **From** address, its **Status** and the **Last test**. When some emails have no account that is ready, the page names them above the table.

1. **Status**: shows only the accounts that are **Ready**, **Needs a test**, **Test failed** or **Off**. **Used for**, beside it, keeps the accounts that send one kind of email.
2. **Add account**: adds a mail account.
3. **Used for**: the emails the account sends. An account without any reads **Nothing**.
4. **Test**: in the menu that opens when you select an account's row. It sends a test email through the account. See [Test an account](#test-an-account). **Edit** and **Delete** are in the same menu.

## Add a mail server

<figure><picture><source srcset="../.gitbook/assets/platform-ops-smtp-account-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-smtp-account.webp" alt="The Add mail account sheet with the account name, the kind, the address, port, encryption and timeout of the mail server, and the Add account button"></picture><figcaption><p>Add a mail account</p></figcaption></figure>

1. **Account name**: a unique name in lowercase letters, numbers, hyphens or underscores, for example `alerts-mail`. It cannot change later. Leave the **Kind** beside it at **Mail server (SMTP)**.
2. **Address**: the mail server, for example `smtp.example.com`. Enter its **Port** beside it: 587 for STARTTLS, 465 for TLS, 25 for none.
3. **Encryption**: **STARTTLS**, **TLS** or **None**. Set the **Timeout (seconds)** beside it. For **STARTTLS** and **TLS**, the certificate of the server must name the **Address** and come from a public authority, or from one that the computer of the Control Plane trusts. To trust the authority of your company, add its certificate to the trusted root certificates of that computer.
4. **Add account**: saves the account and opens its test.

Under **Sign-in**, enter the **Username** and choose the **Password**. Leave the username empty for a server that asks for no sign-in.

Every kind of account has these sections too:

| Section | What you set |
| --- | --- |
| **Sender** | The **From address**, the **From name** and, if answers go somewhere else, **Answers go to (optional)**. |
| **Used for** | The emails this account sends: **Every other email**, **Reports**, **Sign-in codes**, **Activation links**, **Password resets**, **Invitations** and **Notifications**. **Every other email** covers each kind that has no account of its own. |

Each kind of email is sent through one account. Choosing a kind that another account sends moves it: the sheet names what saving moves.

## Add Amazon SES

1. In Amazon SES, verify the sender address or its domain in the region you send from. While your Amazon account is in the sandbox, verify the recipients too, or ask Amazon for production access.
2. Create an access key for a user that may call `ses:SendRawEmail` and `ses:SendEmail`, and nothing else.
3. In **Email**, select **Add account** and choose **Amazon SES** as the **Kind**.
4. Enter the **Region**, for example `eu-central-1`.
5. Under **Access key**, choose **New credential** and enter the access key ID and the secret access key.
6. Fill in **Sender** and **Used for**, then select **Add account**.

**Configuration set (optional)** names a configuration set of Amazon SES, for example to follow bounces. **Use the FIPS address of the region** sends to the address with a FIPS validated module, which only some regions have.

## Add Gmail

A service account of Google Cloud sends for one mailbox of your Google Workspace.

1. In Google Cloud, turn on the Gmail API in a project, create a service account there, and create a key of the type JSON for it.
2. In the Google Admin console, open **Security**, **Access and data control**, **API controls**, **Manage domain-wide delegation**. Add the client ID of the service account with the scope `https://www.googleapis.com/auth/gmail.send`.
3. In **Email**, select **Add account** and choose **Gmail (Google Workspace)** as the **Kind**.
4. Under **Service account key**, choose **New credential** and select the JSON file.
5. Enter the **Mailbox** that sends the emails. Gmail sends in its name.
6. Fill in the rest of **Sender** and **Used for**, then select **Add account**.

## Test an account

1. Select the account's row, then **Test**. After an account is added or changed, its test opens by itself.
2. Enter the address under **Send it to**.
3. Select **Send test email**.

When the email is accepted, the account reads **Ready**. Accepted is not yet delivered, so check that it arrived. When it is not accepted, the sheet says what is wrong and what helps, and the account keeps this until the next test.

Every change except what the account is used for asks for a new test, and until then the account sends nothing.

{% hint style="success" %}
Once an account that sends password resets is ready, **Forgot your password?** appears on the sign-in page. Once one that sends sign-in codes is ready, **Email code** can be used as a second sign-in step.
{% endhint %}

## When an account stops sending

A mail account that worked can stop, for example because its password expired. It then reads **Sends nothing**, and the page says since when and why. When this goes on for ten minutes, the administrators of the platform get a notification in the Console.

Correct what the page names, then test the account. Notifications wait for up to three days and leave by themselves as soon as the account sends again. Codes and links have to be asked for again.

## Change or delete an account

Select the account's row, then **Edit** to change it and **Save changes**. To stop an account from sending, give its emails to another account, then clear **On**.

Select **Delete** in the same menu to remove an account. Only an account that sends nothing can be deleted. Its password or key stays in **Secrets**.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Email**, add, change, test and delete accounts | `smtp:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Test failed** | The test email was not accepted. The sheet of the account, the notification and the log of the Control Plane say why. | Correct what they name, then test again. |
| **Sends nothing** | The account was ready, and its emails are not accepted any more. | See [When an account stops sending](#when-an-account-stops-sending). |
| "The email could not be sent." | An email that a person waits for, such as a sign-in code, was not accepted. | Test the account that sends this kind of email. |
| "These emails are not sent at the moment" | The account that is chosen for them is not ready, or none is chosen. | Test the account, or choose one that is ready. |
| "The chosen secret holds no access key of Amazon." or "is no key file of a Google service account." | The secret was made for something else. | Choose **New credential** in the sheet of the account and enter the key there. |
| **Delete** cannot be selected | The account still sends some emails. | Give them to another account first. |
| "Clear the emails before you switch this account off" | An account that is off cannot send anything. | Give its emails to another account, then clear **On**. |

## Next steps

- [Set up multi-factor authentication](../account/set-up-mfa.md)
- [Add a user](../identity/add-a-user.md)
- [Set your notification preferences](../notifications/notification-preferences.md)

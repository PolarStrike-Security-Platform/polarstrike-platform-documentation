---
description: "Activate or renew the License of a deployment with a request file and a response file from PolarStrike Cloud, read what it grants, and move it to another host."
tags: [Platform, Administration, Licensing]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Import a License

**Administration**, **Licensing** shows what the deployment may run, how much licensed capacity it uses, and the signed documents that grant it. A License is applied in one way only: export a request file here, upload it in PolarStrike Cloud, and import the response file Cloud returns. The License covers the whole deployment: every tenant and every Control Plane uses it, also a replica.

| You want to | Read |
| --- | --- |
| See the License and what it grants | [Read the License](#read-the-license) |
| Activate a new License, or renew one | [Export a request file](#export-a-request-file) |
| Go on when the computer of the License is gone | [When the computer of the License is gone](#when-the-computer-of-the-license-is-gone) |
| Apply what Cloud returned | [Import the response file](#import-the-response-file) |
| Move a deployment without a replica to another host | [Move the License to another host](#move-the-license-to-another-host) |

## Before you begin

- **Licensing** opens in Platform administration. See [Tenants and scopes](../concepts/realms-and-scopes.md).
- Access to your organization in PolarStrike Cloud, where the License is held.

## Read the License

<figure><picture><source srcset="../.gitbook/assets/platform-ops-licensing-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-licensing.webp" alt="The Licensing page with the License term, the Control Plane it was activated on and its signer, the More actions menu, and the Catalog, Capacity, Documents, Enforcement and Usage reporting tabs"></picture><figcaption><p>Licensing</p></figcaption></figure>

The header shows who the License is issued to and its term.

1. **More actions**: exports a request file, imports a response file, and the other License actions. See [Export a request file](#export-a-request-file).
2. **Activated on**: the Control Plane that the License names. The others of the deployment use the License too. **Signed by** shows the key that signed it, and **Moves to another host** how many moves are left.
3. **Catalog**: the first of five tabs. The table below says what each one holds.

| Tab | What it holds |
| --- | --- |
| **Catalog** | Each technology with its state, edition, expiry, capabilities and meters. Select one for the capabilities it is granted. |
| **Capacity** | Each meter against its licensed limit, the days it passed the limit, and what passing it does. |
| **Documents** | Each signed document with whom it is issued to, its verdict and dates, and the trusted signing keys. After a renewal the older document reads **Replaced** and no longer counts. |
| **Enforcement** | What is held back now because a limit was passed, or is about to be. |
| **Usage reporting** | The usage reports for PolarStrike Cloud. |

Passing a meter's limit blocks new resources of that technology. Collection, retention, recovery and inline protection keep running. See [Licensing states](../concepts/licensing-states.md).

## Export a request file

<figure><picture><source srcset="../.gitbook/assets/platform-ops-license-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-license-menu.webp" alt="The More actions menu of Licensing with Export request, Import response, Move to another host and Apply revocation list"></picture><figcaption><p>License actions</p></figcaption></figure>

Select **More actions**. When the page needs a request, for example before the first License, **Export request** is a button of its own.

1. **Export request**: creates the request file. See below.
2. **Import response**: applies the response file. It can only be selected after a request was exported. See [Import the response file](#import-the-response-file).
3. **Move to another host**: starts moving the License. See [Move the License to another host](#move-the-license-to-another-host).
4. **Apply revocation list**: applies a signed revocation list that removes the grants of the Licenses it names.

<figure><picture><source srcset="../.gitbook/assets/platform-ops-license-export-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-license-export.webp" alt="The Export request sheet with the sentence that says what the file does and the Export and download button"></picture><figcaption><p>Export a request file</p></figcaption></figure>

1. The sheet says what the file does. The Control Plane decides it: it activates a License, renews the one it has, or takes over the one that was activated on another computer of the deployment.
2. **This file is for a new license**: select it when the License was never activated, such as the one for your next term. It is there only while this Control Plane has a License.
3. **Export and download**: downloads the request file. The sheet then reads **Request exported**, and **Download again** fetches the same file.

The request file is signed by this installation and holds no secret. In PolarStrike Cloud, open **Licenses**, then the License, then **Upload request file**, and upload the file unchanged. Cloud returns a response file.

## Import the response file

1. Select **Import response**, in **More actions** or under **Pending request**.
2. Under **Response file**, select **Choose a file** and choose the file from Cloud, or drop it there. The sheet shows the name of the file, verifies its signatures and compares it with this installation.
3. Read **What this response changes**: the License, the signing keys and the revocation list it brings.
4. Select **Apply**.

A License can name something that only a newer version of the Control Plane knows. It is applied all the same: everything this version knows works, and **Licensing** lists the rest as a part that needs a newer version. That part is kept, does nothing and blocks nothing until you update the Control Plane.

A response answers one pending request and is applied once. When nothing is newer, applying it only records the request as answered.

## When the computer of the License is gone

The License goes on. Every Control Plane of the deployment uses it, so nothing stops when the one it was activated on is lost, and you import nothing for that.

The next request file takes the License over: the sheet reads, for example, "This Control Plane takes over the license from cp-1." Upload the file in PolarStrike Cloud and import the response as always. It does not count as a move, and there is no hour to wait. This also ends a move to another host that was started before.

This needs the keys of the deployment. A replica has them, and so has a Control Plane on which you [brought everything back from a backup](../infrastructure/backup.md#bring-everything-back).

## Move the License to another host

Use this for a deployment without a replica whose data the new host copies from the old one. With a replica you need no move: [let the replica lead](../infrastructure/control-planes.md#make-another-one-the-leader), and the next request file takes the License over.

The new host is a fresh installation with the database that comes with PolarStrike, on the same version as the old host, and without other Control Planes.

1. In **More actions**, select **Move to another host**.
2. Read the sheet and select **Start the move**. A move file downloads.
3. In PolarStrike Cloud, upload the move file on the License's **Host and moves** tab.
4. On the new host, export an activation request, upload it in Cloud, and import the response there within 60 minutes. The copy begins by itself, and **Data from the old host** in **Licensing** shows how far it is.
5. When everything is copied, select **Switch over** on the new host. Its Control Plane restarts, and everything it held is replaced: people, settings, records and keys. Everybody signs in again, with the accounts of the old host.
6. Switch the old host off. Nodes and Indexers follow the new one from then on.

The new host copies the data over HTTPS from the Control Plane that you started the move on, at that Control Plane's own address. With several Control Planes, open the Console at the address of one of them, start the move there, and keep that one running until the copy is complete.

The License keeps working on this host for 60 minutes after you start. After that it stops here, unless the move is undone in Cloud and its response is imported here.

{% hint style="warning" %}
Apply only a revocation list issued for your organization. It removes the grants of every License it names.
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| Open **Licensing** | `licenses:read` |
| Export, import, move or revoke | `licenses:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Import response** cannot be selected | No request is waiting for an answer. | Export a request first, then import the response to it. |
| "The response must verify before it can be applied." | The file is not the response to this installation's request, or it was changed. | Upload the request file unchanged in Cloud and import the file Cloud returns. |
| "This file is larger than any response PolarStrike Cloud returns." | The chosen file is not a response file. | Choose the response file from Cloud. |
| **Installation binding mismatch** under **Enforcement** | The signed documents were issued for another deployment. | Export a request file here and import its response. |
| "The switch-over failed and nothing was changed" | The reason stands behind it. The new host still runs on its own data. | Repair what it names, then select **Switch over** again. Nothing is copied a second time. |
| "This license is for another computer, so this Control Plane cannot import it." | The response answers the request of another deployment. | Export a request file here, upload it in Cloud and import the response to it. |
| "Requires platform licenses:manage permission." | You can read the License but not change it. | Ask a platform administrator. |

## Next steps

- [Licensing states](../concepts/licensing-states.md)
- [Troubleshoot licensing locks](../troubleshooting/troubleshoot-licensing.md)
- [Enroll a Node](../infrastructure/enroll-a-node.md)

---
description: "Read security advisories in PolarStrike Cloud: where they are, who sees which ones, how to tell whether the version you run is affected, and which version to update to."
tags: [Platform, Security, Releases]
publishedAt: "2026-12-23"
updatedAt: "2026-12-23"
---

# Read security advisories

A security advisory describes a security problem in PolarStrike software: what it is, which versions it affects, and what to do about it. **Security advisories** in PolarStrike Cloud holds the ones about what your organization is licensed to use.

| You want to | Read |
| --- | --- |
| Find the advisories that concern you | [Open the advisories](#open-the-advisories) |
| Know when we tell you about one | [Be told about a new advisory](#be-told-about-a-new-advisory) |
| Know what each part of an advisory says | [Read an advisory](#read-an-advisory) |
| Know whether the version you run is affected | [Find out whether you are affected](#find-out-whether-you-are-affected) |
| Fix it | [Act on an advisory](#act-on-an-advisory) |
| Be warned before you download a version | [See the warning on a version](#see-the-warning-on-a-version) |

## Before you begin

- An account in PolarStrike Cloud that belongs to an organization with a License in force.
- A role that may see the releases of the organization. **Administrator**, **Licensing and billing** and **Downloads** all may.

{% hint style="warning" %}
Any signed-in account can download, but only a member of an organization with a License in force sees advisories. Without one, **Downloads** cannot warn you about an affected version.
{% endhint %}

## Open the advisories

Sign in to PolarStrike Cloud and open **Security advisories**, below **Licenses** in the navigation. The page belongs to the organization you are working in, and shows the advisories about what its Licenses cover. Every License covers the Security Platform itself, with its Control Plane, Nodes and Indexers.

The newest advisory comes first, with its summary and the versions it affects. The ones before it follow, and older ones are listed by year. The day an advisory was published decides its place, so one that changes later stays where it is and shows **Updated** with the date.

When there are ten or more, **Search advisories** finds one by its title, its number, its summary or what it affects, and **Severity** shows only the grades you pick.

An advisory that we withdraw leaves the page, because its advice no longer stands.

## Be told about a new advisory

When we publish an advisory about something your organization's Licenses cover, everyone in the organization who may see its releases gets a notice under **Notifications** and an email. Both name the advisory, how serious it is, and what is affected in which versions. Both open the advisory.

You are told once for each advisory, also when you belong to several organizations. You are told again only when it becomes more serious, or when what it affects changes. We send nothing when only the text is corrected, or when an advisory is withdrawn.

The email does not depend on your notification settings. It goes to the primary email address of your account.

{% hint style="info" %}
Someone who joins the organization later is not told about earlier advisories. Open **Security advisories** once when you join, and when your organization gets a new License.
{% endhint %}

## Read an advisory

Select an advisory to open it as an article.

| Part | What it tells you |
| --- | --- |
| Above the title | How serious it is: **Critical severity**, **High severity**, **Medium severity**, **Low severity** or **Informational**. |
| Below the summary | Its number, which starts with `PSA-`, when it was published, and when it last changed. |
| **Affected versions** | What is affected, and in which versions. When the advisory names single downloads, each one links to its page in **Downloads**. |
| **Fixed in** | The versions that no longer have the problem. Select one to open it in **Downloads**. |
| The text | The problem in full, and what to do. |
| **VEX statements** | What we state about single versions: **Affected**, **Not affected**, **Fixed** or **Under investigation**, with the reason when one is given. **Download VEX** saves the file the statement comes from. |
| **Check a file you already have** | The SHA-256 of each affected file, when the advisory lists them. |

## Find out whether you are affected

1. Read **Affected versions**, and note what is affected and in which versions.
2. Compare them with the versions you run. In the Console, the lists of **Nodes** and **Indexers** under **Infrastructure** show the version of each one. The version of the Control Plane is on the **Cluster instances** tab of **High Availability**, in Platform administration.
3. For a file you downloaded and have not installed yet, compare its SHA-256 with the ones under **Check a file you already have**. A file with one of these values is affected. The commands under [Bring a file into a closed network](download-software.md#bring-a-file-into-a-closed-network) print the SHA-256 of a file.

A file that is not in the list can still be affected. Its version under **Affected versions** decides.

## Act on an advisory

1. Read the text to its end. It says what to do, also when there is no fixed version yet.
2. Under **Fixed in**, select the version to open it in **Downloads**. [Download it and check the file](download-software.md#get-the-file).
3. Install it. Nodes, Indexers and the Control Plane are updated from your Control Plane: see [Update Nodes, Indexers and the Control Plane](infrastructure/update-software.md). For everything else, see [Install the file](download-software.md#install-the-file).
4. Compare the versions you run with **Affected versions** once more.

When something in an advisory is not clear, open a case under **Support** in Cloud and give the number of the advisory.

## See the warning on a version

In **Downloads**, a version that an advisory names shows **This version has a security advisory** above its files, with the severity and the title. Select the title to open the advisory. When only some of the files of the version are affected, the warning names them.

Read the advisory before you download that version, or choose another one at the top right. See [Choose the version and the file](download-software.md#choose-the-version-and-the-file).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Choose an organization** | You are not working in an organization. Advisories are listed for what an organization is licensed to use. | Select **My organizations** and choose one. |
| **Your organization has no license yet** | No License of this organization is in force. | Select **Go to Licenses**, or change to the organization that has the License. |
| **You do not have access to security advisories** | Your role in this organization may not see its releases. | Ask an administrator of the organization. |
| **This advisory is not available** | It was withdrawn, it is about something your organization does not use, or the link is wrong. | Select **Back to Security advisories**. If a colleague sent you the link, check that you are working in the same organization. |
| **No published version is marked as fixed** | No published version is stated to fix the problem. | Follow the text of the advisory. |
| "Security advisories for this version could not be read." | Cloud did not answer. It does not mean that the version has none. | Select **Retry** before you download. |

## Next steps

- [Download the software](download-software.md)
- [Update Nodes, Indexers and the Control Plane](infrastructure/update-software.md)

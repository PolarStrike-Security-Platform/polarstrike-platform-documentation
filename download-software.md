---
description: "Download PolarStrike software from PolarStrike Cloud: choose what you need, its version and the file for your system, get it in the browser, with curl or by a link, and check it before you install it."
tags: [Platform, Downloads, Releases]
publishedAt: "2026-12-23"
updatedAt: "2026-12-24"
---

# Download the software

You get PolarStrike software from **Downloads** in PolarStrike Cloud. Choose what you need, then the version and the file for your system. You can get the file in the browser, with a curl command or by a link.

| You want to | Read |
| --- | --- |
| Find the Control Plane, an Indexer, a Node, a tool or a technology's files | [Choose what to download](#choose-what-to-download) |
| Find a pack for a system you collect from | [Find an Atlas pack](#find-an-atlas-pack) |
| Pick the right version and file | [Choose the version and the file](#choose-the-version-and-the-file) |
| Download it here, or straight to a server | [Get the file](#get-the-file) |
| Make sure it is the file we published | [Check the file](#check-the-file) |
| Know what to do with it | [Install the file](#install-the-file) |
| Use it where there is no internet | [Bring a file into a closed network](#bring-a-file-into-a-closed-network) |

## Before you begin

- An account in PolarStrike Cloud. You do not need a License to download.
- The operating system and the processor of the computer the file is for.
- For the curl command, a computer that has curl and reaches the internet.

## Choose what to download

Sign in to PolarStrike Cloud and open **Downloads** in the navigation. The two platforms stand at the top. **Security Platform** opens first, with everything you install on your own servers:

| Download | What it is |
| --- | --- |
| **Control Plane** | The server you install first. It holds the Console and manages everything else. |
| **Atlas Indexer** | Stores and searches the data of Atlas. |
| **Forecast Indexer** | Stores and searches the data of Forecast. |
| **Node** | Runs on your hosts, where it collects, inspects, scans and responds. |
| **Atlas packs** | Detection Rules, dashboards and parsers for the systems you collect from. |
| **Frontier models** | The detection models that read text, images and speech. |
| **Keystone Scanner** | Finds cryptography in your code, on your computer or in a pipeline. |

Select one to open its page. Each one is listed as soon as it has a released version.

The Control Plane also has a button for the computer you are using: **Download for Windows** or **Download for Linux**. It gets the newest stable version at once: on Windows the installer (MSI), on Linux the Debian and Ubuntu package (DEB), for x86-64 processors. For anything else, select **Linux and other versions** or **Other packages and versions** beside it.

### Find an Atlas pack

Atlas has a catalog of packs of its own, so look there first. See [Browse the catalog](/docs/atlas/data-ingest/packs.md#browse-the-catalog). Download a pack here when Atlas does not offer it, or not in the version you need.

1. Select **Atlas packs**. The packs are in groups by what they read, such as **Cloud and SaaS audit** or **Network and firewall**.
2. Type a vendor or a system in **Search packs**, or choose a group in place of **All categories**.
3. Select the pack to open its page.

### Use the open-source framework

**AI Platform** is in development. What you can use today is PolarStrike-Agentic, its open-source framework for Rust. It is not a file to download: add it to your project with Cargo.

```bash
cargo add polarstrike-agentic
```

See the [PolarStrike-Agentic documentation](https://docs.polarstrike.com/polarstrike-agentic).

## Choose the version and the file

A page opens on the newest stable version.

1. **Version**, at the top right: every version, newest first. **Latest** marks the newest stable version, **Beta** marks a beta.
2. **Model**, beside it on the page of a Frontier model: the other detection models.
3. **Windows** or **Linux**: the files for each system. A pack and a detection model fit every system, so their pages have no such choice.
4. The row of the file you need. It names the kind of file, its processor and its size. **x86-64** is for Intel and AMD processors.

| File | What it is |
| --- | --- |
| **Installer (MSI)** | A Windows installer that you open and follow. Deployment tools take it too. |
| **Debian and Ubuntu package (DEB)** | A package for `apt`. |
| **Red Hat and Fedora package (RPM)** | A package for `dnf`, and for `zypper` on SUSE. |
| **Archive (ZIP)** | On Windows, a folder with the program and its setup, for a computer where you want no MSI. |
| **Archive (tar.gz)** | On Linux, a folder with the program and its setup, for a computer without `apt`, `dnf` or `zypper`. |

An Atlas pack or a Frontier detection model is an archive too, but there is nothing to run: you give it to Atlas or Frontier. See [Install the file](#install-the-file).

Beside the files, the page shows when the version was **Released**. **What changed in** the version opens its release notes, when it has them.

{% hint style="warning" %}
**This version has a security advisory** stands above the files when one of them is affected. Select the title of the advisory to open it, and read it before you download. Only a member of an organization with a License in force sees this warning. See [Read security advisories](read-security-advisories.md).
{% endhint %}

The address of the page keeps the version and the system you chose. Send it to a colleague with a Cloud account, and it opens the same one.

## Get the file

Each file has three ways to get it:

| You want the file | Select |
| --- | --- |
| On the computer you are using | **Download**. The browser saves the file. |
| On another computer, such as a server | **curl**. The command opens under the file. Choose **Bash**, **PowerShell** or **Command Prompt**, then **Copy**. |
| In another browser or tool | **Copy link**. The link opens on any computer, without signing in. |

Choose the shell you will run the command in, because each one writes it differently. Paste the command there and run it: the file is saved in the current folder. In PowerShell the command starts with `curl.exe`, because Windows PowerShell uses the name `curl` for a command of its own.

A link works for about five minutes. A download that is already running continues after that. If you need more time, select **Copy** or **Copy link** again: you get a new link.

{% hint style="warning" %}
Anyone who has the link can download the file while it works, and the curl command contains the link. Share it only with the person who needs it.
{% endhint %}

## Check the file

Check every file before you install it. The check shows that the file is complete and is the one PolarStrike published.

1. Get the file first, then select **SHA-256 and signature** beside the files. It opens the details of the file you got last. Compare the system, the processor and the size at the top with your file.
2. Under **Check the downloaded file**, choose the system of the computer the file is on: **Linux**, **macOS** or **Windows PowerShell**.
3. Copy the command. It contains the name of the file and its SHA-256. When you saved the file under another name, change the name in the command.
4. On that computer, open a terminal, or PowerShell on Windows, in the folder with the file, and run the command.

| Where you ran it | The file is right | Do not use the file |
| --- | --- | --- |
| Linux or macOS | `OK` after the name of the file | `FAILED` |
| Windows | `True` | `False` |

When the check fails, download the file again and repeat it. When it fails again, do not install the file: open a case under **Support** in Cloud.

The same details hold the publisher's signature with the command that verifies it, and the software bill of materials with the statements about vulnerabilities, when they were published. **SBOM and VEX** beside the files opens them too.

### The key for RPM packages

Every RPM carries a signature of PolarStrike. `rpm`, `dnf` and `zypper` can check it when the host knows our public key. No package brings the key along, because you decide whom a host trusts. Import it once on each host:

```sh
curl -fLO https://software.polarstrike.com/cybersecurity/keys/rpm.asc
gpg --show-keys --with-fingerprint rpm.asc
sudo rpm --import rpm.asc
```

Before the last line, compare the fingerprint that the second line prints. PolarStrike publishes the right one here together with the first stable version. When yours is another one, do not import the key: open a case under **Support** in Cloud.

For a host without internet access, load `rpm.asc` on another computer and copy it there. To see whether a package has our signature, run `rpm --checksig` with the name of the file. It ends with `signatures OK`.

A DEB has no signature of its own, and nothing is missing for `apt`: it checks the signature of a package source, never of a single file. For a DEB, the SHA-256 and the publisher's signature above count.

## Install the file

**After the download**, under the files, says what to do with the files you see. The pages below hold every command.

| You downloaded | What to do | Read |
| --- | --- | --- |
| The Control Plane | Install it on your server, open the Console and enter the setup code. | [Install the Control Plane](infrastructure/install-the-control-plane.md) |
| A Node or an Indexer | Publish it in your Control Plane. **Add Node** and **Add Indexer** then hand it out with a token that connects the host. | [Publish installer artifacts](infrastructure/publish-installers.md), [Enroll a Node](infrastructure/enroll-a-node.md), [Enroll an Indexer](infrastructure/enroll-an-indexer.md) |
| A Node or an Indexer, for a host that must not download from the Control Plane | Install the file there, with a token from **Add Node** or **Add Indexer**. | [Install a component by hand](infrastructure/install-by-hand.md) |
| The Keystone Scanner | Install it on the computer that scans, or in the image your pipeline uses. | [Install the Keystone Scanner](/docs/keystone/scanning-fabric/install-the-scanner.md) |
| An Atlas pack | Import the ZIP file in Atlas. | [Import a pack archive](/docs/atlas/data-ingest/packs.md#import-a-pack-archive) |
| A Frontier detection model | Upload it in Frontier, then roll it out to your Nodes. Unpack a tar.gz file first and upload its folder. | [Upload and roll out a model](/docs/frontier/detection-models/publish-a-model.md) |
| A newer Control Plane, Node or Indexer | Update the one you have. It keeps its settings, keys and data. | [Update Nodes, Indexers and the Control Plane](infrastructure/update-software.md) |

## Bring a file into a closed network

Download the file on a computer that reaches the internet, and check it once more after you carry it in.

1. [Get the file](#get-the-file) and [check it](#check-the-file) on the connected computer.
2. Under **SHA-256 and signature**, copy the SHA-256 and take it along with the file. Take the steps under **After the download** along too, because the page cannot be opened inside the network.
3. Inside the network, run the command for your system in the folder with the file, with its name in place of `PACKAGE`.
4. Compare the result with the SHA-256 you brought. Capital and small letters make no difference. Install the file only when they are the same.

{% tabs %}
{% tab title="Linux" %}
```bash
sha256sum ./PACKAGE
```
{% endtab %}
{% tab title="Windows PowerShell" %}
```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath './PACKAGE').Hash
```
{% endtab %}
{% endtabs %}

### Give a Node or Indexer package to your Control Plane

Hosts inside the network get their Node and Indexer packages from your Control Plane, not from Cloud. It accepts a package only together with the publisher's manifest and signature, so bring all three files:

1. On the connected computer, get the package, then select **SHA-256 and signature** and go to **Publisher signature**.
2. Select **Signed manifest**, then **Signature**. The browser saves `publisher-manifest.json` and `publisher-manifest.sig`. These names are the same for every package, so keep each pair in one folder with its package.
3. Carry the package, the manifest and the signature into the network. Do not change any of them.
4. In the Console of your Control Plane, publish the package with its manifest and signature. See [Publish a package](infrastructure/publish-installers.md#publish-a-package). Under **Arch** there, x86-64 is `amd64`.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The version in your link is not available** | The address names a version that is not published. | The page shows the newest version instead. Choose another one at the top right. |
| **There is no version to download** | Nothing has been released there yet, or the link is out of date. | Select **Back to Downloads** and choose again. |
| **There is no pack to download yet** | No Atlas pack is published in Cloud. | Install the pack from the catalog in Atlas. See [Install a pack from the catalog](/docs/atlas/data-ingest/packs.md#install-a-pack-from-the-catalog). |
| "Downloading release files needs the release download permission in this organization." | Your role in the organization may not download. | Ask an administrator of the organization. |
| curl stops with an error and saves no file | The link has stopped working, or the computer does not reach the internet. | Select **Copy** again: the command gets a new link. |
| "Your browser did not allow the copy." | The browser blocked access to the clipboard. | Select the button again, or select the text on the page and copy it. |
| "Security advisories for this version could not be read." | Cloud did not answer. It does not mean that the version has none. | Select **Retry** before you download. |

## Next steps

- [Install the Control Plane](infrastructure/install-the-control-plane.md)
- [Getting started](getting-started.md)
- [Update Nodes, Indexers and the Control Plane](infrastructure/update-software.md)
- [Read security advisories](read-security-advisories.md)

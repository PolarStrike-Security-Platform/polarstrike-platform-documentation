---
description: "Install an Indexer or a Node with its package yourself: with an MSI, a DEB, an RPM, a ZIP or a tar.gz, without questions, in an image, or with a deployment tool."
tags: [Platform, Infrastructure, Installation, Deployment]
publishedAt: "2026-12-23"
updatedAt: "2027-01-01"
---

# Install a component by hand

**Add Node** and **Add Indexer** give you one command that downloads the package, installs it and joins the host. Use this page when you want to do these steps yourself: on a host that must not download from the Control Plane, with a deployment tool, or in an image.

| You want to | Read |
| --- | --- |
| Install the Control Plane | [Install the Control Plane](install-the-control-plane.md) |
| Keep the token out of your commands | [Save the token in a file](#save-the-token-in-a-file) |
| Install on Windows with an MSI | [Install an MSI](#install-an-msi) |
| Install on Linux with a package manager | [Install a DEB or an RPM](#install-a-deb-or-an-rpm) |
| Install without a package manager | [Install an archive](#install-an-archive) |
| Choose a name, an address or a drive for the data | [Choose more values](#choose-more-values) |
| Run an Atlas Indexer and a Forecast Indexer on one host | [Install both Indexers on one host](#install-both-indexers-on-one-host) |
| Use Intune, Configuration Manager, Group Policy or Ansible | [Use a deployment tool](#use-a-deployment-tool) |
| Put a component into an image | [Prepare an image](#prepare-an-image) |
| Install the Keystone Scanner | [Install the Keystone Scanner](/docs/keystone/scanning-fabric/install-the-scanner.md) |

## Before you begin

- A host that meets the [requirements](../before-you-begin.md#the-hosts), and Administrator or `root` rights on it.
- The package for its system. See [Download the software](../download-software.md) and check the file there.
- For a Node or an Indexer: the address of the Control Plane and an enrollment token from **Add Node** or **Add Indexer**. An Atlas Indexer needs the package `atlas-indexer` and a token from **Add Atlas Indexer**, and a Forecast Indexer the same for Forecast. A token of the other kind is refused and stays unused.
- For an Indexer: the fingerprint of the Control Plane. It has 64 digits and proves who answers at the address. The sheet **Add Indexer** shows it with the token: for an MSI beside the other values, and for the other packages under **Show enrollment token and fingerprint**.
- For a Node: the certificate authority of the Control Plane as a file, when the host does not trust its certificate. The sheet of an MSI offers it as **Download this Control Plane's certificate authority**.

The examples install an Atlas Indexer, version `1.0.0`. Write your fingerprint in the place of `FINGERPRINT`. For another component, change the names. See [Components and packages](../reference/services-folders-and-ports.md#components-and-packages).

The same command installs and updates. You can run it again at any time: on a host that has joined, it does not use the token, and puts right only what is missing.

## Save the token in a file

Setup reads the token from a file, so it is in no command and no history. The folder must be one that only administrators can change.

{% tabs %}
{% tab title="Linux" %}
Run this, paste the token and press Enter. The terminal does not show it.

```sh
sudo sh -c 'umask 077; trap "stty echo" EXIT INT TERM; stty -echo; head -n 1 > /root/polarstrike-token'
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
The first two lines make a folder that only administrators can open. The last one asks for the token.

```powershell
$folder = "$env:ProgramFiles\PolarStrike\Enrollment"
New-Item -ItemType Directory -Force $folder | Out-Null; icacls $folder /inheritance:r /grant '*S-1-5-32-544:(OI)(CI)F' '*S-1-5-18:(OI)(CI)F' | Out-Null
[IO.File]::WriteAllText("$folder\token", [Net.NetworkCredential]::new('', (Read-Host 'Enrollment token' -AsSecureString)).Password)
```
{% endtab %}
{% endtabs %}

Setup never deletes this file. Delete it yourself when the host has joined.

## Install an MSI

Open the MSI and follow it. The page **Connect to the Control Plane** asks for three values.

{% tabs %}
{% tab title="Indexer" %}
The Console shows all three. Copy each of them.

| On the page | What you do |
| --- | --- |
| The address of the Control Plane, the first field | Paste the address, such as `https://cp.example.com:8443`. Several addresses go into this one field, with commas between them. |
| **Fingerprint of the Control Plane, 64 digits** | Paste the fingerprint. |
| **Enrollment token** | Paste the token. The field does not show it. |

When you leave all three empty, the Indexer is installed and joins later. See [Join later](#join-later). When one or two are missing, **Next** opens a small window that says "Enter the Control Plane address, the fingerprint and the enrollment token, or leave all three empty." Select **OK**, then fill in the rest or empty all.
{% endtab %}
{% tab title="Node" %}
The Console shows the first two.

| On the page | What you do |
| --- | --- |
| The address of the Control Plane, the first field | Type or paste the address, such as `https://cp.example.com:8443`. Several addresses go into this one field, with commas between them. |
| **Enrollment token** | Paste the token. The field does not show it. |
| **Certificate authority file, only for a private one** | Select **Choose certificate file...** below the field and choose the file in the dialog of Windows. The field then shows its whole path. **Clear certificate file** empties it. You cannot type a path here. |

The dialog shows files that end in `.pem`, `.crt` or `.cer` first. When you close it without a choice, the field stays as it was. For a file on a drive letter that leads to another computer, the window writes the name of that computer in place of the letter, because setup knows no drive letter of a person.

When you leave the address and the token empty, the Node is installed and joins later. See [Join later](#join-later). With only one of the two, **Next** opens a small window that says "Enter both the Control Plane address and the enrollment token, or neither." Select **OK**, then fill in the other one or empty both.
{% endtab %}
{% endtabs %}

To install it without questions, in PowerShell as Administrator:

```powershell
(Start-Process msiexec.exe -Wait -PassThru -ArgumentList '/i polarstrike-atlas-indexer-suite-1.0.0-windows-amd64.msi /qn /norestart CONTROLPLANEURL=https://cp.example.com:8443 AUTHORITYSHA256=FINGERPRINT TOKENFILE="C:\Program Files\PolarStrike\Enrollment\token"').ExitCode
```

It prints 0 when it is done, or 3010 when it is done and Windows must restart. Every other number is a failure.

For a Node, leave `AUTHORITYSHA256` out. When its host does not trust the certificate of the Control Plane, add `CAFILE=` with the full path of the certificate authority. See [Choose more values](#choose-more-values).

### When an MSI fails

Without its window, an MSI shows no reason. This command shows it, from the newest log of Windows Installer:

```powershell
(Get-ChildItem "$env:TEMP\MSI*.LOG" | Sort-Object LastWriteTime | Select-Object -Last 1 | Select-String ' -- ').Line
```

Run it as the person who started the MSI. A deployment tool that runs as `SYSTEM` has these logs in `C:\Windows\Temp`. For a component that was installed before, the reason is also at the end of `<home>\.installer\installation.log`.

## Install a DEB or an RPM

A package manager takes no options for a package. So write an answer file first. It holds only the path of the token, never the token. Every entry is in [Setup options](../reference/commands.md#setup-options).

```sh
sudo install -d -m 0755 /etc/polarstrike
sudo install -m 0600 /dev/null /etc/polarstrike/atlas-indexer.install
sudo tee /etc/polarstrike/atlas-indexer.install > /dev/null <<'END'
control_plane_url = "https://cp.example.com:8443"
authority_sha256 = "FINGERPRINT"
token_file = "/root/polarstrike-token"
END
```

Then install the package in the folder with the file:

{% tabs %}
{% tab title="Debian and Ubuntu" %}
```sh
sudo apt install ./polarstrike-atlas-indexer-suite-1.0.0-linux-amd64.deb
```
{% endtab %}
{% tab title="Red Hat and Fedora" %}
```sh
sudo dnf install ./polarstrike-atlas-indexer-suite-1.0.0-linux-amd64.rpm
```
{% endtab %}
{% tab title="SUSE" %}
```sh
sudo zypper install ./polarstrike-atlas-indexer-suite-1.0.0-linux-amd64.rpm
```

`zypper` checks the signature of the package. So [import our key](../download-software.md#the-key-for-rpm-packages) first, once on each host.
{% endtab %}
{% endtabs %}

On Linux setup never changes the firewall. For an Indexer, [open its port](enroll-an-indexer.md#open-the-port-of-the-indexer).

Without an answer file, the component is installed and joins later. See [Join later](#join-later).

## Install an archive

A ZIP or a tar.gz holds the same files and the same setup program as the other packages. Unpack it only where nobody else can write. Otherwise another person could exchange a program before you run it as an administrator, and setup refuses to start from there.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo tar -xzf polarstrike-atlas-indexer-suite-1.0.0-linux-amd64.tar.gz -C /root --no-same-owner
sudo /root/polarstrike/setup.sh install --control-plane-url https://cp.example.com:8443 --authority-sha256 FINGERPRINT --token-file /root/polarstrike-token
sudo rm -rf /root/polarstrike
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
$folder = "$env:ProgramFiles\PolarStrike\.setup"
Expand-Archive .\polarstrike-atlas-indexer-suite-1.0.0-windows-amd64.zip -DestinationPath $folder -Force
& "$folder\polarstrike\setup.cmd" install --control-plane-url https://cp.example.com:8443 --authority-sha256 FINGERPRINT --token-file "$env:ProgramFiles\PolarStrike\Enrollment\token"
Remove-Item -LiteralPath $folder -Recurse -Force
```
{% endtab %}
{% endtabs %}

To know whether the installation would work, run `check` in place of `install` with the same options. It changes nothing.

## Choose more values

Setup finds a value for everything that you leave out. The most useful ones:

| You want | ZIP and tar.gz | DEB and RPM | MSI |
| --- | --- | --- | --- |
| Another name in the Console | `--name web-01` | `name = "web-01"` | `NAME=web-01` |
| [Several Control Planes](control-planes.md), asked in this order | `--control-plane-url "https://cp-01.example.com:8443,https://cp-02.example.com:8443"` | `control_plane_url = "https://cp-01.example.com:8443,https://cp-02.example.com:8443"` | `CONTROLPLANEURL="https://cp-01.example.com:8443,https://cp-02.example.com:8443"` |
| The fingerprint of the Control Plane, for an Indexer | `--authority-sha256 FINGERPRINT` | `authority_sha256 = "FINGERPRINT"` | `AUTHORITYSHA256=FINGERPRINT` |
| The authority of the Control Plane, when the host of a Node does not trust it | `--ca-file /root/authority.pem` | `ca_file = "/root/authority.pem"` | `CAFILE=C:\Secure\authority.pem` |
| The data of an Indexer on another drive | `--data-dir /srv/data` | `data_dir = "/srv/data"` | `DATADIR=D:\Data` |
| The address where others reach an Indexer | `--public-address indexer-01.example.com` | `public_address = "indexer-01.example.com"` | `PUBLICADDRESS=indexer-01.example.com` |
| Another port for an Indexer | `--listen 0.0.0.0:9444` | `listen = "0.0.0.0:9444"` | `LISTEN=0.0.0.0:9444` |

Every value is in [Setup options](../reference/commands.md#setup-options). A path is always the full path. With a space in it, an MSI needs quotation marks: `CAFILE="C:\My Files\authority.pem"`. The MSI reads the file as the system, so a path that you give as a value must be on a drive of this computer: Windows Installer does not see a mapped drive of a person. In the windows of the MSI you choose the file with **Choose certificate file...** and give no path. To change a value later, see [Change an installed component](change-an-installation.md).

When you copy a settings file into `<home>/etc` before the first start, for example from another host, your file counts. Setup writes only new addresses and certificates into it, and names every other value that does not count.

For example, an Atlas Indexer with its own name and its data on another drive:

{% tabs %}
{% tab title="DEB and RPM" %}
Write this file, then install the package:

```sh
sudo install -d -m 0755 /etc/polarstrike
sudo install -m 0600 /dev/null /etc/polarstrike/atlas-indexer.install
sudo tee /etc/polarstrike/atlas-indexer.install > /dev/null <<'END'
control_plane_url = "https://cp.example.com:8443"
authority_sha256 = "FINGERPRINT"
token_file = "/root/polarstrike-token"
name = "indexer-01"
public_address = "indexer-01.example.com"
data_dir = "/srv/data"
END
```
{% endtab %}
{% tab title="tar.gz" %}
[Unpack it](#install-an-archive), then:

```sh
sudo /root/polarstrike/setup.sh install --control-plane-url https://cp.example.com:8443 --authority-sha256 FINGERPRINT --token-file /root/polarstrike-token --name indexer-01 --public-address indexer-01.example.com --data-dir /srv/data
```
{% endtab %}
{% tab title="MSI" %}
```powershell
(Start-Process msiexec.exe -Wait -PassThru -ArgumentList '/i polarstrike-atlas-indexer-suite-1.0.0-windows-amd64.msi /qn /norestart CONTROLPLANEURL=https://cp.example.com:8443 AUTHORITYSHA256=FINGERPRINT TOKENFILE="C:\Program Files\PolarStrike\Enrollment\token" NAME=indexer-01 PUBLICADDRESS=indexer-01.example.com DATADIR=D:\Data').ExitCode
```
{% endtab %}
{% tab title="ZIP" %}
[Unpack it](#install-an-archive), then:

```powershell
& "$folder\polarstrike\setup.cmd" install --control-plane-url https://cp.example.com:8443 --authority-sha256 FINGERPRINT --token-file "$env:ProgramFiles\PolarStrike\Enrollment\token" --name indexer-01 --public-address indexer-01.example.com --data-dir D:\Data
```
{% endtab %}
{% endtabs %}

## Install both Indexers on one host

An Atlas Indexer and a Forecast Indexer share no folder, no port, no service and no account, so nothing has to be changed for the second one. Install the second one as you did the first, and change three things:

| | Atlas Indexer | Forecast Indexer |
| --- | --- | --- |
| Package | `polarstrike-atlas-indexer-suite` | `polarstrike-forecast-indexer-suite` |
| Token | From **Add Atlas Indexer** | From **Add Forecast Indexer** |
| Answer file for DEB and RPM | `/etc/polarstrike/atlas-indexer.install` | `/etc/polarstrike/forecast-indexer.install` |

The first listens on port 8444, the second on port 8445. Without `--name`, each gets the name of the host with `-atlas` or `-forecast` behind it. Both can have the same `--data-dir`: setup makes a folder of its own for each.

Setup installs one component at a time. A second one that you start meanwhile waits.

## Join later

A component without a token is installed, but it does not start. Join it when you have one:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/AtlasIndexer/current/bin/polarstrike-setup enroll --control-plane-url https://cp.example.com:8443 --authority-sha256 FINGERPRINT --token-file /root/polarstrike-token
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\AtlasIndexer\current\bin\polarstrike-setup.exe" enroll --control-plane-url https://cp.example.com:8443 --authority-sha256 FINGERPRINT --token-file "$env:ProgramFiles\PolarStrike\Enrollment\token"
```
{% endtab %}
{% endtabs %}

A Node takes no fingerprint, so leave `--authority-sha256` out there. Use the same command after a wrong address or an expired token. For a component that has joined before, see [Join again](change-an-installation.md#join-again).

## Use a deployment tool

For many Nodes, make one token for many hosts and take the finished commands from the sheet. See [Deploy Nodes at scale](deploy-nodes-at-scale.md). These rules are true for every component and every tool.

| Rule | Why |
| --- | --- |
| Look for "this version or newer", never for exactly this version | The Console updates a component later. A rule for exactly one version would install the old one again and again. |
| Run it as `SYSTEM` or `root` | Setup makes a service, an account and folders. |
| Give a finished installation, not only files, as the sign of success | A component that is installed can still wait for its token. Ask `status --json` for `enrolled`. |
| Do not take a return of 0 as "the new version runs" | An update waits while others need the component, and changes over later by itself. Ask `status --json` for `version`. See [Update by hand](update-software.md#update-by-hand). |
| Keep the token short-lived, and name the networks it is for | Everybody who can read the deployment can read the token. |

### Intune and Configuration Manager

Use the command of the MSI as the installation command. For the detection rule, take the name in the list of apps, such as **PolarStrike Node**, or the UpgradeCode of the MSI, with your version **or newer**. Count 0 and 3010 as success. 3010 means that Windows must restart, and setup never restarts it by itself.

### Group Policy

Software installation in a Group Policy cannot give an MSI its values, so run the command from a computer startup script. Running it at every start does no harm.

Look at the setting **Log on as a service** too, under **Computer Configuration**, **Windows Settings**, **Security Settings**, **Local Policies**, **User Rights Assignment**. When your policy sets it, add `NT SERVICE\ALL SERVICES` to it. Otherwise Windows takes this right from our services at the next refresh, and they do not start again.

### Ansible

Ask the host first, and write the token only when it has not joined yet. This example installs a Node with a DEB:

```yaml
- name: Install the PolarStrike Node
  hosts: polarstrike_nodes
  become: true
  vars:
    package: polarstrike-node-suite-1.0.0-linux-amd64.deb
    # Keep the token in Ansible Vault.
    token: "{{ polarstrike_node_token }}"
  tasks:
    - name: Ask an installed Node for its state
      ansible.builtin.command:
        cmd: /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup status --json
      register: node
      changed_when: false
      failed_when: false

    - name: Install and join
      when: >-
        (node.stdout | default('')) is not search('"enrolled": *true')
      block:
        - name: Make the folder for the answer file
          ansible.builtin.file:
            path: /etc/polarstrike
            state: directory
            mode: "0755"
        - name: Write the token
          ansible.builtin.copy:
            content: "{{ token }}"
            dest: /root/polarstrike-token
            mode: "0600"
          no_log: true
        - name: Write the answer file
          ansible.builtin.copy:
            content: |
              control_plane_url = "https://cp.example.com:8443"
              token_file = "/root/polarstrike-token"
            dest: /etc/polarstrike/node.install
            mode: "0600"
        - name: Copy the package
          ansible.builtin.copy:
            src: "{{ package }}"
            dest: "/root/{{ package }}"
        - name: Install the package
          ansible.builtin.apt:
            deb: "/root/{{ package }}"
        - name: Ask again
          ansible.builtin.command:
            cmd: /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup status --json
          register: node_now
          changed_when: false
          failed_when: false
        - name: Join a Node that was installed before without a token
          ansible.builtin.command:
            cmd: >-
              /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup enroll
              --control-plane-url https://cp.example.com:8443 --token-file /root/polarstrike-token
          when: >-
            node_now.stdout is not search('"enrolled": *true')
      always:
        - name: Delete the token
          ansible.builtin.file:
            path: /root/polarstrike-token
            state: absent
```

For RPM, use `ansible.builtin.dnf` with the path of the file as `name`.

## Prepare an image

Never join a component inside an image: every copy would have the same identity. Prepare it instead: the program is in place, but it has no settings, no key and no name yet, and every copy gets its own.

The examples are for a Node:

{% tabs %}
{% tab title="Debian and Ubuntu" %}
```sh
sudo install -d -m 0755 /etc/polarstrike
sudo install -m 0600 /dev/null /etc/polarstrike/node.install
sudo tee /etc/polarstrike/node.install > /dev/null <<'END'
control_plane_url = "https://cp.example.com:8443"
prepare = true
END
sudo apt install ./polarstrike-node-suite-1.0.0-linux-amd64.deb
```
{% endtab %}
{% tab title="Red Hat, Fedora and SUSE" %}
```sh
sudo install -d -m 0755 /etc/polarstrike
sudo install -m 0600 /dev/null /etc/polarstrike/node.install
sudo tee /etc/polarstrike/node.install > /dev/null <<'END'
control_plane_url = "https://cp.example.com:8443"
prepare = true
END
sudo dnf install ./polarstrike-node-suite-1.0.0-linux-amd64.rpm
```

On SUSE, the last line is `sudo zypper install ./polarstrike-node-suite-1.0.0-linux-amd64.rpm`. [Import our key](../download-software.md#the-key-for-rpm-packages) first.
{% endtab %}
{% tab title="tar.gz" %}
```sh
sudo tar -xzf polarstrike-node-suite-1.0.0-linux-amd64.tar.gz -C /root --no-same-owner
sudo /root/polarstrike/setup.sh install --prepare --control-plane-url https://cp.example.com:8443
sudo rm -rf /root/polarstrike
```
{% endtab %}
{% tab title="MSI" %}
```powershell
(Start-Process msiexec.exe -Wait -PassThru -ArgumentList '/i polarstrike-node-suite-1.0.0-windows-amd64.msi /qn /norestart CONTROLPLANEURL=https://cp.example.com:8443 PREPARE=1').ExitCode
```
{% endtab %}
{% tab title="ZIP" %}
```powershell
$folder = "$env:ProgramFiles\PolarStrike\.setup"
Expand-Archive .\polarstrike-node-suite-1.0.0-windows-amd64.zip -DestinationPath $folder -Force
& "$folder\polarstrike\setup.cmd" install --prepare --control-plane-url https://cp.example.com:8443
Remove-Item -LiteralPath $folder -Recurse -Force
```
{% endtab %}
{% endtabs %}

Do you install into the folder of a system that does not run yet, for example with Kickstart, with autoinstall or in a `chroot`? Mount `/proc` there first. The component is then only prepared, also without `prepare = true`.

Setup keeps the address and every other value that you give here. Give no token: setup refuses it, because every copy would use the same one.

At the first start of each copy, run one command: `polarstrike-setup enroll` with a token for a Node or an Indexer, or `polarstrike-setup install` for a Control Plane. See [Join later](#join-later).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Setup refuses before it changes anything | A check failed. | Follow the sentence, then run the same command again. See [When setup refuses](repair-or-recover-an-installation.md#when-setup-refuses). |
| The page of the MSI does not go on | A value is missing: the address, the token or, for an Indexer, the fingerprint. | Enter all of them, or leave all empty and [join later](#join-later). |
| `dnf` does not install the file, because it has no signature or the key is missing | Your system asks for a signature for local files too, and does not know our key. | [Import our key](../download-software.md#the-key-for-rpm-packages), then run the command again. |
| Setup cannot reach the Control Plane | The address or the port is wrong, or a firewall is in between. With several addresses, none of them answered, and setup gives the reason for each. | Correct the address, or open port 8443 to the Control Plane, and for a Node also port 8453. The token is not used yet. |
| `apt`, `dnf` or `zypper` cannot reach its sources, and installs nothing | The host has no internet. The Node and the Keystone Scanner recommend Git, and the package manager wants to load it. | Install only our file: `sudo apt install --no-install-recommends ./FILE.deb`, `sudo dnf install --disablerepo='*' ./FILE.rpm` or `sudo zypper --no-refresh install --no-recommends ./FILE.rpm`. Keystone needs Git only for repositories that it reads by their address. |
| An Indexer in a container takes no records, and says that its folder is removed with the container | Everything that a container writes outside of a volume is lost with it, so an Indexer keeps no records there. | Give the container a volume for the data folder, then start it again. |
| The component is installed, but not joined | No token was given, or the Control Plane refused it. | Follow the sentence. Then [join it](#join-later). |
| Windows says only that the installation failed | An MSI without its window shows no reason. | [Show the reason](#when-an-msi-fails) and do what it says. |
| Setup says that the answer file has a mistake, and names a line | A text has no quotation marks, or an entry stands twice. | Correct the line, then run the command that is shown. See [The answer file](../reference/commands.md#the-answer-file). |
| The service no longer starts after SELinux labeled the disk anew | `/opt` is a link to another disk, for example to `/data/opt`, and SELinux does not know that programs lie there. | Run `sudo semanage fcontext -a -e /opt /data/opt`, then `sudo restorecon -R /data/opt`, and start the service. |
| Setup or the package says that the service is masked | Somebody switched it off with `systemctl mask`, so it must not start. | Run the command `systemctl unmask` that is shown, then install again. |
| The package says that the rules in `/usr/sbin/policy-rc.d` forbid it to start the service | A tool or an administrator does not let packages start services on this host. This counts for an update from the Console too. | Run the command that is shown when the service may start. Or let the script answer 0 for the names `polarstrike-*`, then every update starts its new version by itself. |
| `apt` or `dnf` ends with an error, and the package is unpacked | Setup could not finish. The sentence above the error says why. | Correct it and run the command that is shown with it. |

See [Repair or recover an installation](repair-or-recover-an-installation.md) for everything else.

## Next steps

- [Enroll a Node](enroll-a-node.md)
- [Enroll an Indexer](enroll-an-indexer.md)
- [Change an installed component](change-an-installation.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Commands and exit codes](../reference/commands.md)
- [Services, folders and ports](../reference/services-folders-and-ports.md)

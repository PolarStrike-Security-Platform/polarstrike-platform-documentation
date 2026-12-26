---
description: "Enroll hundreds or thousands of hosts as Nodes with one enrollment token: set the Node count, lifetime and allowed networks in Add Node, then deploy with Intune, Configuration Manager, Group Policy, an RMM tool, Ansible, cloud-init, SSH or a golden image."
tags: [Platform, Infrastructure, Nodes, Enrollment, Deployment]
publishedAt: "2026-12-11"
updatedAt: "2026-12-24"
---

# Deploy Nodes at scale

**Many hosts** in **Add Node** makes one enrollment token for many hosts. You set how many Nodes it enrolls, how long it lives and, if you want, the networks the hosts enroll from. Your deployment tool runs the same command on every host, and each host still enrolls as its own Node with its own identity certificate. A Node exists only once its host connects, exactly as for one host.

| You want to | Read |
| --- | --- |
| Make the token | [Create a token for many hosts](#create-a-token-for-many-hosts) |
| Run it from your tools | [Deploy with your tools](#deploy-with-your-tools) |
| Put the Node into an image | [Golden images and VDI](#golden-images-and-vdi) |
| Limit what a leaked token can do | [Keep the token safe](#keep-the-token-safe) |
| Follow the rollout | [Follow the rollout](#follow-the-rollout) |

## Before you begin

- A published Node Policy whose roles are all licensed. Every host the token enrolls runs this policy. See [Create and publish a Node Policy](publish-a-node-policy.md).
- A published Node package for the hosts' operating system. See [Publish installer artifacts](publish-installers.md).
- A License with room for the Nodes you add. A host over the limit is refused and the others carry on. See [Troubleshoot licensing](../troubleshooting/troubleshoot-licensing.md).
- A network path from every host to the Control Plane, on port 8443 and port 8453. See [How enrollment works](../concepts/how-enrollment-works.md).

## Create a token for many hosts

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-node-many-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-node-many.webp" alt="The Add Node sheet with Many hosts chosen, a count of 250 Nodes, a 30-day lifetime, one allowed network and the Generate enrollment token button"></picture><figcaption><p>Add Node: many hosts</p></figcaption></figure>

Open **Infrastructure**, **Nodes** and select **Add Node**. Choose the **Node policy** and, if you want, the **Node group** as for one host. See [Enroll a Node](enroll-a-node.md).

1. **Hosts**: choose **Many hosts**.
2. **Nodes this token enrolls**: the number of hosts you deploy to. Each host that enrolls takes one use. Allow for hosts you expect to add while the token lives, such as new instances of a scale set.
3. **Token lifetime**: 1, 7, 30, 90 or 365 days. A host that starts after the token ended needs a new token.
4. **Allowed networks (optional)**: one address or CIDR range per line, such as `10.20.0.0/16` or `2001:db8::/32`. A host enrolling from anywhere else is refused before it can take a use. Leave it empty to allow any address.
5. **Generate enrollment token**: creates the token once the fields are final. The sheet does not create it by itself in this mode.

While the token is live, these fields are fixed: changing them would make a second token while the first stays valid. To change them, revoke the token on **Enrollment Tokens** and generate a new one.

{% hint style="warning" %}
Closing the sheet does not withdraw a **Many hosts** token. It stays valid until it expires, enrolls its last Node or you revoke it on **Enrollment Tokens**. Revoke it as soon as the rollout is done. See [Manage enrollment and uninstall tokens](manage-tokens.md).
{% endhint %}

## Deploy with your tools

<figure><picture><source srcset="../.gitbook/assets/platform-ops-add-node-many-deploy-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-add-node-many-deploy.webp" alt="The lower part of the Add Node sheet for many hosts: the deployment guides for each tool with the command to copy, and the count of Nodes enrolled so far"></picture><figcaption><p>Add Node: deployment guides and progress</p></figcaption></figure>

1. **The guides**: one for each tool, for the operating system and package you chose. Change **Operating system** or **Package** above to see the others. Changing them does not create a new token.
2. **Copy command**: copies the guide's command, filled in with the addresses of your Control Planes and the token. The token decides the Node Policy.
3. **Nodes enrolled**: the count of Nodes the token enrolled, out of its total, and how many of them are active.
4. **Close**: closes the sheet. The token stays valid.

The token itself sits under **Show enrollment token**, above the guides, and shows only while the sheet is open. Every guide's command already includes it. Every guide except the MSI and the golden image runs the same installation as the command for one host: it downloads the package that this Control Plane serves, checks its fingerprint and enrolls the host. A host whose Node has joined is left alone, so a guide can run again, or at every start.

Every guide brings the certificate authority of the Control Plane with it, except the golden image from a ZIP, a DEB, an RPM or a tar.gz. When your Control Plane has a private authority, download its file in the sheet and put it into such an image first:

| System | Where the file goes |
| --- | --- |
| Windows | `C:\Program Files\PolarStrike\enrollment-ca.pem` |
| Linux | `/etc/polarstrike/enrollment-ca.pem` |

### Windows: Intune, Configuration Manager, Group Policy (MSI)

With the **MSI installer** package, the guide has a script and the command that runs it. Save the script as `polarstrike-node.ps1` in the folder of the MSI. It writes the token and the certificate authority into a folder that only administrators can open, installs the MSI without questions, waits for it and deletes that folder. It ends with 0, or with 3010 when Windows must restart. To set more, add a property to the script, for example `NAME`. See [Setup options](../reference/commands.md#setup-options).

- **Intune**: wrap the folder with the MSI and the script as a Win32 app. The second command of the guide is its install command.
- **Configuration Manager**: use the second command as the deployment type's installation program.
- **Group Policy**: run the script as a computer startup script, from a share that the computers can read. Group Policy software installation cannot pass these values.

For the detection rule, look for **PolarStrike Node** in this version **or newer**. The Console can update the Node later, and a rule for exactly this version would install the old one again.

A Node that has joined keeps its enrollment, so running the script again on that host changes nothing. The script holds the token: let only administrators and the computers read it, and revoke the token when the rollout is done.

### Windows: Intune scripts, Configuration Manager, RMM tools, Group Policy (ZIP)

With the **ZIP archive** package, the guide is a PowerShell script that installs and enrolls each host once. Run it with system rights:

- **Intune**: **Devices**, **Scripts**, as a Windows PowerShell script in 64-bit PowerShell.
- **Configuration Manager**: under **Scripts**, run on a collection.
- **RMM tools**: as SYSTEM on the target group.
- **Group Policy**: as a computer startup script.

### Linux: Ansible

The guide is a play for the inventory group `polarstrike_nodes`. Save it as `polarstrike-node.yml` and run `ansible-playbook -i <inventory> polarstrike-node.yml`. The play asks each host for its state first and sends the token only to hosts that have not joined. `no_log` keeps the token out of Ansible's output.

### Linux: cloud instances (cloud-init)

The guide is `#cloud-config` user data that enrolls each new instance on its first boot. Put it in the launch template, scale set or instance group. User data stays readable through the instance metadata service, so name the instance networks under **Allowed networks** and keep the lifetime short.

### Linux: SSH

For a few hosts. Write their names into `hosts.txt`, one in each line, and run the guide on your own computer. It goes through the hosts one at a time and names each host that did not join, so you can run it again for those. Each host needs `sudo` without a password, or connect as root and drop `sudo`. For hundreds of hosts, use Ansible or your configuration management tool.

### Golden images and VDI

Install the Node in the image, but never enroll it there: every clone would have the same identity. The guide has two commands:

- **In the image**: prepares the Node. The program is in place, but it has no settings, no key and no name yet.
- **On the first boot of each clone**: enrolls the clone, so it gets its own identity. Run it from cloud-init, Intune or Autopilot, a startup script or your RMM tool.

Desktops that reset at each sign-in would enroll again every time. Install the Node on the hosts that persist.

## Keep the token safe

Anyone who can read the deployment, such as an Intune assignment, a playbook or user data, can enroll Nodes until the token ends. Limit what that is worth:

| Control | What it does |
| --- | --- |
| **Nodes this token enrolls** | Caps the Nodes the token can ever add. Set it to the hosts you deploy to. |
| **Token lifetime** | Ends the token after the rollout window. |
| **Allowed networks** | Refuses hosts outside your networks before they take a use. |
| **Revoke** on **Enrollment Tokens** | Ends the token at once. Nodes it already enrolled keep their identities. |

The token only enrolls: each Node then proves who it is with its own certificate, and revoking one Node does not affect the others.

## Follow the rollout

While the sheet is open it counts the Nodes the token enrolled. When every use has enrolled, it shows **Nodes enrolled!**. After you close it, follow the rollout on the **Nodes** list, which shows each Node as it connects, and on **Enrollment Tokens**, whose **Uses** column counts the hosts the token admitted.

## Who can do what

| You want to | Permission |
| --- | --- |
| Create a token for many hosts | `nodes:manage` |
| Revoke it | `nodes:manage` |
| See the Nodes it enrolled | `nodes:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Generate enrollment token** cannot be selected | A field is not valid, or you lack `nodes:manage`. The tooltip says which. | Fix the field, or ask an administrator. |
| A host says that the Control Plane did not accept the token | The token expired, was revoked or is used up, or the host enrolls from outside **Allowed networks**. The host is not told which. | Check the host's address against the networks you set, and the token on **Enrollment Tokens**. Then run the guide again, with a new token when the old one ended. |
| The MSI ends with 1603 | The installation failed and the host is as before. | [Show the reason](install-by-hand.md#when-an-msi-fails). It is in the log of Windows Installer, for a tool that runs as `SYSTEM` in `C:\Windows\Temp`. |
| A host says that the certificate of the Control Plane is not trusted | The Control Plane has a private authority and its file is not in the image. | Put the file at the path under [Deploy with your tools](#deploy-with-your-tools). |
| A host says that the license of the platform does not allow this Node | A role of its Node Policy belongs to a technology that the License does not include. | Extend the License, or take the role out of the Node Policy, then run the same command on that host again. |
| "This token expired." with the enrolled count | The rollout outlived the token. | Select **New token** and deploy it to the hosts that are missing. |
| Two hosts show as one Node | They were cloned from an image with an enrolled Node. | Revoke the Node, remove the Node from the image, and enroll each host on first boot. |

See [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md) for every state the sheet shows.

## Next steps

- [Manage enrollment and uninstall tokens](manage-tokens.md)
- [Install by hand](install-by-hand.md)
- [Manage a Node](manage-a-node.md)
- [Group Nodes](group-nodes.md)

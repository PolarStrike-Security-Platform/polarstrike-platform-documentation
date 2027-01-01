---
description: "Understand how a Node or an Indexer joins the Control Plane with an enrollment token, how one token can enroll many hosts, and why a record exists only once its host connects."
tags: [Platform, Enrollment, Nodes, Indexers]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# How enrollment works

Enrollment turns a host into a Node or an Indexer that the Control Plane trusts. The Console never creates the record in advance: the record appears only when the host connects with its enrollment token. So a list of Nodes or Indexers never holds a host that has not really joined.

1. **Open the sheet.** Select **Add Node** on **Infrastructure**, **Nodes**, or **Add Indexer** on **Infrastructure**, **Indexers**, and make the choices the sheet asks for.
2. **Token issued.** For one host, the sheet creates a one-time token as soon as those choices are made; change one of them and it creates a new token. For many hosts, you set how many Nodes the token enrolls and for how long, then generate it.
3. **Run the command.** Copy the join command the sheet shows and run it on the host.
4. **Host enrolls.** The host shows the token once and gets an identity certificate of its own. From then on it proves who it is with that certificate, not with the token. An Indexer gets its certificate when the Control Plane calls it for the first time.
5. **First sign of life.** A Node reports in, and the Control Plane calls an Indexer. The sheet confirms the connection and the Node or Indexer appears in its list.

## The enrollment token

| | Node, one host | Node, many hosts | Indexer |
| --- | --- | --- | --- |
| What it is bound to | The Node Policy, its roles and the Node group. Nobody has to name the policy on the host | The Node Policy, its roles, the Node group and, if you name them, the networks hosts may enroll from | Whether the Indexer is for Atlas or for Forecast, and whether it takes new records or keeps a copy |
| How long it lives | 1 hour | 1, 7, 30, 90 or 365 days | 1 hour |
| How many times it works | Once | Once per Node, up to the count you set | Once |
| If you close the sheet before the hosts connect | The token is withdrawn | The token stays valid until it expires, is used up or is revoked | The token is withdrawn |

The sheet shows the token once, inside the join command. The Console never keeps it in the browser and forgets it when the sheet closes. A one-host token enrolls one host: open the sheet again for the next. A many-hosts token goes into your deployment tool and every host it reaches enrolls as its own Node with its own identity. A host enrolling from outside the token's networks is refused before it can use the token. See [Deploy Nodes at scale](../infrastructure/deploy-nodes-at-scale.md).

## The join command

The sheet writes the command for the operating system and installer you choose:

- **Linux:** run it in a root shell.
- **Windows:** run it in PowerShell as Administrator.
- **Windows installer (MSI):** the sheet lists the values for the page **Connect to the Control Plane** of the installer. You type the address and the token there. The file of a private certificate authority is chosen with a button in the dialog of Windows and never typed. Under the values the sheet shows a command that installs the MSI without questions. See [Install an MSI](../infrastructure/install-by-hand.md#install-an-msi).

The join command does the same on both systems. It brings the certificate authority of the Control Plane with it, and the one of your company when the Console has [your own certificate](../infrastructure/install-the-control-plane.md#use-your-own-certificate). So the first connection is already checked. It downloads the package into a folder that only administrators can open, checks that it is the expected file, and lets setup install the package and enroll the host. The token is never a part of the command line of a program, and nothing of it stays on the host. If the package has changed since the command was written, it stops and asks you to copy a new one.

Run it again whenever something interrupted it. On a host that has joined it changes nothing.

When your deployment has [several Control Planes](../infrastructure/control-planes.md), the command names all of them. A host asks the next one when one does not answer, for the download, for the enrollment and afterwards. It takes only one identity, however often it has to ask.

While it waits, the sheet reads **Waiting for Node to connect…**, or **Waiting for the Atlas Indexer to connect…** for an Indexer. It reports success only when the Control Plane has seen both the new identity and a first sign of life from it.

## The network path

A Node opens the connection to the Control Plane itself. An Indexer does so once, to join. From then on the Control Plane calls the Indexer. Nothing connects to a Node, except AI applications and gateways to the ports of the roles `gateway` and `engine`.

| From | To | Port | For |
| --- | --- | --- | --- |
| Node, Indexer | Control Plane | 8443 | The download and the enrollment |
| Node | Control Plane | 8453 | Everything after the enrollment, with the identity of the host |
| Node, every Control Plane, other Atlas Indexers | Atlas Indexer | 8444 | Telemetry, searches, settings, health and copies |
| Node, every Control Plane, other Forecast Indexers | Forecast Indexer | 8445 | Records, searches, settings, health and copies |

A host that cannot download from the Control Plane can still join. Copy the package to it and see [Install by hand](../infrastructure/install-by-hand.md). Every port is in [Services, folders and ports](../reference/services-folders-and-ports.md#ports).

## After enrollment

| What happens | What it means |
| --- | --- |
| The identity is renewed | A Node and an Indexer renew their certificate by themselves before it expires. **Renewal overdue** marks a Node that is late. |
| **Rotate identity** | Gives a Node a new identity. |
| **Revoke access** | Ends the access of a Node to the Control Plane. The host keeps running and has to [join again](../infrastructure/change-an-installation.md#join-again), with a new token, to come back. |
| **Remove** | Takes an Indexer out of the platform for good. See [Remove an Indexer](../infrastructure/manage-an-indexer.md#remove-an-indexer). |
| Uninstall under Tamper Protection | Needs an uninstall token. See [Manage enrollment and uninstall tokens](../infrastructure/manage-tokens.md). |

## Next steps

- [Enroll a Node](../infrastructure/enroll-a-node.md)
- [Deploy Nodes at scale](../infrastructure/deploy-nodes-at-scale.md)
- [Enroll an Indexer](../infrastructure/enroll-an-indexer.md)
- [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md)

---
description: "Check what a deployment needs before you set up the platform: hosts, systems and ports, the Control Plane, a License, email and installers, and who does what."
tags: [Platform, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Before you begin

Check your hosts and make a few decisions before you install the Control Plane and follow [Getting started](getting-started.md).

## What the deployment needs

| You need | Why | Read |
| --- | --- | --- |
| A Control Plane | Everything else is managed from it. Download it from PolarStrike Cloud, check the file and install it. | [Download the software](download-software.md), [Install the Control Plane](infrastructure/install-the-control-plane.md) |
| A browser that reaches the Control Plane | The Console, the API and the API reference are all served from the Control Plane's own address. | [API reference](reference/api.md) |
| A network path from each host to the Control Plane | Every Node host must reach ports 8443 and 8453 of the Control Plane. An Indexer host must reach port 8443 to join. Every Control Plane, the Nodes and the other Indexers must reach the port of the Indexer. | [Ports](reference/services-folders-and-ports.md#ports) |
| A License, or a plan for the trial | A new deployment runs a 28-day built-in trial. To go on afterwards, get your organization's License from PolarStrike Cloud. | [Licensing states](concepts/licensing-states.md) |
| A mail server, Amazon SES or Gmail | Invitations, password reset links, emailed sign-in codes and email notifications need it. | [Configure email delivery](administration/configure-smtp.md) |
| Published installers | **Add Node** and **Add Indexer** offer only releases that are published on the Control Plane and signed by PolarStrike. | [Publish installer artifacts](infrastructure/publish-installers.md) |

## The hosts

Every component is for 64-bit computers with an Intel or AMD processor. Setup checks a host first and changes nothing when something is missing.

| | What a host needs |
| --- | --- |
| Windows | Windows 10 or 11, or Windows Server 2019 or newer |
| Linux | `systemd` 239 or newer and `glibc` 2.28 or newer: Red Hat Enterprise Linux 8, Debian 11, Ubuntu 20.04, SUSE Linux Enterprise Server 15 SP3, Amazon Linux 2023, and every newer version of them. Amazon Linux 2 is too old |
| Rights | Administrator on Windows, `root` on Linux, for the installation |
| Disk | Room for the package and its files, and 512 MB more. Setup measures it. An Indexer needs room for the data it stores, best on a drive of its own |
| Clock | The right time. Certificates are refused when the clock is wrong |
| Name | A name or an address for the Control Plane and each Indexer that the other hosts can reach |

| Component | Ports that other computers must reach |
| --- | --- |
| Control Plane | 8443 and 8453 |
| Atlas Indexer | 8444 |
| Forecast Indexer | 8445 |
| Node | None, unless its Node Policy makes it a gateway or an engine |

An Atlas Indexer, a Forecast Indexer and a Node can share one host. Each Indexer plans with the whole computer, so [give each one its part](infrastructure/change-an-installation.md#change-a-name-or-a-port) when two share it. Give the Control Plane a host of its own. The Control Plane brings its database, so you need no database server. To use yours, see [Use your own PostgreSQL](infrastructure/install-the-control-plane.md#use-your-own-postgresql).

To scan an IBM Db2, IBM Informix or Oracle database with Keystone, install the client of its vendor on the host that scans. To scan repositories by their address, install Git there. Our packages contain neither. See [Install what some scans need](/docs/keystone/scanning-fabric/configure-scanner-nodes.md#install-what-some-scans-need).

## Who does what

| Work | Where it happens | Usually done by |
| --- | --- | --- |
| The first administrator, deployment configuration, the License, email delivery, software, creating and deleting tenants | **Platform administration** | Someone with the built-in **Platform administrator** role |
| Users, groups, roles, identity providers, API keys, Nodes and Indexers of one tenant | Inside that tenant | A tenant administrator: someone with the built-in **Tenant administrator** role |
| Notifications, approvals, your own account, Vela | Inside your tenant | Everyone |

A permission names one thing a person may do, written as an area and an action, for example `nodes:manage`. The Console hides what you may not use, and the Control Plane refuses an action you are not allowed to take. See [Permissions](reference/permissions.md) and [Tenants and scopes](concepts/realms-and-scopes.md).

## Next steps

- [Install the Control Plane](infrastructure/install-the-control-plane.md)
- [Back up, restore and move a component](infrastructure/back-up-and-move.md)
- [Getting started](getting-started.md)
- [Create the first administrator](account/create-the-first-administrator.md)
- [Console layout and navigation](concepts/console-layout.md)

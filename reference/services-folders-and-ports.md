---
description: "Every service, account, folder, port and log of the Control Plane, the Atlas and Forecast Indexers, the Node and the Keystone Scanner, with the names of their packages."
tags: [Platform, Reference, Installation, Network]
publishedAt: "2026-12-23"
updatedAt: "2026-12-24"
---

# Services, folders and ports

What the five components of the PolarStrike Security Platform put on a computer. Use this page to open a firewall, to recognize a package, or to find a log.

| You want to | Read |
| --- | --- |
| Recognize a package or an installed component | [Components and packages](#components-and-packages) |
| Know which service runs, and as whom | [Services and accounts](#services-and-accounts) |
| Find settings, data and logs | [Folders](#folders) |
| Open a firewall | [Ports](#ports) |
| Know what updates a component | [The update service](#the-update-service) |
| Find a log | [Logs](#logs) |
| Use a command, an option or an exit code | [Commands and exit codes](commands.md) |

In the tables, `<home>` is the installation folder of a component. The installation folders are fixed. Only the data can lie somewhere else.

## Components and packages

| Component | Name in commands and files | What it does |
| --- | --- | --- |
| Control Plane | `control-plane` | Holds the Console, the API and all settings |
| Atlas Indexer | `atlas-indexer` | Stores and searches the Indexes of Atlas |
| Forecast Indexer | `forecast-indexer` | Stores and searches the Indexes of Forecast |
| Node | `node` | Runs the roles of its Node Policy on a host |
| Keystone Scanner | `keystone-scanner` | Scans source code when a person or a pipeline starts it |

A computer holds each component at most once. An Atlas Indexer, a Forecast Indexer and a Node can run beside each other.

A file is named `polarstrike-<component>-suite-<version>-<system>-amd64.<ending>`, for example `polarstrike-atlas-indexer-suite-1.0.0-linux-amd64.deb`. The Keystone Scanner leaves out `suite`. The system is `windows` or `linux`. The ending is `msi`, `zip`, `deb`, `rpm` or `tar.gz`.

| Component | Name in the list of Windows apps | UpgradeCode of the MSI | Name for `apt`, `dnf` and `zypper` |
| --- | --- | --- | --- |
| Control Plane | PolarStrike Control Plane | `{C7547755-42B9-8C15-8059-F4CC197E5BD2}` | `polarstrike-control-plane+suite` |
| Atlas Indexer | PolarStrike Atlas Indexer | `{E8594DC6-BD21-8EFF-9C09-DF827469D76F}` | `polarstrike-atlas-indexer+suite` |
| Forecast Indexer | PolarStrike Forecast Indexer | `{6C338842-9176-8F6B-A3FA-AC36EA264ECD}` | `polarstrike-forecast-indexer+suite` |
| Node | PolarStrike Node | `{4C5609EF-ADAB-86D4-9CB0-4E643E85DC2C}` | `polarstrike-node+suite` |
| Keystone Scanner | PolarStrike Keystone Scanner | `{32961E24-7594-8491-B739-F7C224D3CC2D}` | `polarstrike-keystone-scanner` |

The UpgradeCode stays the same in every version. A deployment tool can use it to find an installed component.

### Signatures

| File | How it is signed |
| --- | --- |
| MSI, and every program and library of ours on Windows | Windows shows the signature in the properties of the file |
| RPM | The signature is in the package. `rpm`, `dnf` and `zypper` check it on a host that [has our key](../download-software.md#the-key-for-rpm-packages). The signed release record covers the file too, as in the next row |
| DEB, ZIP, tar.gz | The signed release record that comes with the file. The Control Plane and the join command check it. See [Check the file](../download-software.md#check-the-file) |

## Services and accounts

The service starts with the computer, and starts again when it ends unexpectedly. The Keystone Scanner has no service: it runs as the person who starts it.

### Windows

| Component | Service | Account | Extra rights |
| --- | --- | --- | --- |
| Control Plane | `polarstrike-control-plane` | `NT SERVICE\polarstrike-control-plane` | None |
| Database of the Control Plane | `polarstrike-database` | `NT SERVICE\polarstrike-database` | None |
| Atlas Indexer | `polarstrike-atlas-indexer` | `NT SERVICE\polarstrike-atlas-indexer` | None |
| Forecast Indexer | `polarstrike-forecast-indexer` | `NT SERVICE\polarstrike-forecast-indexer` | None |
| Node | `polarstrike-node` | `LocalSystem`, but only with the rights in the next column | Read the security event log (`SeSecurityPrivilege`), read every file (`SeBackupPrivilege`), pass through folders (`SeChangeNotifyPrivilege`) |
| Update service | `polarstrike-updater` | `LocalSystem` | Installs packages |

Windows makes the `NT SERVICE` accounts by itself, and they have no password. To use your own account, give setup the option `--service-account` or the MSI property `SERVICEACCOUNT`:

- A group managed service account, such as `EXAMPLE\polarstrike$`. The computer must be allowed to use it.
- For a Node that must not run as `LocalSystem`, `NT SERVICE\polarstrike-node`. Then it reads only what you give this account rights to.

Every account needs the right **Log on as a service**. Windows gives it to `NT SERVICE\ALL SERVICES` by default. When a Group Policy sets **Log on as a service**, add `NT SERVICE\ALL SERVICES` or your own account to it. Setup checks this first and changes nothing when the right is missing.

### Linux

| Component | Service | User and group | Extra rights |
| --- | --- | --- | --- |
| Control Plane | `polarstrike-control-plane` | `polarstrike-control-plane` | Ports below 1024 (`CAP_NET_BIND_SERVICE`) |
| Database of the Control Plane | `polarstrike-database` | `polarstrike-database` | None |
| Atlas Indexer | `polarstrike-atlas-indexer` | `polarstrike-atlas-indexer` | None |
| Forecast Indexer | `polarstrike-forecast-indexer` | `polarstrike-forecast-indexer` | None |
| Node | `polarstrike-node` | `polarstrike-node` | Read every file (`CAP_DAC_READ_SEARCH`), ports below 1024 (`CAP_NET_BIND_SERVICE`) |
| Update service | `polarstrike-updater` | `root` | Installs packages |

Setup makes these users. Nobody can sign in with them. To use an existing system user, give setup the option `--service-account`.

## Folders

| Component | `<home>` on Windows | `<home>` on Linux |
| --- | --- | --- |
| Control Plane | `C:\Program Files\PolarStrike\Suite\ControlPlane` | `/opt/PolarStrike/Suite/ControlPlane` |
| Atlas Indexer | `C:\Program Files\PolarStrike\Suite\AtlasIndexer` | `/opt/PolarStrike/Suite/AtlasIndexer` |
| Forecast Indexer | `C:\Program Files\PolarStrike\Suite\ForecastIndexer` | `/opt/PolarStrike/Suite/ForecastIndexer` |
| Node | `C:\Program Files\PolarStrike\Suite\Node` | `/opt/PolarStrike/Suite/Node` |
| Keystone Scanner | `C:\Program Files\PolarStrike\KeystoneScanner` | `/opt/PolarStrike/KeystoneScanner` |

Inside the folder of a component with a service:

| Place | What is there | Who may read | Who may write |
| --- | --- | --- | --- |
| `current` | The version that runs. Its programs are in `current/bin` | Everybody | Administrators |
| `releases` | This version and the one before | Everybody | Administrators |
| `etc` | Settings, certificates and keys | Administrators and the service | Administrators and the service |
| `var/lib` | Data. For an Indexer also its key | Administrators and the service | Administrators and the service |
| `var/spool` | Telemetry of a Node that waits for its Indexer | Administrators and the service | Administrators and the service |
| `var/log` | Logs. On Linux the system journal has them too | Administrators and the service | Administrators and the service |
| `.installer` | The records of setup and its log `installation.log` | Administrators | Administrators |

On Linux, an administrator is `root`. A service can change neither its own programs nor the records of setup.

The database of the Control Plane has the same folders below `<home>/database`. The Control Plane also reads `database/var/address`, with the address and the certificate for its connection, and `database/var/log`. Whoever may read `database/var/address` may change everything in the database. `database/var/deployment` has the key with which this host proves itself to the other Control Planes, and only the service of the database may read it. With your own PostgreSQL the folder holds only the programs, and the service is switched off.

| Component | Program | Settings file |
| --- | --- | --- |
| Control Plane | `polarstrike-control-plane` | `<home>/etc/control-plane.toml` |
| Database of the Control Plane | `polarstrike-database` in `<home>/database/current/bin` | `<home>/database/etc/polarstrike-database.toml` |
| Atlas Indexer | `polarstrike-indexer` | `<home>/etc/polarstrike-indexer.toml` |
| Forecast Indexer | `polarstrike-indexer` | `<home>/etc/polarstrike-indexer.toml` |
| Node | `polarstrike-node` | `<home>/etc/polarstrike-node.toml` |
| Keystone Scanner | `keystone-scanner` in `<home>/bin` | Windows: `<home>\etc\config.toml`. Linux: `/etc/polarstrike/keystone-scanner.toml`. You write it when you want one |

The other programs are in `<home>/current/bin`. The program of the Keystone Scanner can be called from every folder: the MSI puts it into the `PATH`, and the DEB and RPM packages make a link in `/usr/bin`. An unpacked ZIP or tar.gz has neither. What the programs can do is in [Commands and exit codes](commands.md).

### Data on another drive

Give `--data-dir` at the first installation. See [Setup options](commands.md#setup-options). On Windows, look first [how large the drive can become](../infrastructure/plan-your-indexers.md#how-large-a-windows-drive-can-become). Setup makes its own folder below the one you name:

| You give | The Atlas Indexer uses |
| --- | --- |
| `D:\Data` | `D:\Data\PolarStrike\Suite\AtlasIndexer` |
| `/srv/data` | `/srv/data/PolarStrike/Suite/AtlasIndexer` |

An Indexer keeps its records and its key there. A Control Plane keeps its database, its own events and the published packages there. Its settings, and the settings and keys of a Control Plane, stay in the installation folder, so a [backup](../infrastructure/back-up-and-move.md) needs both.

Two components can share one drive. The folder must be on a drive of this computer and must not be a link. On Linux it must not be in `/tmp` or `/var/tmp`, because the system deletes files there. Others may be able to create files beside it, but not to delete or take over the folder. Setup does not move data later. See [Move the data to another drive](../infrastructure/back-up-and-move.md#move-the-data-to-another-drive).

The Node has no such option. The folder for its waiting logs is set on the page of the Node. See [When logs wait on a Node](../infrastructure/manage-a-node.md#when-logs-wait-on-a-node).

## Ports

| Component | Port | Listens on | Who connects | Firewall |
| --- | --- | --- | --- | --- |
| Control Plane | 8443, HTTPS | All addresses | People and the API, and Nodes and Indexers that join | Must be open |
| Control Plane | 8453, HTTPS with a client certificate | All addresses | Nodes that have joined, and other Control Planes | Must be open |
| Control Plane | 8090, HTTP | This computer only | Health checks. A [proxy](../infrastructure/install-the-control-plane.md#put-a-proxy-in-front-of-the-console) that you name can reach it from the network | Stays closed |
| Web server of the Console | 8100, HTTPS with a client certificate | This computer only | The Control Plane, which passes on the pages | Stays closed |
| Database of the Control Plane | 5433, TLS with a client certificate | This computer only | The Control Plane | Stays closed |
| Database of the Control Plane | 5434, TLS with a client certificate | This computer only | Its own service, which leads the connections on | Stays closed |
| Database of the Control Plane | 8454, TLS with a client certificate | All addresses, as long as there is more than one Control Plane | The other Control Planes | Open it between the hosts of your Control Planes. Where it is closed, port 8453 carries the same connection |
| Atlas Indexer | 8444, gRPC with certificates on both sides | All addresses | Control Plane, Nodes and other Indexers | Must be open |
| Forecast Indexer | 8445, gRPC with certificates on both sides | All addresses | Control Plane, Nodes and other Indexers | Must be open |
| Node | 8092, HTTP | This computer only | Health checks | Stays closed |
| Node with the role `gateway` | 11435, or the port in the Node Policy | As the Node Policy says | AI applications | Open it for your applications |
| Node with the role `engine` | 8081, HTTPS with a client certificate, or the port in the Node Policy | As the Node Policy says | Gateways | Open it for your gateways |

When another program already uses a port that only this computer needs, setup takes another number at the first installation and says so. A port that must be open stays as it is: setup refuses, and you choose another one with `--listen` or `--machine-listen`. Port 8454 is the same on every Control Plane, so end the other program there.

The Keystone Scanner and the update service open no port. Who proves what on each connection is in [Connections between components](connections-between-components.md).

A Node and the Keystone Scanner always start the connection to the Control Plane, so their hosts need a way out to it, and to every one when you have several. A Node also connects to the Indexers it sends Telemetry to. An Indexer needs a way out to the Control Plane only while it joins and when it is uninstalled. Every Control Plane needs a way to the port of every Indexer.

| System | Who opens the port |
| --- | --- |
| Windows | Setup opens the ports in the table that must be open, or the ones you chose in their place, for the program of this component only. `--no-firewall` or `FIREWALL=0` leaves the firewall alone. When you change a port later, open it yourself. |
| Linux | You. Setup shows the command for the firewall it finds, and changes nothing. |

The ports of a gateway and an engine come from the Node Policy, so setup never opens them.

## The update service

The first component with a service brings the update service **PolarStrike Updater**, and removing the last one takes it away. It installs the updates that the Control Plane orders, for all components on the computer, one at a time. It also finishes an installation that a power cut interrupted.

| | Windows | Linux |
| --- | --- | --- |
| Service | `polarstrike-updater` | `polarstrike-updater` |
| Program | `C:\Program Files\PolarStrike\Updater\current\bin\polarstrike-setup.exe` | `/opt/PolarStrike/Updater/current/bin/polarstrike-setup` |
| Data | `C:\Program Files\PolarStrike\Updater\var` | `/var/lib/polarstrike-updater` |
| Log | In the data folder | `/var/log/polarstrike-updater`, and the journal |
| How components reach it | The pipe `\\.\pipe\ProtectedPrefix\Administrators\polarstrike-updater` | The socket `/run/polarstrike-updater/updater.sock` |

The Keystone Scanner has no connection to it. Update the scanner on its computer with its package, the way it was installed.

## Logs

| What you look for | Where |
| --- | --- |
| An installation, an update or a removal | `<home>/.installer/installation.log`. A first installation that setup refused has no log: the reason is in the terminal, or in the log of the MSI |
| An MSI | `%TEMP%\MSI*.LOG` of the person who installed it, `C:\Windows\Temp` for a tool that runs as `SYSTEM`, or the file you give with `/l*v`. See [When an MSI fails](../infrastructure/install-by-hand.md#when-an-msi-fails) |
| A running service on Windows | The newest file in `<home>\var\log`. A service that does not start also writes the reason to `start-failure.txt` there, and to the event log |
| A running service on Linux | `journalctl -u <service>`, or the newest file in `<home>/var/log` |
| The database of the Control Plane | The newest file in `<home>/database/var/log`. The Control Plane sends these records to the Index `internal` too |
| An update from the Console | The log of the [update service](#the-update-service) |

No log holds a token, a password or the setup code.

## Next steps

- [Commands and exit codes](commands.md)
- [Install the Control Plane](../infrastructure/install-the-control-plane.md)
- [Install a component by hand](../infrastructure/install-by-hand.md)
- [Change an installed component](../infrastructure/change-an-installation.md)
- [Repair or recover an installation](../infrastructure/repair-or-recover-an-installation.md)
- [Remove software from a host](../infrastructure/remove-software.md)

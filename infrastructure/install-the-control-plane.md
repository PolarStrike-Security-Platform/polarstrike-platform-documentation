---
description: "Install the Control Plane on Windows or Linux with an MSI, a ZIP, a DEB, an RPM or a tar.gz, open the Console with the setup code, and use your own name, ports, certificate or PostgreSQL when you want to."
tags: [Platform, Infrastructure, Installation, Control Plane]
publishedAt: "2026-12-23"
updatedAt: "2027-01-01"
---

# Install the Control Plane

The Control Plane is the first component you install. It brings the Console, the API and its database, and its services start at the end of the installation. Then you open the Console, enter the setup code and create the first administrator.

| You want to | Read |
| --- | --- |
| Install it on a new host | [Install the package](#install-the-package) |
| Open it for the first time | [Open the Console](#open-the-console) |
| Decide under which name people open it | [Choose the name of the platform](#choose-the-name-of-the-platform) |
| Say where the daily backup goes, and keep the recovery code | [Choose the place for the backup](#choose-the-place-for-the-backup) |
| Use your own ports, data drive or database | [Choose your own settings](#choose-your-own-settings) |
| Avoid the certificate warning | [Make browsers trust it](#make-browsers-trust-it) |
| Use a certificate of your own | [Use your own certificate](#use-your-own-certificate) |
| Reach the Console through a proxy | [Put a proxy in front of the Console](#put-a-proxy-in-front-of-the-console) |
| Put it on a host without starting it, for a backup that you restore there | [Install without starting](#install-without-starting) |
| Add another one to the same platform | [Several Control Planes](control-planes.md#add-a-control-plane) |
| Link it to a main deployment | [Link a deployment](link-a-deployment.md) |
| Change a name or a port later | [Change an installed component](change-an-installation.md) |

## Before you begin

- A host that meets the [requirements](../before-you-begin.md#the-hosts), and Administrator or `root` rights on it.
- The package for its system. See [Download the software](../download-software.md) and check the file there.
- A [name for the platform](#choose-the-name-of-the-platform), such as `security.example.com`, that your DNS leads to this host.
- A [folder for the daily backup](#choose-the-place-for-the-backup) on another computer, or at least on another disk. You can choose it later, and until then there is no backup.
- Free ports 8443 and 8453, which other computers can reach, and 8454 for further Control Planes. Four more ports are only for the computer itself. When another program uses one of these four, setup takes another number and says so. See [Ports](../reference/services-folders-and-ports.md#ports).

Setup checks all of this first. When something is missing it says what, and changes nothing. See [When setup refuses](repair-or-recover-an-installation.md#when-setup-refuses).

## Install the package

Run the command in the folder with the file, with its version in place of `1.0.0`. The ZIP and the tar.gz are for a host where you want no MSI, or that has none of these package managers.

{% tabs %}
{% tab title="Debian and Ubuntu" %}
```sh
sudo apt install ./polarstrike-control-plane-suite-1.0.0-linux-amd64.deb
```
{% endtab %}
{% tab title="Red Hat and Fedora" %}
```sh
sudo dnf install ./polarstrike-control-plane-suite-1.0.0-linux-amd64.rpm
```
{% endtab %}
{% tab title="SUSE" %}
```sh
sudo zypper install ./polarstrike-control-plane-suite-1.0.0-linux-amd64.rpm
```

`zypper` checks the signature of the package. So [import our key](../download-software.md#the-key-for-rpm-packages) first, once on each host.
{% endtab %}
{% tab title="tar.gz" %}
```sh
sudo tar -xzf polarstrike-control-plane-suite-1.0.0-linux-amd64.tar.gz -C /root --no-same-owner
sudo /root/polarstrike/setup.sh install
sudo rm -rf /root/polarstrike
```
{% endtab %}
{% tab title="Windows, MSI" %}
Open the MSI and follow it. Or install it without questions, in PowerShell as Administrator:

```powershell
(Start-Process msiexec.exe -Wait -PassThru -ArgumentList '/i polarstrike-control-plane-suite-1.0.0-windows-amd64.msi /qn /norestart').ExitCode
```

It prints 0 when it is done, or 3010 when it is done and Windows must restart. Every other number is a failure. See [When an MSI fails](install-by-hand.md#when-an-msi-fails).
{% endtab %}
{% tab title="Windows, ZIP" %}
In PowerShell as Administrator:

```powershell
$folder = "$env:ProgramFiles\PolarStrike\.setup"
Expand-Archive .\polarstrike-control-plane-suite-1.0.0-windows-amd64.zip -DestinationPath $folder -Force
& "$folder\polarstrike\setup.cmd" install
Remove-Item -LiteralPath $folder -Recurse -Force
```
{% endtab %}
{% endtabs %}

Some ways of installing ask for the most important values, and every question can stay without an answer:

| You use | It asks for |
| --- | --- |
| The ZIP or the tar.gz, in a terminal | The name of the platform and the folder for the backup. Then it shows the recovery code |
| The MSI with its windows | The name of the platform and the folder for the backup, on the page **Name and backup of the platform**. You type the name, and you choose the folder with **Choose backup folder...**. See [Choose the place for the backup](#choose-the-place-for-the-backup) |
| A DEB, an RPM, or an MSI with `/qn` | Nothing. Give the values as under [Choose your own settings](#choose-your-own-settings) |

The first start takes a few minutes, because the Control Plane makes its keys and its database. The installation ends when the Control Plane is ready.

On Windows, setup opens ports 8443, 8453 and 8454 in the firewall. On Linux it shows the commands for the firewall it finds. Run the one for 8443 and 8453, or people and Nodes on other computers cannot connect:

{% tabs %}
{% tab title="firewalld" %}
```sh
sudo firewall-cmd --permanent --add-port=8443/tcp --add-port=8453/tcp
sudo firewall-cmd --reload
```
{% endtab %}
{% tab title="ufw" %}
```sh
sudo ufw allow 8443/tcp
sudo ufw allow 8453/tcp
```
{% endtab %}
{% endtabs %}

## Open the Console

A new Control Plane asks for a setup code before it accepts its first administrator. Only an administrator of the host can read the code, so nobody else can take over a new Control Plane. Show it on the host:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/ControlPlane/current/bin/polarstrike-setup status --setup-code
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\ControlPlane\current\bin\polarstrike-setup.exe" status --setup-code
```
{% endtab %}
{% endtabs %}

1. Open `https://<name of the host>:8443` in your browser. The browser warns, because it does not know the certificate yet. See [Make browsers trust it](#make-browsers-trust-it).
2. On **Set up PolarStrike**, enter the ten characters under **Setup code**.
3. Create the first administrator. See [Create the first administrator](../account/create-the-first-administrator.md).

The setup code is gone as soon as there is an administrator. Wrong codes of other people do not keep you out: the right code always works until then. The code is also in the file `<home>/etc/secrets/setup-code`. When this file is damaged, restart the service: it writes a new one.

{% hint style="warning" %}
Copy the folder `<home>/etc/secrets` to a safe place now. It holds the keys of this Control Plane. Without them nobody can read its data again, not even from a backup of the database. See [Back up the Control Plane](back-up-and-move.md#back-up-the-control-plane).
{% endhint %}

## Choose your own settings

Give these values with the first installation:

| You want | ZIP and tar.gz | DEB and RPM | MSI |
| --- | --- | --- | --- |
| [A name for the platform](#choose-the-name-of-the-platform) | `--public-address security.example.com` | `public_address = "security.example.com"` | `PUBLICADDRESS=security.example.com` |
| [A folder for the daily backup](#choose-the-place-for-the-backup) | `--backup-dir /mnt/backup` | `backup_dir = "/mnt/backup"` | `BACKUPDIR=\\server\backup` |
| Another port for the Console | `--listen 0.0.0.0:443` | `listen = "0.0.0.0:443"` | `LISTEN=0.0.0.0:443` |
| Another port for joined Nodes and other Control Planes | `--machine-listen 0.0.0.0:9453` | `machine_listen = "0.0.0.0:9453"` | `MACHINELISTEN=0.0.0.0:9453` |
| The data on another drive | `--data-dir /srv/data` | `data_dir = "/srv/data"` | `DATADIR=D:\Data` |
| Your own PostgreSQL | `--database-url-file /root/polarstrike-database` | `database_url_file = "/root/polarstrike-database"` | `DATABASEURLFILE=C:\Secure\polarstrike-database` |
| [Your own certificate](#use-your-own-certificate) | `--https-certificate-file /root/console.crt --https-key-file /root/console.key` | `https_certificate_file = "/root/console.crt"` and `https_key_file = "/root/console.key"` | `HTTPSCERTIFICATEFILE=C:\Secure\console.crt HTTPSKEYFILE=C:\Secure\console.key` |
| No change to the firewall of Windows | `--no-firewall` | | `FIREWALL=0` |

For example, a Control Plane with a name of its own and its data on another drive:

{% tabs %}
{% tab title="DEB and RPM" %}
A package takes no options, so write the values into this file before you install it:

```sh
sudo install -d -m 0755 /etc/polarstrike
sudo install -m 0600 /dev/null /etc/polarstrike/control-plane.install
sudo tee /etc/polarstrike/control-plane.install > /dev/null <<'END'
public_address = "security.example.com"
data_dir = "/srv/data"
END
```
{% endtab %}
{% tab title="tar.gz" %}
Unpack it as above, then:

```sh
sudo /root/polarstrike/setup.sh install --public-address security.example.com --data-dir /srv/data
```
{% endtab %}
{% tab title="MSI" %}
```powershell
(Start-Process msiexec.exe -Wait -PassThru -ArgumentList '/i polarstrike-control-plane-suite-1.0.0-windows-amd64.msi /qn /norestart PUBLICADDRESS=security.example.com DATADIR=D:\Data').ExitCode
```
{% endtab %}
{% tab title="ZIP" %}
Unpack it as above, then:

```powershell
& "$folder\polarstrike\setup.cmd" install --public-address security.example.com --data-dir D:\Data
```
{% endtab %}
{% endtabs %}

An update keeps these values. To change one later, see [Change an installed component](change-an-installation.md).

### Choose the name of the platform

People open the Console under this name, and every Node and Indexer that joins looks for it. Choose it well, because a later change is work for everybody.

| Take | Why |
| --- | --- |
| A name of its own, such as `security.example.com`, and not the name of the host | It stays the same when the platform moves to another host |
| A name in your DNS that leads to this host | Without it nobody reaches the Console. Setup says when the name leads nowhere or to another computer, and goes on |
| No IP address | A passkey does not work with one |

Without a name of your own, the platform takes the full name of the host.

The Control Plane makes a certificate for this name. Browsers warn until they trust it, or until you [use your own certificate](#use-your-own-certificate) for the same name.

When the name changes later, everybody has to register the passkeys again, every Node needs the new address, and your own certificate must hold the new name. See [Rename the Control Plane](change-an-installation.md#rename-the-control-plane).

### Choose the place for the backup

The daily backup holds the database and the keys of the platform, never its logs. It is sealed, and only the recovery code opens it.

| The folder | What setup does |
| --- | --- |
| Cannot be reached, or is no folder | It refuses, and nothing is changed |
| Is on the same disk as the platform | It refuses, because this disk would take the backup with it |
| Is in a home folder, `/tmp`, `/var/tmp`, `/usr`, `/etc` or `/boot` of Linux | It refuses, because the service cannot write there |
| Does not let the service make files | It installs, and says which account needs the right |
| Lets the service delete files too | It installs, and says that a place which takes new files only is safer |

Two partitions of one disk look like two disks to setup, and they fail together. So take another disk, best in another computer.

The account that writes there is the one of the service `polarstrike-control-plane`. On another computer with Windows, this is the account of the host, such as `EXAMPLE\HOST1$`. Name such a folder with its full path, `\\server\backup`, because a service knows no drive letter of a person. On Linux, mount the folder for the start of the host.

In the windows of the MSI you do not type the folder. Under **Folder for the daily backup of the database and the keys**, select **Choose backup folder...** and choose it in the dialog of Windows. The field then shows the whole path, and **Clear backup folder** empties it. When you close the dialog without a choice, the field stays as it was. For a folder on a drive letter that leads to another computer, the window writes the name of that computer in place of the letter. An installation without questions still takes the folder as a value, `BACKUPDIR=\\server\backup`.

On a terminal, setup shows the recovery code once: eight groups of four letters and digits. It does so without a folder for the backup too, because changing all keys of the platform after a theft needs the same code. Write it down and keep it in a safe place, not on this host. To show that you have it, type its last four characters. Nobody can show it again, and without it a backup cannot be opened.

After an installation without questions there is no recovery code yet. Make it in the Console, on the page **Backup**. Until there is a folder and a code, there is no backup, and the platform says so. See [The backup of the Control Plane](backup.md).

Setup asks for the folder only at the first installation. Later you change it on the page **Backup**.

### Use your own PostgreSQL

Without a choice, the Control Plane uses the database that comes with it, which runs as the service `polarstrike-database`. With your own PostgreSQL this service is installed too, but it is switched off and holds no data.

The Control Plane and your PostgreSQL prove to each other who they are, with a certificate on both sides. A password alone is not enough.

1. Make an empty database with PostgreSQL 17 or 18, and a role that owns it. The role does not need to be a superuser, and it needs no password:

```sql
CREATE ROLE polarstrike LOGIN CREATEROLE BYPASSRLS;
CREATE DATABASE polarstrike OWNER polarstrike;
```

With it, every Control Plane makes two accounts for its work. Their names begin with `polarstrike_cp_` and twelve letters and digits of its ID, and the second one ends with `_all`. The first one serves the requests of people and never sees the rows of another tenant. Both reach only the tables of the technologies that run on that Control Plane.

For a new installation the database must be empty: one that an earlier installation used holds data for which the new one has no keys, and setup refuses it.

2. Give PostgreSQL a certificate for its name with `ssl_cert_file` and `ssl_key_file`, and name the authority that signs the certificate of the Control Plane with `ssl_ca_file`. Then let this certificate sign in with the role and with the accounts of the Control Planes. In this example, the host has the address 192.0.2.10 and its certificate the name `control-plane`:

```text
# pg_hba.conf
hostssl  polarstrike  "/^polarstrike(_cp_[0-9a-f]{12}(_all)?)?$"  192.0.2.10/32  cert map=polarstrike

# pg_ident.conf
polarstrike  control-plane  "/^polarstrike(_cp_[0-9a-f]{12}(_all)?)?$"
```

Give every further Control Plane a line for its address and one for the name of its certificate. When it runs only some technologies, name its two accounts there and not the pattern, so that it cannot sign in with the role that owns the database.

3. Write the address into a file with one line. It names the authority of the PostgreSQL, the certificate of the Control Plane and its key without a password. On Windows, write the paths with `/` too. Keep the files in a folder that only administrators can open.

```text
postgres://polarstrike@db.example.com:5432/polarstrike?sslmode=verify-full&sslrootcert=/root/database/ca.pem&sslcert=/root/database/control-plane.pem&sslkey=/root/database/control-plane-key.pem
```

4. Name the file as in the table, and install the package. Setup copies the address and the three files that it names to `<home>/etc/secrets`, so you can delete yours afterwards.

5. Let an administrator of PostgreSQL enter the content of `<home>/etc/database-protection.sql` once, in this database. Setup writes this file and says so. It keeps a Control Plane from stopping the work of another one, and it lets PostgreSQL use every index for the searches of a tenant. It can be entered again at any time. The following command prints it too:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/ControlPlane/database/current/bin/polarstrike-database protection --owner polarstrike
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\ControlPlane\database\current\bin\polarstrike-database.exe" protection --owner polarstrike
```
{% endtab %}
{% endtabs %}

Then set `reserved_connections = 30` and `max_connections = 100` in `postgresql.conf`, with 60 more for each further Control Plane, and restart PostgreSQL.

To renew the certificate, write the new content into these files. The Control Plane reads them at every new connection, so it needs no restart:

| File in `<home>/etc/secrets` | What it holds |
| --- | --- |
| `database-ca.pem` | The authority of your PostgreSQL |
| `database-certificate.pem` | The certificate of the Control Plane |
| `database-key.pem` | The key of this certificate |

When the same database gets another address, write it into the file `database-url` in this folder, and leave the rest of the line as it is. Then restart the service `polarstrike-control-plane`. Setup never leads an installed Control Plane to another database, because it does not move data.

When you replaced the files with others instead, run `polarstrike-setup repair`. It gives them to the account of the service.

A connection pooler in between must keep one connection for each session. One that shares connections between transactions does not work.

## Make browsers trust it

A new Control Plane has a certificate authority of its own, and its certificate comes from there. Your computers do not know this authority yet, so their browsers show a warning. [Use your own certificate](#use-your-own-certificate), or make the authority known to them:

1. Copy the file `<home>/var/lib/pki/ca.pem` from the host. It is a certificate and holds no secret.
2. Give it to your computers as a trusted root certificate, for example with a Group Policy under **Trusted Root Certification Authorities**.

The browser then shows no warning, and the Control Plane renews its certificate itself. The join commands for Nodes and Indexers carry the authority themselves, so their hosts need nothing.

## Use your own certificate

The Console can have a certificate from a public authority, such as Let's Encrypt or DigiCert, or from the authority of your company. You need two files:

| File | What it must be |
| --- | --- |
| The certificate | PEM text, which begins with `BEGIN CERTIFICATE`. It names the address of the Console, for example `security.example.com`, under Subject Alternative Name. It is made for a server and signed with SHA-256 or stronger. |
| The key | PEM text without a password. RSA with at least 2048 bits, or ECDSA on the curve P-256 or P-384. |

Put the whole chain into the file of the certificate: your certificate, every intermediate certificate and, for the authority of your company, its root. Without an intermediate certificate, some browsers and most programs show an error.

For a certificate in a `.pfx` file, OpenSSL writes both files. It asks for the password of the `.pfx`. When OpenSSL 3 cannot read an old one, add `-legacy`:

```sh
umask 077
openssl pkcs12 -in console.pfx -nokeys -out console.crt
openssl pkcs12 -in console.pfx -nocerts -nodes -out console.key
```

A certificate that is not text yet, for example a `.cer` file of Windows, becomes PEM text with `openssl x509 -inform der -in console.cer -out console.crt`.

Keep both files in a folder that only administrators can change. For a new Control Plane, give them with the installation, as in the table under [Choose your own settings](#choose-your-own-settings). For one that runs already, or with a new certificate:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/ControlPlane/current/bin/polarstrike-setup install --https-certificate-file /root/console.crt --https-key-file /root/console.key
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\ControlPlane\current\bin\polarstrike-setup.exe" install --https-certificate-file C:\Secure\console.crt --https-key-file C:\Secure\console.key
```
{% endtab %}
{% endtabs %}

For a deployment tool: start the MSI of the installed version again with `HTTPSCERTIFICATEFILE` and `HTTPSKEYFILE`.

Setup checks both files first, and changes nothing when they do not fit. Then it copies them into one file that only the service and administrators can read, `<home>/etc/secrets/console.pem`, so you can delete yours. The first time, the service starts again. Later it uses a new certificate within a few seconds, without a restart, and no open connection ends.

The Console shows the certificate in Platform administration under **Configuration**, **Network and web**: who issued it, for which names, until when, and what is sent with it.

Open the Console by a name that the certificate holds. Under its IP address the browser still shows a warning.

{% hint style="warning" %}
After a visit without a warning, a browser remembers for this name that the connection is safe. When the certificate ends later, or you go back to the one of the Control Plane, the browser shows an error that nobody can skip. So replace the certificate in time.
{% endhint %}

### Who has to trust it

| Program | A public authority | The authority of your company |
| --- | --- | --- |
| Browsers | Nothing to do | Your computers must know it, as every page of your company needs it |
| The join commands for Nodes and Indexers | Nothing to do | Nothing to do. The commands carry it |
| Nodes and Indexers that you install by hand, with an MSI or with a deployment tool | Nothing to do. They use the authority of the Control Plane, which the sheet gives you | The same |
| Nodes and Indexers that have joined, replicas and linked deployments | Nothing to do. They check the certificate of the Control Plane itself | The same |
| The Keystone Scanner | Nothing to do | Nothing when the computer knows it. Otherwise name its file with `--ca-file` |
| Your own programs that use the API | Nothing to do | They must know it |

### Before it ends

The administrators of the platform get a notification 30, 14, 7 and 1 day before the certificate ends. In this time:

1. Get a new certificate for the same name, with its key.
2. Run the command from above again with the new files. A browser gets the new certificate with its next connection.
3. Check under **Configuration**, **Network and web** that **Ends** shows the new day.

When a program of yours renews the certificate, it can do this by itself. Let it run the command after each renewal. Or name its files in `<home>/etc/control-plane.toml` and restart the service once:

```toml
[server.https]
certificate_file = "/etc/letsencrypt/live/security.example.com/fullchain.pem"
key_file = "/etc/letsencrypt/live/security.example.com/privkey.pem"
```

The account of the service must be able to read both files and the folders above them. The Control Plane sees within a few seconds that they changed.

A new pair that does not fit is not used: the certificate before it stays, and the Console says what is wrong. When your certificate has ended, or was wrong already at the start of the service, the Control Plane shows its own one, so that you can still reach it.

To go back to the certificate of the Control Plane, delete the two lines `certificate_file` and `key_file` in the settings file and restart the service.

The name of the platform also leads to every [replica](control-planes.md#the-name-of-the-platform). So give each replica, and a new host that takes over the data, the same certificate: run the command there too.

## Put a proxy in front of the Console

The Control Plane needs no proxy in front of it. When your network asks for one, such as nginx, HAProxy or F5, the name of the platform leads to the proxy, and the proxy passes the requests on.

1. In Platform administration, open **Configuration**, **Identity and access**. Under **Proxy in front of the platform**, enter the address of the proxy, for example `10.0.0.9`, or its network, for example `10.0.0.0/28`. The sign-in records and the limits then count the address of the person. Without this entry they count the address of the proxy.
2. Let the proxy pass on to `https://<host>:8443`. It keeps the `Host` header and adds the address of the person to `X-Forwarded-For`.
3. Give the Control Plane the [same certificate](#use-your-own-certificate) as the proxy, so that the join commands carry the right authority.
4. Let the proxy pass port 8453 on without opening the connection. Nodes and other Control Planes show their certificate to the Control Plane itself.
5. Let your Indexers join past the proxy. An Indexer knows the Control Plane by its fingerprint, and a proxy that opens the connection on port 8443 cannot show it. So name the host in the settings file, under `[server.https]`, for example `extra_sans = ["cp-01.example.com"]`, and restart the service. Then [install the Indexer by hand](install-by-hand.md) with the address `https://cp-01.example.com:8443`. It needs this address only to join. Afterwards the Control Plane calls the Indexer.

Can the proxy only pass on without HTTPS? Then also choose the interface of the host under **Configuration**, **Network and web**, **Without HTTPS**. Port 8090 then answers this computer and the addresses from step 1, and closes every other connection. The part between the proxy and the host is not encrypted, and passwords and sessions go over it. Use it only in a network that nobody else can read. The proxy also sets `X-Forwarded-Proto` to `https`.

| You see | Why | What to do |
| --- | --- | --- |
| The proxy says that the connection was closed | Its address is not named, or it connects from another one. | Name the address from which it connects. |
| "Without HTTPS the Console answers only on its own computer" | No proxy is named. | Do step 1 first. |
| The Control Plane does not start and names `security.trusted_proxies` | The settings file opens port 8090 in the network and names no proxy. | Set `listen_addr = "127.0.0.1:8090"`, or name the proxy in the file. |

## Install without starting

A Control Plane that comes back from a backup needs files from somewhere else before its first start. So install the package first with this choice. The program is in place, but it has no settings and no keys, and nothing runs.

{% tabs %}
{% tab title="Debian and Ubuntu" %}
```sh
sudo install -d -m 0755 /etc/polarstrike
sudo install -m 0600 /dev/null /etc/polarstrike/control-plane.install
echo 'prepare = true' | sudo tee /etc/polarstrike/control-plane.install > /dev/null
sudo apt install ./polarstrike-control-plane-suite-1.0.0-linux-amd64.deb
```
{% endtab %}
{% tab title="Red Hat, Fedora and SUSE" %}
```sh
sudo install -d -m 0755 /etc/polarstrike
sudo install -m 0600 /dev/null /etc/polarstrike/control-plane.install
echo 'prepare = true' | sudo tee /etc/polarstrike/control-plane.install > /dev/null
sudo dnf install ./polarstrike-control-plane-suite-1.0.0-linux-amd64.rpm
```

On SUSE, the last line is `sudo zypper install ./polarstrike-control-plane-suite-1.0.0-linux-amd64.rpm`. [Import our key](../download-software.md#the-key-for-rpm-packages) first.
{% endtab %}
{% tab title="tar.gz" %}
```sh
sudo tar -xzf polarstrike-control-plane-suite-1.0.0-linux-amd64.tar.gz -C /root --no-same-owner
sudo /root/polarstrike/setup.sh install --prepare
sudo rm -rf /root/polarstrike
```
{% endtab %}
{% tab title="MSI" %}
```powershell
(Start-Process msiexec.exe -Wait -PassThru -ArgumentList '/i polarstrike-control-plane-suite-1.0.0-windows-amd64.msi /qn /norestart PREPARE=1').ExitCode
```
{% endtab %}
{% tab title="ZIP" %}
```powershell
$folder = "$env:ProgramFiles\PolarStrike\.setup"
Expand-Archive .\polarstrike-control-plane-suite-1.0.0-windows-amd64.zip -DestinationPath $folder -Force
& "$folder\polarstrike\setup.cmd" install --prepare
Remove-Item -LiteralPath $folder -Recurse -Force
```
{% endtab %}
{% endtabs %}

Then go on with [Restore on a new computer](back-up-and-move.md#restore-on-a-new-computer).

## Check that it runs

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/ControlPlane/current/bin/polarstrike-setup status
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\ControlPlane\current\bin\polarstrike-setup.exe" status
```
{% endtab %}
{% endtabs %}

It shows the version and the service, and says in one sentence when something needs attention.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Setup refuses before it changes anything | The host does not meet a requirement, for example a port is in use or the disk is too small. | Follow the sentence, then run the same command again. See [When setup refuses](repair-or-recover-an-installation.md#when-setup-refuses). |
| Setup says that keys are missing, and names an empty database | Your PostgreSQL holds the data of an earlier installation. | For a new installation, name an empty database. To go on with the old data, [bring back the keys](back-up-and-move.md#restore-on-a-new-computer) of the earlier one. |
| The Control Plane says that the role in the address of the database cannot keep the tenants apart yet | The role may not make the two accounts, or it does not own the database. | Enter the statements that the sentence shows in PostgreSQL, as its administrator. Then start the Control Plane again. |
| Setup says that the file with the address of your PostgreSQL does not say something | The address needs `sslmode=verify-full` and the full paths in `sslrootcert`, `sslcert` and `sslkey`. | Add what the sentence names, then run the same command again. Nothing was changed. |
| Setup cannot reach the folder for the backup, or it is on the same disk | See [Choose the place for the backup](#choose-the-place-for-the-backup). An MSI knows no drive letter that a person made. | Name another folder, or leave it out and choose it later in the Console. Nothing was changed. |
| "The backup cannot go to" the folder "yet" | The Control Plane is installed, but the account that the sentence names may not make files there. | Give this account the right. Nothing has to be installed again. |
| Setup says that the database does not answer | Your PostgreSQL does not run, or it does not accept this host or this certificate. | Correct it, then run the same command again. Nothing was changed. |
| "Waiting for the database" in the browser | The Control Plane runs, but its database does not answer. The page names the reason. | Start the service `polarstrike-database`, or your own PostgreSQL. The Control Plane goes on by itself. |
| Setup says that the certificate or the key does not fit | They belong to different requests, the certificate has ended, it names another address, or the key has a password. | Follow the sentence, then run the same command again. Nothing was changed. |
| The browser still shows a warning with your own certificate | You opened the Console by its IP address or another name, or the computer does not know the authority of your company. | Open the name that the certificate holds. See [Who has to trust it](#who-has-to-trust-it). |
| The browser finds no page | The port is closed, or the name leads to another host. | Open port 8443 on the host, and check the name. |
| "This setup code is not right." | The code was typed wrong, or it belongs to another host. | Show the code again on the host that you opened in the browser. |
| No setup code is shown | An administrator exists already. | Sign in. See [Sign in to the Console](../account/sign-in.md). When nobody knows the password, see [When no administrator can sign in](../account/reset-a-forgotten-password.md#when-no-administrator-can-sign-in). |
| The service does not start | The reason is in the log. | See [Repair or recover an installation](repair-or-recover-an-installation.md). |

## Next steps

- [Create the first administrator](../account/create-the-first-administrator.md)
- [Getting started](../getting-started.md)
- [Back up, restore and move a component](back-up-and-move.md)
- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Services, folders and ports](../reference/services-folders-and-ports.md)

---
description: "Change what you chose at the installation of a component: the address of the Control Plane, its certificate authority, the certificate of the Console, the account of the service, the firewall, the name and the ports, or join a component again."
tags: [Platform, Infrastructure, Installation, Configuration]
publishedAt: "2026-12-24"
updatedAt: "2027-01-01"
---

# Change an installed component

Most settings are in the Console. This page is for the few values that a host needs before it reaches the Console: addresses, ports, the account of the service and the firewall. Setup changes some of them, and the others stand in the settings file of the component.

| You want to | Read |
| --- | --- |
| Lead a Node to another address of the same Control Plane | [Change the address of the Control Plane](#change-the-address-of-the-control-plane) |
| Give a host the addresses of several Control Planes | [Name several Control Planes](#name-several-control-planes) |
| Use your own certificate for the Console, or a new one | [Use your own certificate](install-the-control-plane.md#use-your-own-certificate) |
| Renew the certificate for your own PostgreSQL, or change its address | [Use your own PostgreSQL](install-the-control-plane.md#use-your-own-postgresql) |
| Run the service with another account | [Change the account of the service](#change-the-account-of-the-service) |
| Let setup open the firewall of Windows, or not | [Change the choice for the firewall](#change-the-choice-for-the-firewall) |
| Change a name or a port | [Change a name or a port](#change-a-name-or-a-port) |
| Give the Control Plane another name | [Rename the Control Plane](#rename-the-control-plane) |
| Join another Control Plane, or join again after a lost access | [Join again](#join-again) |
| Put the data on another drive or another computer | [Back up, restore and move a component](back-up-and-move.md) |

## Before you begin

- Administrator or `root` rights on the host.
- A few seconds in which the service may stop. Setup stops it for the change and starts it again.

The examples are for a Node. For another component, change the folder. See [Folders](../reference/services-folders-and-ports.md#folders). It does not matter how the component was installed: the setup program in its folder knows it. The next update keeps what you changed.

## Change the address of the Control Plane

Use this on a Node when the same Control Plane has a new address. The identity and the data stay, and no token is needed. An Indexer that has joined needs nothing: the Control Plane calls it.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup install --control-plane-url https://cp-new.example.com:8443
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" install --control-plane-url https://cp-new.example.com:8443
```
{% endtab %}
{% endtabs %}

| Also true | Add |
| --- | --- |
| Nodes reach the Control Plane under another name or another port than 8453 | `--machine-url https://nodes.example.com:9453` |
| The Control Plane has a new certificate authority that the host does not trust | `--ca-file` with the full path of its file |

For a deployment tool: start the MSI of the installed version again with `CONTROLPLANEURL`, `MACHINEURL` or `CAFILE`. Only an administrator may give values to an installed component.

With this command, a Node stays in the deployment that it joined. To go to another deployment, [join again](#join-again).

### Name several Control Planes

When your deployment has [several Control Planes](control-planes.md), a Node can know all of them. It asks them in the order you give, and goes on to the next one when one does not answer. Put all addresses into one value, with commas between them and in quotation marks:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup install --control-plane-url "https://cp-01.example.com:8443,https://cp-02.example.com:8443"
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" install --control-plane-url "https://cp-01.example.com:8443,https://cp-02.example.com:8443"
```
{% endtab %}
{% endtabs %}

Always give the whole list, also when you add or remove only one address. `--machine-url` takes several in the same way.

You rarely need this for a host that has joined. The join command names every Control Plane that was running, and a joined Node learns the others from them. But a host that was off for more than 7 days asks only the addresses in its settings. So name all of them when a Control Plane is gone for good, or when hosts joined before you added the second one and are often off.

An Indexer has one address in its settings, and it needs it only to join. Of several addresses setup gives it the first one that answers. Afterwards every Control Plane of the deployment calls the Indexer.

In the settings file, the first address stands in `url` and `mtls_url` under `[control_plane]`, and the others in the lists `other_urls` and `other_mtls_urls`. In Kubernetes, the chart `atlas-collector` takes the others in `controlPlane.otherUrls` and `controlPlane.otherMtlsUrls`.

## Change the account of the service

{% tabs %}
{% tab title="Linux" %}
The user must exist, and no person may be able to sign in with it.

```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup install --service-account example-node
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" install --service-account 'NT SERVICE\polarstrike-node'
```
{% endtab %}
{% endtabs %}

Setup gives all files of the component to the new account. Which accounts are possible is under [Services and accounts](../reference/services-folders-and-ports.md#services-and-accounts).

## Change the choice for the firewall

On Windows, setup opens the ports that other computers need. `--no-firewall` takes its rule away and makes no new one, also not at an update. `--firewall` brings the rule back. The example is for an Atlas Indexer:

```powershell
& "$env:ProgramFiles\PolarStrike\Suite\AtlasIndexer\current\bin\polarstrike-setup.exe" install --no-firewall
```

For an MSI, the same are `FIREWALL=0` and `FIREWALL=1`. On Linux setup never changes the firewall.

## Change a name or a port

Setup writes these values only at the first installation. Later you change them in the settings file.

| Component | You want to change | Setting |
| --- | --- | --- |
| Atlas Indexer, Forecast Indexer | The address where others reach it | `address` under `[indexer]`, as name and port, such as `indexer-01.example.com:8444` |
| Atlas Indexer, Forecast Indexer | Its port | `listen` under `[indexer]`, and the port in `address` |
| Atlas Indexer, Forecast Indexer | How much of the computer it may use | `share` under `[indexer]`, a number from 1 to 100 in percent. Without it, all of it. Give each a part when two Indexers, or an Indexer and something else, share one computer |
| Node | The port for health checks | `listen_addr` under `[server]` |
| Control Plane | Its name and its two ports | See [Rename the Control Plane](#rename-the-control-plane) |
| Control Plane | Its two ports on the computer itself | `listen_addr` under `[server]`, and `port` under `[frontend]` |
| Control Plane | The two ports of its database | `port` and `server_port` in `<home>/database/etc/polarstrike-database.toml`. Restart the service `polarstrike-database`, then the Control Plane |
| Control Plane | The port for further Control Planes | `control_planes_port` in the same file. Choose it before you add another Control Plane, write the same number on each of them, and open it in the firewall |
| Control Plane | The memory of its database | `shared_mb` under `[memory]` in the same file. Without it, the database takes an eighth of the memory of the host |

The name in the lists of the Console is changed in the Console: select **Rename** on the page of the Node or the Indexer.

1. Change the value in the settings file. Its place is under [Folders](../reference/services-folders-and-ports.md#folders).
2. Check the file. This names a wrong value and changes nothing:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/AtlasIndexer/current/bin/polarstrike-indexer check-config
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\AtlasIndexer\current\bin\polarstrike-indexer.exe" check-config
```
{% endtab %}
{% endtabs %}

3. Restart the service. No service reads its settings file again while it runs.

{% tabs %}
{% tab title="Linux" %}
```sh
sudo systemctl restart polarstrike-atlas-indexer
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
Restart-Service polarstrike-atlas-indexer
```
{% endtab %}
{% endtabs %}

4. Open a new port in the firewall yourself, also on Windows: the rule of setup holds the ports of the installation.

```powershell
New-NetFirewallRule -DisplayName 'PolarStrike Atlas Indexer 9444' -Direction Inbound -Protocol TCP -LocalPort 9444 -Service polarstrike-atlas-indexer -Action Allow
```

After a new address or a new port of an Indexer, [join it again](#join-again) with a new token: it says at the join where the others reach it. It stays the same Indexer with the same records.

## Rename the Control Plane

1. Let the new name lead to the host, in the name server of your network. Keep the old one until every Node has the new address.
2. Change the name in `<home>/etc/control-plane.toml`. The two lines with `extra_sans` keep the old name in the certificate, so that Nodes stay connected until they have the new address:

```toml
[server]
public_base_url = "https://cp-new.example.com:8443"
console_base_url = "https://cp-new.example.com:8443"
mtls_advertised_url = "https://cp-new.example.com:8453"
mtls_extra_sans = ["cp.example.com"]

[server.https]
advertised_url = "https://cp-new.example.com:8443"
extra_sans = ["cp.example.com"]
```

With [your own certificate](install-the-control-plane.md#use-your-own-certificate), get one that names the new address too, and give it to setup after the restart in step 3. Until then browsers get the certificate of the Control Plane under the new name, and they warn.

For another port, change it in these addresses and in the address where the Control Plane listens: `listen_addr` under `[server.https]` for people, `mtls_listen_addr` under `[server]` for Nodes and other Control Planes.

3. Check the file with `polarstrike-control-plane check-config` and restart the service `polarstrike-control-plane`.
4. Give every Node the new address. See [Change the address of the Control Plane](#change-the-address-of-the-control-plane). An Indexer needs it only for an uninstall token or to join again. Then write it into `address` under `[control_plane]` of its settings file.
5. Take the two lines out again and restart the service, when nobody uses the old name any more.

A browser ties a passkey to the name of the address. So people sign in with another method under the new name and add a new passkey.

## Join again

A component needs a new token when:

- its access was revoked, or the Indexer was removed,
- the address or the port of an Indexer changed,
- it goes to another Control Plane or another tenant,
- the certificate of a Node expired, because the host was off for a long time. An Indexer gets a new one by itself when it is back,
- the Control Plane was installed anew, or has a new key for the signature of its policies.

Get the token in **Add Node** or **Add Indexer**, [save it in a file](install-by-hand.md#save-the-token-in-a-file) and run:

{% tabs %}
{% tab title="Linux" %}
```sh
sudo /opt/PolarStrike/Suite/Node/current/bin/polarstrike-setup enroll --control-plane-url https://cp.example.com:8443 --token-file /root/polarstrike-token
```
{% endtab %}
{% tab title="Windows, PowerShell as Administrator" %}
```powershell
& "$env:ProgramFiles\PolarStrike\Suite\Node\current\bin\polarstrike-setup.exe" enroll --control-plane-url https://cp.example.com:8443 --token-file "$env:ProgramFiles\PolarStrike\Enrollment\token"
```
{% endtab %}
{% endtabs %}

For an Indexer, change the folder in the command, and add `--authority-sha256` with the fingerprint when it goes to another Control Plane. The sheet shows it with the token.

The component works with its old identity until the Control Plane has given the new one. A refused token or a lost network changes nothing.

- **A Node** is a new Node in the Console afterwards. Remove the old one from the list.
- **An Indexer** is the same one as before, with its name, its policy and its records, because its key stays. Make the token for the same technology and with the same choice under **What it does**, or it is refused. It cannot go to another tenant with its records: install it there anew with an empty folder. For one that was removed, see [Remove an Indexer](manage-an-indexer.md#remove-an-indexer).

Telemetry that still waits on a Node is not lost. In the same tenant it is sent under the new identity, with its old time, and `_labels.node_id` still names the old Node. When the Node goes to another tenant, the Telemetry of the old tenant stays on the Node for 30 days and is never sent to the new one. It is sent when the Node joins the old tenant again in this time.

### Nodes in Kubernetes

A container has no setup program. The chart `atlas-collector` joins its Nodes again when you ask for it:

1. Make a token in **Add Node** with **Many hosts**, for as many Nodes as the cluster has hosts.
2. Read it into a variable. The terminal does not show it, and it stays out of the history:

```sh
stty -echo; IFS= read -r TOKEN; stty echo
```

3. Put it into the Secret in place of the old one, and switch on `joinAgain`. The pods start again by themselves.

```sh
printf '%s' "$TOKEN" | kubectl -n polarstrike create secret generic polarstrike-node-enrollment --from-file=token=/dev/stdin --dry-run=client -o yaml | kubectl apply -f -
helm upgrade atlas-collector k8s/helm/atlas-collector -n polarstrike --reuse-values --set joinAgain=true
```

4. When every host is in the list as a new Node, switch it off again and remove the old Nodes in the Console.

```sh
helm upgrade atlas-collector k8s/helm/atlas-collector -n polarstrike --reuse-values --set joinAgain=false
```

Without Helm, set `JOIN_AGAIN` of the init container in the manifest to `"true"`, and afterwards to `"false"`. Each host joins once with a token, however often its pod starts. To join only one host again, write the token into `/var/lib/polarstrike/node-bootstrap/enrollment-token` on this host instead of the Secret.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Setup names values that do not count for an installed component | A name, a port, the public address or the data folder is chosen at the installation only. | [Change it in the settings file](#change-a-name-or-a-port). |
| "The data is in" a folder, and setup does not move data | The command names another `--data-dir`. | Leave the option out. To move the data, see [Back up, restore and move a component](back-up-and-move.md). |
| The options `--firewall` and `--no-firewall` say the opposite | Both stand in one command. | Leave one of them out. |
| Setup says that the settings file cannot be read | It has a mistake, so setup cannot change the address in it. | Run `check-config`, correct the line it names, and run the same command again. |
| `check-config` names a setting that this version does not know | The name is written wrong, or the setting is gone in this version. | Correct the name. The setting does nothing until then. |
| The service does not start after a change | A value in the settings file is wrong. | Run `check-config`, correct the value and start the service. |
| The Control Plane does not accept a passkey | The passkey belongs to the old name. | Sign in with another method and [add a new passkey](../account/set-up-mfa.md#add-a-method). |

## Next steps

- [Back up, restore and move a component](back-up-and-move.md)
- [Repair or recover an installation](repair-or-recover-an-installation.md)
- [Commands and exit codes](../reference/commands.md)
- [Change Control Plane configuration](../administration/change-configuration.md)

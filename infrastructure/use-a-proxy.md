---
description: "Let the Control Plane, a Node or an Indexer reach addresses on the internet through the proxy of your network, and choose which addresses are asked directly."
tags: [Platform, Infrastructure, Proxy]
publishedAt: "2026-12-24"
updatedAt: "2027-01-01"
---

# Use a proxy

When a computer reaches the internet only through a proxy, write the proxy into the settings file of the component. It counts for everything the component asks outside.

| You want to | Read |
| --- | --- |
| Know what goes through it | [What goes through the proxy](#what-goes-through-the-proxy) |
| Set it up | [Set the proxy](#set-the-proxy) |
| Leave an address out | [Ask an address directly](#ask-an-address-directly) |
| Use a proxy that opens the connections | [A proxy that opens the connections](#a-proxy-that-opens-the-connections) |

## What goes through the proxy

Only addresses that start with `https`.

| Component | Through the proxy |
| --- | --- |
| Control Plane | Releases and packs, threat feeds and TAXII servers, integrations and webhooks, OIDC providers, the AI models of a provider, the sources that Atlas pulls, and the scans of clouds and code servers that the Control Plane runs itself |
| Node | The sources outside that an input pulls, the AI providers behind Frontier, and the scans of clouds and code servers by Keystone |
| Indexer | The old records that go to an [object storage](object-storage-for-old-records.md) and are read there |

These are always asked directly:

- An address that starts with `http`. Nothing could prove where a proxy took such a request.
- This computer, and every private address of your network.
- The connections between the Control Plane, the Indexers and the Nodes. Only a linked deployment uses the proxy when its main deployment has a public address.
- Syslog servers, Kafka brokers, mail servers and LDAP directories. They do not speak HTTP.
- Everything that you leave out yourself.

The component still looks up each name itself. An address where a cloud gives a computer its credentials is refused, with a proxy as without one. When the computer cannot look up a name outside, the proxy does it. One thing needs the computer to look names up: a scan of a cloud account by Keystone.

## Set the proxy

1. Open the settings file of the component. See [Services, folders and ports](../reference/services-folders-and-ports.md).
2. Write the address of the proxy under `[network]`. In the file of a Control Plane and of a Node the part is there already, and its lines begin with `#`. In the file of an Indexer, add it at the end:

```toml
[network]
proxy = "http://proxy.example.com:3128"
```

3. When the proxy asks for an account, write its name to the settings and its password to a file of its own, which holds nothing else:

```toml
proxy_user = "polarstrike"
proxy_password_file = "etc/secrets/proxy-password"
```

4. Run `polarstrike-setup repair`. It gives the service the right to read the file.
5. Restart the service.

Do this for each component that needs it. A Control Plane, a Node and an Indexer on one computer have a settings file each.

When the settings name no proxy, the variables `HTTPS_PROXY` and `NO_PROXY` of the service count. On Windows a service also has the variables that are set for the whole computer.

## Ask an address directly

Name it in `no_proxy`: a host, a domain with everything below it, an address or a network, without a port.

```toml
no_proxy = ["partner.example", "203.0.113.7", "198.51.100.0/24"]
```

A server in your network whose name leads to a private address needs no entry. There is one exception: an AI model that Frontier reaches by a name inside your network. Name its host in `no_proxy` on the Node.

## A proxy that opens the connections

Some proxies open each connection, look into it and sign it with an authority of your company. Name the certificate of this authority, as a PEM file:

```toml
proxy_certificates_file = "etc/proxy-authority.pem"
```

It counts only for what goes through the proxy. Git checks certificates itself. So for scans of code servers, name the same file as the authority for Git too: in the Node Policy, or in `git_ca_file` under `[keystone]` of the Control Plane.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "Only https addresses go through the proxy, an http address is asked directly" | The address starts with `http`, and this computer cannot reach it directly. | Use the `https` address, or open the way in your firewall. |
| The service does not start and names a setting that begins with `network.` | The address is not complete, a file cannot be read, or an account has no password. | Do what the sentence says. |
| The certificate is not trusted | The proxy opens the connections. | Set `proxy_certificates_file`. |
| A server in your network is not reached any more | Its name leads to a public address. | Name it in `no_proxy`. |

## Next steps

- [Update Nodes, Indexers and the Control Plane](update-software.md)
- [Change an installed component](change-an-installation.md)
- [Add an integration from the Catalog](../administration/add-an-integration.md)

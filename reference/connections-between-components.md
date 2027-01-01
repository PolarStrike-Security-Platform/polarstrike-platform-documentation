---
description: "Every connection between the Control Plane, the Indexers, the Nodes and the database of the PolarStrike Security Platform, how each side proves who it is, and how fast a withdrawn certificate stops counting."
tags: [Platform, Reference, Security, Network]
publishedAt: "2026-12-24"
updatedAt: "2027-01-01"
---

# Connections between components

Components of the PolarStrike Security Platform never trust each other because of the network they are in. Every connection between two of them is mutual TLS: both sides show a certificate, and both sides check it. That holds for two components on the same computer too. No setting turns it off.

A certificate alone opens nothing, because the same authority signs for all components. Each certificate says which component it belongs to, which kind of component that is and to which tenant it belongs, and only the Control Plane writes that. Both sides look at it:

- **The caller** speaks only with the kind of component it wanted, at the address it wanted. A Node sends its Telemetry only to an Indexer of its own tenant. The Control Plane, a Node with the role `gateway` and an Indexer that asks another Indexer accept only the one component that the Control Plane named.
- **The other side** answers only the requests that this kind of component may make.

## All connections

The ports are the ones a new installation has. See [Services, folders and ports](services-folders-and-ports.md#ports).

| Who connects | To | Port | What the certificate of the caller opens |
| --- | --- | --- | --- |
| Node | Control Plane | 8453 | The requests about this Node itself, and those of the [roles](node-roles.md) that the Control Plane gave it |
| Control Plane | Another Control Plane of the deployment | 8453 | Passing on the requests of people, programs and Nodes, each with a [pass](#a-request-between-two-control-planes), and the files that both keep |
| Linked deployment | Main deployment | 8453 | The record of this deployment |
| Node | Atlas Indexer, Forecast Indexer | 8444, 8445 | Sending Telemetry of its own tenant. It cannot search, change or delete anything |
| Indexer | Another Indexer of the same technology and tenant | 8444, 8445 | Keeping a copy, and bringing back a file that is damaged |
| Control Plane | Atlas Indexer, Forecast Indexer | 8444, 8445 | Settings, orders, searches, health and updates. An Indexer calls the Control Plane only once, [to join](#what-needs-no-client-certificate) |
| Node with the role `gateway` | Node with the role `engine` | 8081 | Asking for a verdict, as long as the caller has the role `gateway` |
| Control Plane | Its database service | 5433 | The database. Only on this computer |
| Database service | Its database server | 5434 | The database. Only on this computer |
| Database service of a Control Plane | Database service of another Control Plane | 8454 | The database, with the rights of its own Control Plane and no others. See [between the databases](#between-the-databases-of-two-control-planes) |
| Control Plane | The web server of the Console | 8100 | The pages of the Console. Only on this computer. Both certificates are made at the start and are never written to a disk |

A request that the certificate does not open is refused, and the Control Plane writes a [record](events/control-plane.md) about it.

## A request between two Control Planes

The Control Plane that leads can give a request for a technology to another one. The certificate alone is not enough for that. Each request carries a pass that the first Control Plane signs with the key of its certificate:

- The pass names the person, the API key or the component, the tenant, the address and the size of the request. It opens this one request at this one Control Plane, for at most one hour. When a letter of it changed, the request is refused.
- The session cookie and the API key stay at the leader. The other Control Plane gets only their number, and looks itself whether the session or the key is valid and may do this.
- Only the leader can make a pass for a person. One that led before and has not noticed the change is refused.
- An answer comes back only with the kinds of content that this route has. A cookie, a page or an address outside of the platform never reaches the browser, and the Control Plane writes a [record](events/control-plane.md) about it.

## A call from one technology to another

When Polaris searches the events of Atlas, or Atlas asks the platform to open a secret, one technology asks another. The question goes to a Control Plane that has the other technology, over the same port 8453:

- Each question has a name in a fixed list, and the list says which technologies may ask it. Everything else is refused, whoever asks.
- The question carries the pass of the person who started the work. The other Control Plane looks itself whether this person may do it. A job without a person asks as its technology, and can do no more than this technology may do.
- A question that changes something has a number. The same number twice changes something once, also when the connection was cut before the answer arrived.
- What needs no answer waits in the database until the other technology has taken it. While that technology does not run, it is tried again every minute. When the technology refuses it, it is set aside with the reason. The Control Plane writes a [record](events/control-plane.md) about both.
- When both technologies run on the same Control Plane, nothing goes over the network. The checks are the same.

## Between the databases of two Control Planes

A Control Plane on another host works with the data through port 8454. Where a firewall closes this port, the same connection goes over port 8453. The Control Plane there passes it on and cannot read it. The keys of the authority are in the database itself, so this one connection does not ask the authority:

- Each host makes a key of its own when it joins. The Control Plane signs a list of these keys, and every host keeps the list. A host whose key is not in it gets no answer, and there is no password that could open the port.
- A Control Plane that you remove loses its open connections at once, and every host remembers it. It comes back only when it joins again, with another key.
- Without a second Control Plane the port is closed.

When a computer that does not belong to the deployment tries the port, the Control Plane writes a [record](events/control-plane.md) with its address.

## When a certificate stops counting

A certificate ends by itself, and every component renews its own in time. You can also take it away: **Revoke access** of a Node, **Remove** an Indexer or a Control Plane.

| Where the withdrawn certificate is shown | How fast it is refused, also on a connection that is open |
| --- | --- |
| Control Plane | With the next request |
| Database of the Control Plane, from another Control Plane | At once |
| Atlas Indexer, Forecast Indexer | Within a few seconds. The Control Plane that directs the Indexers gives each of them the new list |
| Node with the role `engine` | Within 90 seconds |

An Indexer that no Control Plane can reach goes on with the last list it has, so that no Telemetry is lost. An engine that cannot reach it admits nobody after 90 seconds.

## What needs no client certificate

| Who asks | Where | Why |
| --- | --- | --- |
| A computer that joins | Control Plane, 8443 | It has no certificate yet. The join command names the authority of the Control Plane or its fingerprint, so the computer knows whom it asks, and an [enrollment token](../concepts/how-enrollment-works.md) proves what it may become. A Node gets a certificate and nothing else. An Indexer gets its certificate when the Control Plane calls it |
| A Node whose certificate ended while it was switched off | Control Plane, 8443 | It proves itself with a key that it registered while its certificate was valid. It gets its new certificate and nothing else. An Indexer gets a new one when the Control Plane calls it, which knows it by its key |
| A Node or an Indexer that is being removed | Control Plane, 8443 | It asks whether the uninstall token is right, and the answer is yes or no |
| A new computer that takes over the license of an old one | The old Control Plane, 8443 | The license names the authority of the old computer and the key of the new one, and both are checked |
| A load balancer or a health check | `/healthz` and `/readyz` of a Control Plane or a Node | The answer is one word: ready or not. An Indexer has no such address. Ask `status` on its computer |
| Setup and the update service | On the same computer | They use a pipe or a socket of the operating system, which says which account asks |
| People, API programs and the Keystone Scanner | Control Plane, 8443 | They are not components. They use HTTPS and sign in, or have an API key |

## Next steps

- [Services, folders and ports](services-folders-and-ports.md)
- [How enrollment works](../concepts/how-enrollment-works.md)
- [Manage a Node](../infrastructure/manage-a-node.md)
- [Manage an Indexer](../infrastructure/manage-an-indexer.md)

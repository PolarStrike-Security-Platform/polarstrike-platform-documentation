---
description: "Send a copy of the platform's own records, such as the audit trail, alerts and logs, to your SIEM or another syslog server, over UDP, TCP or TLS."
tags: [Platform, Administration, Syslog]
publishedAt: "2026-12-15"
updatedAt: "2026-12-27"
---

# Send records to a syslog server

The platform keeps records about itself in an Index: what people did, and how every component is doing. A syslog server gets a copy of the records you choose. The Index keeps them either way, and neither waits for the other. What a technology found, such as an alert, is kept in no Index: it is on the pages of the technology, and a syslog server can get a copy of it too.

| You want to | Read |
| --- | --- |
| Know which records there are | [Choose the records](#choose-the-records) |
| Send them to a SIEM | [Add a syslog server](#add-a-syslog-server) |
| Check that they arrive | [Send a test event](#send-a-test-event) |
| Read what arrives | [Read the records on the server](#read-the-records-on-the-server) |
| Know what happens during an outage | [When the server does not answer](#when-the-server-does-not-answer) |

## Before you begin

- The address and the port of the server, and whether it takes UDP, TCP or TLS.
- For TLS with your own certificate authority: its certificate as PEM text, in a file or ready to paste.
- Control Planes, Nodes and Indexers send their records themselves, so each of them must reach the server.

## Choose the scope

A syslog server belongs to the scope it is added in.

| Scope | Where | What the server can get |
| --- | --- | --- |
| A tenant | **Tenant settings**, **Syslog servers** | The records of that tenant: its Nodes and Indexers, its people, its alerts and its technologies. |
| The platform | **Configuration** in Platform administration, **Syslog servers** | The records of the Control Plane itself. With **Records of every tenant**, also those of every tenant. |

Data that Nodes collect for you, such as Windows events, is never sent. Only the records of the platform about itself are.

## Choose the records

| Records | What is in them | Index |
| --- | --- | --- |
| **Logs** | What Nodes, Indexers and the Control Plane report about themselves | `internal` |
| **Metrics** | Load, room and health of every component | `metrics` |
| **Audit trail** | What people did, changed or were refused | `audit` |
| **Searches and reads** | Who searched which data | `audit` |
| **Alerts** | Every change of an alert | None: the application shows them |
| **Technology events** | What each technology finds, decides and does | None: the application shows them |

Each kind has its own lowest severity. **Every record** sends all of them, **Medium and higher** leaves out what only informs.

**Telemetry**, above **Syslog servers**, shows for each kind the Index that holds it and the servers that get a copy.

## Add a syslog server

1. Select **Add server**.
2. Enter a **Name** and the **Address**: a name or an IP address, without a port.
3. Choose the **Transport**. **TLS** encrypts the records and is the usual choice. **TCP** does not encrypt them. **UDP** does not encrypt them and gives no answer, so a record that is lost on the way stays lost.
4. Check the **Port**: 6514 is usual for TLS, 514 for TCP and UDP.
5. Choose the **Format** your server reads. See [Read the records on the server](#read-the-records-on-the-server).
6. For TCP and TLS, choose what stands **Between records**. **A new line** suits most servers. **The length in front** is the octet counting of RFC 6587.
7. For TLS, keep **Check the certificate of the server** on. When your own authority signed the certificate, give the certificate of that authority under **Certificate of the authority (PEM), when this machine does not know it**. Paste it, or select **Choose a file** below the field to read it from its file.
8. Under **Records**, choose the kinds and the lowest severity of each.
9. Select **Send a test event**, then **Add server**.

A new server gets the records from now on, not the earlier ones. Changes apply within seconds and need no restart.

## Send a test event

**Send a test event**, in the sheet of a server, sends one event with the settings as they stand in the sheet, saved or not.

| You see | What it means |
| --- | --- |
| **The server took the event** | The connection works. The line names the address and how long it took. |
| **The event was sent** | It left over UDP, which gives no answer. Look for it on the server. |
| **The server did not take the event** | The line below says why, for example that the certificate is not trusted. |

The test comes from the Control Plane. A Node in another network may still not reach the server.

## Read the records on the server

Every record has a code in `event.code`, for example `CP-6039` for a sign-in. The code never changes its meaning, so filters and rules can use it.

**RFC 5424** puts the record as JSON behind the standard head:

```text
<109>1 2026-12-15T08:12:40.120Z cp-01 polarstrike-audit - CP-6039 - {"@timestamp":"2026-12-15T08:12:40.120Z","severity":"low","message":"Signed in | refused","event":{"code":"CP-6039","action":"auth.login","outcome":"denied"},"actor":{"name":"anna"}}
```

**CEF** is for servers such as ArcSight and QRadar. The head names the program that sends: `control-plane`, `indexer` or `node`. The complete record stands in `cs1`:

```text
<109>Dec 15 08:12:40 cp-01 CEF:0|PolarStrike|control-plane|1.2.3|CP-6039|Signed in \| refused|3|rt=Dec 15 2026 08:12:40.120 UTC outcome=denied suser=anna msg=Signed in | refused cs1Label=record cs1={…}
```

**JSON** sends the record alone, one on each line.

| Severity | RFC 5424 | CEF |
| --- | --- | --- |
| Info | 6 | 1 |
| Low | 5 | 3 |
| Medium | 4 | 5 |
| High | 3 | 8 |
| Critical | 2 | 10 |

## When the server does not answer

Each Control Plane, Node and Indexer keeps the records for a server on its own disk until the server takes them, also through a restart. **Room for waiting records on each machine (MB)** sets how much. When it is used up, the oldest records leave first and are counted. When a server gets the records of several tenants, those of each tenant wait by themselves: half of the room is for the audit records of the platform, a quarter for its other records, and a quarter for all tenants in equal parts. Room that nobody needs is lent to the others. The one that is furthest above its part loses records first, and the event **Records for a syslog server were left out** names that tenant. When a machine is lost, the records that wait on it do not reach the server. The audit trail itself is in the database.

**Syslog servers** shows for each server:

| Column | What it shows |
| --- | --- |
| **State** | **Working**, **Not reached** with the reason, **Nothing sent yet** or **Off**. |
| **Waiting** | The records that wait, their size, and how many were left out. |
| **Last sent** | When the server last took a record. |

The numbers come from the Control Planes. Nodes and Indexers write into their own log when a server does not answer.

## Choose the servers in a policy

A Node Policy and an Indexer Policy can send their records to fewer servers of the tenant. Under **Own records on syslog servers**, choose **Every server of this tenant**, **Chosen servers** or **No server of this tenant**. A server of the platform gets what it asks for either way.

## Turn off or delete a server

Select the row of the server, then **Turn off** or **Delete**. Records that wait for it are removed, and it does not get them later. What it has already stays there.

## Who can do what

| You want to | Permission |
| --- | --- |
| See the syslog servers | `telemetry:read` |
| Add, change, test and delete them | `telemetry:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The server closed the connection right after the event | It expects another format or another separation of records. | Change **Format** or **Between records**. |
| The certificate is not trusted | Your own authority signed it. | Paste the certificate of the authority, or choose its file. |
| "is an address that nothing is sent to" | It is a link-local, multicast or other special address, or the address where a cloud gives a computer its credentials. A tenant's server cannot be the machine of the Control Plane either. | Use the address of the server in your network. |
| The test works, but the records of a Node are missing | That Node cannot reach the server, or its policy leaves it out. | Check the log of the Node and its policy. |

## Next steps

- [Review the audit trail](review-the-audit-trail.md)
- [Change Control Plane configuration](change-configuration.md)
- [Create and publish a Node Policy](../infrastructure/publish-a-node-policy.md)

---
description: "The form of every record the platform writes about itself: its fields, its severities, its codes, the Index it goes to, and how to search for it."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-24"
---

# Records of the platform

The Control Plane, Nodes, Indexers and every technology of the platform write about themselves in one form. Every event has a code. The code never changes its meaning, and this reference explains each one.

| You have | Read |
| --- | --- |
| A code, such as `NODE-2004` | [Find a code](#find-a-code) |
| A record, and you want to know its fields | [The form of a record](#the-form-of-a-record) |
| A search to write | [Search for the records](#search-for-the-records) |
| A measurement, such as `host.cpu_percent` | [Platform metrics](platform-metrics.md) |

## The form of a record

```json
{
  "@timestamp": "2026-12-15T08:12:40.120Z",
  "severity": "medium",
  "message": "A mailbox could not be read",
  "event": { "code": "CP-2017", "action": "mail.inbox_failed", "kind": "log", "outcome": "failure" },
  "service": { "name": "control-plane", "instance": "cp-01", "version": "1.2.3" },
  "mail": { "inbox": "support@example.com" },
  "error": { "message": "The server did not answer in 10 seconds" }
}
```

| Field | What it holds |
| --- | --- |
| `@timestamp` | When it happened, in UTC. |
| `severity` | `info`, `low`, `medium`, `high` or `critical`. See [Severities](#severities). In a search it is `_severity`. |
| `message` | What happened, in one short sentence. It is the same for every record with this code. In a search it is `_message`. |
| `event.code` | The code. Use it in filters and rules. |
| `event.action` | The name of the event, for example `mail.inbox_failed`. |
| `event.kind` | `log`, `audit`, `security`, `alert` or `metric`. |
| `event.outcome` | `success`, `failure` or `denied`, where an event has one. |
| `service.name`, `service.instance`, `service.version` | The program that wrote it, the name of that Control Plane, Node or Indexer, and its version. |
| `actor.name`, `actor.id`, `actor.type`, `actor.address` | Who did it, in a record about a person, an API key or a service. |
| `target.name`, `target.id`, `target.type` | What it was done to. |
| `error.message`, `error.code` | Why it failed. |
| `request.id`, `correlation_id` | What belongs together. |

The other blocks hold what that event is about, such as `mail`, `index` or `policy`. They hold no passwords, no keys and no text of your conversations.

## Severities

| Severity | What it means | What to do |
| --- | --- | --- |
| `info` | It works as it should. | Nothing. |
| `low` | Worth knowing. Nothing is broken, or it repairs itself. | Look when it repeats. |
| `medium` | Something does not work, and the rest goes on. | Look today. |
| `high` | Something important does not work, or somebody did something that needs a look. | Look now. |
| `critical` | The component cannot work, or data is in danger. | Act at once. |

## How a code is built

`NODE-2004` is event 2004 of a Node. The letters name who wrote the record, the first digit the topic.

| Letters | Who writes it |
| --- | --- |
| `CP` | The Control Plane, with Vela |
| `NODE` | A Node |
| `INDEXER` | An Indexer |
| `CORE` | A part that every component contains |
| `ATLAS`, `FRONTIER`, `KEYSTONE`, `POLARIS`, `FORECAST` | The technology of that name |

| First digit | Topic |
| --- | --- |
| 1 | Start, stop and update |
| 2 | Connection |
| 3 | Data |
| 4 | Room and load |
| 5 | Settings and policies |
| 6 | Access and security |
| 7 | Work |
| 8 | Findings and decisions |
| 9 | Program fault |

## Find a code

In Atlas Discover, open the record. The sheet shows the record as it was written and, above its fields, what the event means, what usually causes it and what to do. When the record names an error, the sheet explains `error.code` the same way.

These words come from two tables of the pack **Security Platform Essentials**: `platform_events` for `event.code` and `platform_errors` for `error.code`. They are added when a record of `internal` or `audit` is read, so they take no room on the Indexer. The pack **Frontier Essentials** brings the same table for the decisions of a gateway in the Index `frontier`.

Without the Console, look the code up here:

| Code | Page |
| --- | --- |
| `CP` | [Control Plane events](events/control-plane.md), [Control Plane audit trail](events/control-plane-audit.md) |
| `NODE` | [Node events](events/nodes.md) |
| `INDEXER` | [Indexer events](events/indexers.md) |
| `CORE` | [Events of every component](events/every-component.md) |
| `ATLAS` | [Atlas events](events/atlas.md), [Atlas audit trail](events/atlas-audit.md) |
| `FRONTIER` | [Frontier events](events/frontier.md) |
| `KEYSTONE` | [Keystone events](events/keystone.md) |
| `POLARIS` | [Polaris events](events/polaris.md) |
| `FORECAST` | [Forecast events](events/forecast.md), [Forecast audit trail](events/forecast-audit.md) |

## Search for the records

| Records | Index | Kept for |
| --- | --- | --- |
| What components report about themselves | `internal` | 14 days |
| Measurements | `metrics` | 30 days, every value as it was measured |
| What people did, changed or were refused | `audit` | 1 year |
| Who searched which data | `audit`, with the `data_stream` `polarstrike.indexer.access` | 1 year |

What an application finds or decides, alerts and their history included, is kept in no Index. The application shows it, and **Telemetry** can send a copy to your syslog servers. The decisions of a Frontier gateway about its traffic are the exception: the Node writes them, like the traffic log of a firewall, to the Index that its Node Policy names in **Default Index**.

Every record of a search carries the words of its code by itself. After `stats`, the counted rows are new rows, so add the words again with `lookup`.

What went wrong in the chosen time, the most frequent first, with what to do:

{% code title="Platform Logs Data View | warnings by code, with what to do" %}
```strikeql
_index = "internal" AND _severity IN ("medium", "high", "critical")
| stats count BY event.code, _message
| lookup platform_events event.code OUTPUT event_meaning, event_what_to_do
| sort -count
```
{% endcode %}

What one person was refused:

{% code title="Audit Data View | everything one person was refused" %}
```strikeql
_index = "audit" AND event.outcome = "denied" AND actor.name = "j.smith"
```
{% endcode %}

Why changes failed, in words:

{% code title="Audit Data View | failed changes by reason" %}
```strikeql
_index = "audit" AND event.outcome = "failure"
| stats count BY error.code
| lookup platform_errors error.code OUTPUT error_reason, error_cause, error_what_to_do
| sort -count
```
{% endcode %}

Forecast keeps the history of its intelligence records on its own Indexer. You see it in Forecast on the page of each record, under **Activity**.

## Next steps

- [Send records to a syslog server](../administration/send-records-to-a-syslog-server.md)
- [Review the audit trail](../administration/review-the-audit-trail.md)
- [Error messages and codes](error-codes.md)

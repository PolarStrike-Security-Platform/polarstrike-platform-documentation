---
description: "Look up a measurement of a Node, an Indexer or the Control Plane: what it is, how it is measured and its unit."
tags: [Platform, Reference, Metrics]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
---

# Platform metrics

Nodes, Indexers and the Control Plane measure themselves and write what they measured to the Index `metrics`. See [Records of the platform](platform-records.md) for the form of a record.

Each component writes two kinds of records. `event.action` tells them apart:

| Record | When | What is in it |
| --- | --- | --- |
| `node.load`, `indexer.load`, `control_plane.load` | Every minute | The numbers alone. |
| `node.state`, `indexer.state`, `control_plane.state` | When a state changed, and once an hour | Everything, with names, versions and settings. |

**Measured** says how to read a number:

| Measured | What it is |
| --- | --- |
| Value now | The value at that moment. It goes up and down. Where more than one was read in a minute, it is their average, and the highest stands beside it. |
| Amount | What was added in that minute, so a sum over records is right. The number since the start of the component has `_total` behind its name. |
| State | A name, a version, a setting or a state. It stands in the `state` records. |

A `*` in a name stands for one name of your installation, such as a disk or a detection model.

## Access

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `access.lost` | Reads missing in that record because too many waited | Amount | Number |
| `access.recorded` | Reads noted in the record of who searched which data | Amount | Number |

## Collector

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `collector.active_sources` | Sources being read | Value now | Number |
| `collector.batches_emitted` | Groups of records handed to delivery | Amount | Number |
| `collector.bytes_collected` | Size of the records read | Amount | Bytes |
| `collector.configured_inputs` | Sources in the Node Policy | State | Number |
| `collector.drop_oldest` | Whether the oldest waiting records are deleted when their room is used up | State | Yes or no |
| `collector.enabled_inputs` | Sources that are turned on | State | Number |
| `collector.inputs.bytes` | Size of the records read from the source | Amount | Bytes |
| `collector.inputs.cut_records` | Records above the size limit of which only the start was delivered | Amount | Number |
| `collector.inputs.dataset` | Dataset of its records | State | Text |
| `collector.inputs.enabled` | Whether the source is turned on | State | Yes or no |
| `collector.inputs.errors` | Failures of the source | Amount | Number |
| `collector.inputs.index` | Index its records go to | State | Text |
| `collector.inputs.input_hash` | Fingerprint of its settings | State | Text |
| `collector.inputs.issues` | Open failures of the source, by the step that failed | State | Text |
| `collector.inputs.issues.*.observed_at_unix` | When the failure was last seen | Value now | Time, in seconds since 1970 |
| `collector.inputs.kind` | Way the source is read | State | Text |
| `collector.inputs.last_checkpoint_success_unix` | When its position was last saved | Value now | Time, in seconds since 1970 |
| `collector.inputs.last_custody_success_unix` | When its records were last taken over for delivery | Value now | Time, in seconds since 1970 |
| `collector.inputs.last_gap.message` | Newest gap in what was collected, and why | State | Text |
| `collector.inputs.last_gap.observed_at_unix` | When that gap was found | Value now | Time, in seconds since 1970 |
| `collector.inputs.last_read_success_unix` | When it was last read without a failure | Value now | Time, in seconds since 1970 |
| `collector.inputs.last_reconciliation_success_unix` | When its position was last compared with what was delivered | Value now | Time, in seconds since 1970 |
| `collector.inputs.last_unix` | When its newest record was read | Value now | Time, in seconds since 1970 |
| `collector.inputs.name` | Name of the source in the Node Policy | State | Text |
| `collector.inputs.policy_revision` | Revision of the Node Policy it runs with | State | Number |
| `collector.inputs.poll_interval_seconds` | Time between two looks at the source | State | Seconds |
| `collector.inputs.records` | Records read from the source | Amount | Number |
| `collector.inputs.source_id` | Source it belongs to | State | Text |
| `collector.inputs.source_instance_id` | Set-up of the source it belongs to | State | Text |
| `collector.inputs.source_version_id` | Version of the source it was set up with | State | Text |
| `collector.inputs.started_at_unix` | When reading of the source started | State | Time, in seconds since 1970 |
| `collector.inputs.syslog_receiver.incomplete_or_invalid_frames` | Syslog messages that could not be read | Amount | Number |
| `collector.inputs.syslog_receiver.tls_handshake_failures` | Syslog connections whose encryption failed | Amount | Number |
| `collector.inputs.syslog_receiver.udp_queue_drops` | Syslog messages lost because too many waited | Amount | Number |
| `collector.inputs.unavailable_files` | Files whose disk or share cannot be reached | Value now | Number |
| `collector.inputs.unavailable_since_unix` | Since when the first of these files cannot be reached | Value now | Time, in seconds since 1970 |
| `collector.inputs.unreadable_items` | Damaged objects and messages that were passed over | Amount | Number |
| `collector.inputs.waits_for` | Indexers the source waits for, because too many logs already wait for them | State | Text |
| `collector.last_collect_unix` | When the newest record was read | Value now | Time, in seconds since 1970 |
| `collector.max_kbps` | Most the collector may send | State | Kilobits a second |
| `collector.paused` | Whether sources wait, because too many logs already wait for their Indexer | State | Yes or no |
| `collector.read_errors` | Attempts to read a source that failed | Amount | Number |
| `collector.receipts.bytes` | Room the proofs of delivery take | Value now | Bytes |
| `collector.receipts.failed` | Whether the newest proof could not be saved | State | Yes or no |
| `collector.receipts.limit_bytes` | Most room these proofs may take | State | Bytes |
| `collector.records_collected` | Records read from the sources | Amount | Number |
| `collector.running` | Whether the collector runs | State | Yes or no |
| `collector.spool.bytes_used` | Room the waiting records take | Value now | Bytes |
| `collector.spool.cap_bytes` | Most room waiting records may take | State | Bytes |
| `collector.spool.dropped` | Batches of records that were lost | Amount | Number |
| `collector.spool.durable` | Whether waiting records are kept on the disk | State | Yes or no |
| `collector.spool.entries` | Batches of records that wait to be delivered | Value now | Number |
| `collector.spool.fill_ratio` | Part of that room in use | Value now | Share from 0 to 1 |
| `collector.spool.high_watermark_bytes` | Most room taken since the start | Value now | Bytes |

## Compute

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `compute` | Device the detection models run on | State | Text |
| `compute.model_costs_ns.*.avg_ns` | Average time of a detection model | Value now | Nanoseconds |
| `compute.model_costs_ns.*.count` | Uses of a detection model | Amount | Number |
| `compute.model_costs_ns.*.last_ns` | Newest time of a detection model | Value now | Nanoseconds |

## Control plane

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `control_plane.replica` | Name of this running copy | State | Text |
| `control_plane.role` | Whether it is the leader, a replica or a federated one | State | Text |

## Database

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `database.connections` | Open connections to the database | Value now | Number |
| `database.connections_idle` | Connections nobody uses right now | Value now | Number |
| `database.healthy` | Whether the database answers | State | Yes or no |

## Detection models

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `detection_models` | Detection models with state, version and what is wrong with them | State | Text |

## Disks

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `disks.items.available_bytes` | Free room on the disk | Value now | Bytes |
| `disks.items.file_system` | File system of the disk | State | Text |
| `disks.items.kind` | Kind of disk | State | Text |
| `disks.items.mount_point` | Where the disk is mounted | State | Text |
| `disks.items.name` | Name of a disk | State | Text |
| `disks.items.removable` | Whether the disk can be taken out | State | Yes or no |
| `disks.items.status` | Whether the disk could be read | State | Text |
| `disks.items.total_bytes` | Size of the disk | State | Bytes |
| `disks.items.used_bytes` | Room used on the disk | Value now | Bytes |
| `disks.items.utilization_percent` | Room used on the disk | Value now | Percent |
| `disks.total` | Disks of the host | State | Number |

## Engine

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `engine.inspections` | Texts inspected for gateways on other Nodes | Amount | Number |

## Firewall

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `firewall.ai_ioc` | Texts with a known indicator | Amount | Number |
| `firewall.blocked` | Requests and answers blocked | Amount | Number |
| `firewall.challenged` | Requests that wait for a person | Amount | Number |
| `firewall.clean_pass` | Texts that passed untouched | Amount | Number |
| `firewall.clean_pass_rate` | Part of the texts that passed untouched | Value now | Share from 0 to 1 |
| `firewall.inspection_us_max` | Longest inspection since the start | Value now | Microseconds |
| `firewall.inspection_us_mean` | Average time of an inspection | Value now | Microseconds |
| `firewall.inspection_us` | Time spent on inspection | Amount | Microseconds |
| `firewall.inspections` | Requests and answers inspected | Amount | Number |
| `firewall.memory_poisoned` | Harmful memory writes refused | Amount | Number |
| `firewall.quarantined` | Requests and answers held back | Amount | Number |
| `firewall.redacted` | Requests and answers in which values were hidden | Amount | Number |
| `firewall.review_rate` | Part of the texts a person has to look at | Value now | Share from 0 to 1 |
| `firewall.semantic_shed` | Texts checked without the model because it was busy | Amount | Number |
| `firewall.session_trips` | Conversations that were contained | Amount | Number |
| `firewall.shadowed` | Decisions that were only recorded | Amount | Number |

## Gateway

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `gateway.at_work` | Requests being handled | Value now | Number |
| `gateway.engines.available` | Whether that Node can be used | State | Yes or no |
| `gateway.engines.circuit` | Whether texts are sent to that Node | State | Text |
| `gateway.engines.latency_us` | Time until that Node answers | Value now | Microseconds |
| `gateway.engines.name` | Node that inspects for this gateway | State | Text |
| `gateway.engines.waiting` | Texts that wait for that Node | Value now | Number |
| `gateway.room_for` | Most requests handled at once | State | Number |
| `gateway.upstreams.available` | Whether the model answers | State | Yes or no |
| `gateway.upstreams.circuit` | Whether requests are sent to the model | State | Text |
| `gateway.upstreams.latency_us` | Time until the model answers | Value now | Microseconds |
| `gateway.upstreams.name` | Address of a model | State | Text |
| `gateway.upstreams.waiting` | Requests that wait for the model | Value now | Number |

## Host

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `host.cpu_percent` | Processor time in use on the host | Value now | Percent |
| `host.disk_bytes` | Room used on the disks of the host | Value now | Bytes |
| `host.disk_total_bytes` | Size of the disks of the host | Value now | Bytes |
| `host.memory_bytes` | Memory in use on the host | Value now | Bytes |
| `host.memory_percent` | Memory in use on the host | Value now | Percent |
| `host.memory_total_bytes` | Memory the host has | Value now | Bytes |

## Http

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `http.errors` | Requests that ended with a fault of the server | Amount | Number |
| `http.requests` | Requests answered | Amount | Number |

## Identity

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `identity.cert_expiry_days` | Days the certificate of the Node is still valid | Value now | Days |

## Indicator matches

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `indicator_matches.at_limit` | Whether that room is used up | State | Yes or no |
| `indicator_matches.delivered` | Matches the Control Plane took over | Amount | Number |
| `indicator_matches.failure` | Last failure of a delivery | State | Text |
| `indicator_matches.refused` | Matches that could not be saved | Amount | Number |
| `indicator_matches.saved` | Matches saved for delivery | Amount | Number |
| `indicator_matches.storage` | State of the room for matches | State | Text |
| `indicator_matches.unconfirmed` | Matches whose saving was not confirmed in time | Amount | Number |
| `indicator_matches.unreadable` | Matches that can no longer be read | Value now | Number |
| `indicator_matches.waiting` | Matches that wait to be delivered | Value now | Number |
| `indicator_matches.waiting_bytes` | Room these matches take | Value now | Bytes |

## Indicator policy

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `indicator_policy.error` | Why the indicators could not be loaded | State | Text |
| `indicator_policy.published_indicator_count` | Indicators the Control Plane published | Value now | Number |
| `indicator_policy.revision` | Revision of the indicators | State | Text |
| `indicator_policy.state` | Whether the indicators are loaded | State | Text |
| `indicator_policy.stored_indicator_count` | Indicators the Node looks for | Value now | Number |

## Ingest

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `ingest.dropped` | Records a rule of an Index drops on purpose | Amount | Number |
| `ingest.in_memory` | Accepted records that are not in their final file yet | Value now | Number |
| `ingest.partly_parsed` | Records the rules read only in part, stored with what was read | Amount | Number |
| `ingest.records` | Records stored | Amount | Number |
| `ingest.recovery_lost` | Accepted records that could not be read after a stop | Amount | Number |
| `ingest.refused_busy` | Requests refused because too many came at once | Amount | Number |
| `ingest.refused_disk` | Requests refused because the disk is almost full | Amount | Number |
| `ingest.refused_quota` | Requests refused because the daily amount is used up | Amount | Number |
| `ingest.refused_rate` | Requests refused because one sender sent too fast | Amount | Number |
| `ingest.rerouted` | Records a rule sends to another Index | Amount | Number |
| `ingest.unknown_names` | Names from newer senders that this version does not know, left out | Amount | Number |
| `ingest.waiting` | Requests that store records right now | Value now | Number |

## Latency

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `latency.engine_ms` | Time until the inspection answers | Value now | Milliseconds |

## Load

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `load.active_requests` | Requests and jobs being worked on | Value now | Number |

## Logs

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `logs.lost` | Log lines left out because too many came at once | Amount | Number |

## Node

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `node.role` | First role of the Node | State | Text |
| `node.roles` | Every role of the Node | State | Text |

## Outbox

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `outbox.waiting` | Messages that wait for delivery | Value now | Number |

## Pipeline

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `pipeline.buffer_limit_bytes` | Most room waiting records may take | State | Bytes |
| `pipeline.buffered_bytes` | Room the waiting records take on the disk | Value now | Bytes |
| `pipeline.telemetry_buffered` | Batches of records that wait to be delivered | Value now | Number |
| `pipeline.telemetry_dropped` | Batches of records that were lost | Amount | Number |

## Posture

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `posture` | Whether the gateway protects traffic | State | Text |

## Process

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `process.memory_bytes` | Memory the component uses | Value now | Bytes |
| `process.pid` | Number of the process | State | Number |

## Query

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `query.cache_hits` | File reads answered from memory | Amount | Number |
| `query.cache_misses` | File reads that went to the disk | Amount | Number |
| `query.count` | Searches answered | Amount | Number |
| `query.longest_ms` | The longest search of this minute | Value now | Milliseconds |
| `query.longest_wait_ms` | How long the longest waiting search has waited | Value now | Milliseconds |
| `query.memory_bytes` | Memory the searches use | Value now | Bytes |
| `query.memory_limit_bytes` | Memory the searches may use | State | Bytes |
| `query.refused` | Searches and live views refused because the Indexer was full | Amount | Number |
| `query.running` | Searches that run right now | Value now | Number |
| `query.slow` | Searches slower than the limit in query.slow_limit_ms | Amount | Number |
| `query.slow_limit_ms` | From when on a search counts as slow | State | Milliseconds |
| `query.timed_out` | Searches that ended at their time limit | Amount | Number |
| `query.very_slow` | Searches far slower than that | Amount | Number |
| `query.waiting` | Searches that wait for their turn | Value now | Number |
| `query.waiting_for_memory` | Running searches that wait for memory | Value now | Number |

## Replication

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `replication.sent` | Files sent to the copies on other Indexers | Amount | Number |
| `replication.unconfirmed` | Times not enough copies confirmed a file | Amount | Number |
| `replication.waiting` | Files that wait to be sent to a copy | Value now | Number |

## Runtime

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `runtime.status` | Health of the Node | State | Text |
| `runtime.uptime_seconds` | Time since the component started | Value now | Seconds |

## Spool

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `spool.bytes` | Telemetry that waits on the disk | Value now | Bytes |
| `spool.files` | Files that hold it | Value now | Number |

## Storage

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `storage.disk` | The disk the data lies on, as disks.items.name names it | State | Text |
| `storage.files` | Files with stored records | Value now | Number |
| `storage.indexes` | Indexes on this Indexer | Value now | Number |
| `storage.left_bytes` | Room left until the Indexer takes no new logs | Value now | Bytes |
| `storage.size_bytes` | Size of the disk the data lies on | Value now | Bytes |
| `storage.usable_bytes` | What the Indexer may use of that disk: its size less the reserve | Value now | Bytes |
| `storage.used_bytes` | What is used of the usable room, by the Indexer and everything else on the disk | Value now | Bytes |
| `storage.used_percent` | Used part of the usable room. At 100 the Indexer takes no new logs | Value now | Percent |

## Workers

| Field | What it is | Measured | Unit |
| --- | --- | --- | --- |
| `workers.total` | Background workers | Value now | Number |
| `workers.unhealthy` | Workers that fail or stand still | Value now | Number |
| `workers.unhealthy_names` | Names of those workers | State | Text |

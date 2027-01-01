---
description: "Understand the license states a technology can be in, what each one still allows, and how the Console tells you."
tags: [Platform, Licensing]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Licensing states

A License grants technologies, their features and their limits to the whole deployment. Every tenant and every Control Plane shares it, and replicas are included: a replica of the Control Plane and the copies on other Indexers need nothing more. The License goes on when the computer it was activated on is gone. The Control Plane works out a state for each technology from the License it holds and the usage it measures, and the state decides what people can still do there. Retained data is never deleted in any state.

A technology leaves **Active** in one of two ways: its term ends, or its usage stays over the licensed limit.

1. **Active.** Everything works.
2. **Grace.** The term ended. Everything still works until the grace window closes.
3. **Expired.** The grace window closed. Reading its data is restricted. Collection, retention and recovery go on.

1. **Active.** Usage is within the License.
2. **Read-only.** Usage went over the License. You can still search, view and export, and data keeps arriving, but changes wait until a License that covers the usage is applied or the days over the limit age out.
3. **Locked.** The overuse went on. The pages of the technology are locked. License management and local sign-in stay open, so you can fix it.

## The states

The states appear on the Licensing page. See [Import a license](../administration/import-a-license.md).

| State | What still works |
| --- | --- |
| **Active** | Everything. |
| **Grace** | Everything, until the grace window ends. The page says when. |
| **Expired** | Collection, retention and recovery. Reading data is restricted. |
| **Read-only** | Search, view, export, ingestion and inline protection. Changes are paused. |
| **Locked** | License management and local sign-in. The pages of the technology are locked. |
| **Not licensed** | Nothing: the License does not include the technology. |

## The built-in trial

A new deployment starts with a built-in trial of all technologies, so you can set it up before a License arrives. The trial is the Enterprise edition, with every feature, for 28 days. The Licensing page then reads **Built-in trial**, later **Trial grace period** and finally **Trial expired**. Import or activate the License issued to your organization before the trial ends. See [Import a license](../administration/import-a-license.md).

The trial allows these amounts:

| Technology | Trial amount |
| --- | --- |
| Atlas | 2 GB of data taken in per day |
| Frontier | 0.1 GB of AI traffic inspected per day |
| Forecast | 5,000 indicators and 3 feeds |
| Polaris | 450 investigations per month |
| Keystone | 20 systems |

## How the Console tells you

A strip under the top bar shows the single worst licensing condition, with **Review licensing**. A healthy deployment shows no strip.

| The strip says | Why |
| --- | --- |
| **Trial license: N days remaining** | The built-in trial is running. |
| **Trial license is in its grace window** | The trial ended; everything still works for a while. |
| **Trial and grace window have expired** | The trial and its grace window are over. |
| *Name* **is in the license grace window** | The term of that technology ended. |
| **Read-only: your license is exceeded for** *meter* | That technology used more than the License allows. |
| *Name* **has passed the license grace window** | That technology is expired. |
| *Name* **is locked by the license** | That technology is locked. |
| **License tamper suspected** | The clock went backwards, or the installation no longer matches the one the License was issued to. |
| **Licensing status unavailable** | The Console could not read the current License and usage. |
| **Licensing state unavailable** | The Control Plane cannot confirm the License right now. Licensed work pauses; license administration stays open. |
| **Licensing enforcement is not armed** | This deployment does not enforce the License, so every technology is reachable. |

The switcher in the navigation menu marks each technology with the same condition, for example **Grace period**, **License expired**, **Read-only**, **Locked** or **Not licensed**. Opening a technology that is locked, not licensed, not installed or whose License cannot be confirmed shows a lock screen in place of its pages, for example **Atlas is locked** or **Atlas is not licensed**. **Grace**, **Read-only** and **Expired** never lock the screen. Management and Infrastructure are never locked this way. See [Troubleshoot licensing locks](../troubleshooting/troubleshoot-licensing.md).

## What a License measures

A License limits only what is billed:

| Technology | Measured | What counts |
| --- | --- | --- |
| Atlas | Data taken in per day | The raw size of the records that reach the Indexers, before they are parsed or indexed, for every Index that is not built in. The built-in Indexes `internal`, `metrics` and `audit`, where the platform writes about itself, are never counted. A record counts once, when it is stored, however many copies are kept and whatever a parser does with it. Rows that a search writes into an Index do not count. A GB is 1,000,000,000 bytes. |
| Frontier | AI traffic inspected per day | The prompts, answers and attachments that Frontier inspected, by their size as they passed through the gateway, added up over all Nodes. Each message counts once, also when a policy refuses it. Traffic that passes without inspection does not count, and neither does a sample in **Try it**. A Node with an older version does not report what it inspected; the figure is then what the other Nodes reported. An MB is 1,000,000 bytes. |
| Forecast | Indicators | Active indicators only, counted once however many feeds bring them. An indicator stops counting once its validity ends or its confidence decays below use. |
| Forecast | Feeds | External sources that are actively collecting. A paused, retired or never-activated source, and a file or text import, do not count. |
| Polaris | Investigations per month | Investigations, counted on the day of their first analysis. A re-run and a failed analysis do not count. The count begins at zero on the first day of each calendar month, in UTC, and does not fall when an old investigation is deleted. |
| Keystone | Systems | Systems seen in the last 30 days where Keystone finds cryptography. Each IP address scanned from the network counts 1 for every 10 crypto services on it; a crypto service is a distinct port and host name, and a host name counts under the address it was reached on. Each host scanned from the inside (with its disks, files, stores and containers), repository (all branches), database server instance, and cloud account, project or subscription counts 1. Each Kubernetes cluster counts 1, plus 1 for every 10 crypto services inside it: a cluster with 1 to 10 counts 2, and one with 11 to 20 counts 3. A crypto service in a cluster is a Service port in a namespace whose TLS Keystone checked from inside the cluster, so a cluster scanned through a **Managed kubeconfig** counts 1. Its certificates, keys and secrets add nothing. A machine scanned both from the network and as a host counts once for each. Every crypto asset found on a system is included, and imported CBOMs are free. |

Nodes, Indexers, users and scan targets are never limited. Some limits refuse the next item once they are reached, for example a new Forecast feed. Data taken in, inspected AI traffic and investigations are never refused: going over them leads to **Read-only** instead.

## Next steps

- [Import a license](../administration/import-a-license.md)
- [Troubleshoot licensing locks](../troubleshooting/troubleshoot-licensing.md)
- [Console layout and navigation](console-layout.md)

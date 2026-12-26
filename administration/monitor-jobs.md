---
description: "Follow the background jobs of a tenant or of the platform, queue a job, cancel one that waits, and check the Control Plane's background workers."
tags: [Platform, Administration, Jobs]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Monitor background jobs

**Administration**, **Jobs** lists the background jobs, such as enrollments, updates and imports, with their status and history. Its **Background workers** tab shows the workers that every Control Plane runs on its own.

## Read the jobs

<figure><picture><source srcset="../.gitbook/assets/platform-ops-jobs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-jobs.webp" alt="The Jobs page listing background jobs with their type, tenant, status, progress, creation and finish time"></picture><figcaption><p>Jobs</p></figcaption></figure>

Each row shows the job's **Type**, **Tenant**, **Status**, **Progress**, and when it was **Created** and **Finished**.

1. **Background workers**: the work that every Control Plane does by itself, with the name of the Control Plane, the technology it belongs to, its state, how often they run, their failures, and their last success and last error. A Control Plane that stopped reporting is named above the list.
2. **Scope**: shows the jobs of the **Current tenant**, of the **Platform**, or both. In a tenant, a job of the platform shows only that it runs and how it ended. Its events, results and errors are for the administrators of the platform.
3. **Status**: keeps the jobs that are queued, running, paused, succeeded, failed or cancelled.
4. **New job**: queues a job. See [Queue a job](#queue-a-job).

Select a job to open it. It shows its attempts, when it is scheduled, its events, why it failed, and the files it produced, which you can download.

## Queue a job

<figure><picture><source srcset="../.gitbook/assets/platform-ops-new-job-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-new-job.webp" alt="The New job sheet with Rematerialize content packs chosen as the job type, its priority, attempts and start delay, and the Queue job button"></picture><figcaption><p>Queue a job</p></figcaption></figure>

1. **Job type**: the work to run, for example **Rematerialize content packs**. A job type that runs for the platform says so. A job for a tenant asks for the **Tenant**, and some types ask for their own values below.
2. **Priority**: **High** or **Normal**.
3. **Attempts**: how often a worker tries after a failure, from 1 to 20.
4. **Start in (seconds)**: postpones the first attempt.
5. **Queue job**: queues the job.

## Cancel a waiting job

Open a queued or paused job and select **Cancel job**, then confirm. What earlier attempts already did stays recorded. A running job cannot be cancelled.

## Run work again that was set aside

A Control Plane that ends by itself starts again and does its work once more. Work that was running at that moment runs apart from other work then. When the Control Plane ends with the same work again, it sets this work aside, and everything else goes on. A power cut, a restart of the computer or an update does not count.

The table **Work that is set aside** on the page **Jobs** is there only when there is such work. It shows the reason and when the work runs again:

- Work that repeats, for example a Detection Rule or a feed, skips its turns for 15 minutes, then for 1 hour, 4 hours and a day.
- A job and the delivery of a notification wait until you select **Run again**.

Other work, for example an investigation or a scan, is marked as failed where you started it. Start it again there.

Correct what the work reads before you run it again. A very large or damaged file and a rule or a search with an extreme text are the most frequent reasons. The record `CP-7080` names the work and the reason.

## Who can do what

| You want to | Permission |
| --- | --- |
| See jobs in the scope you work in | `jobs:read` |
| Queue or cancel a job | `jobs:manage` |
| Run work again that was set aside | `jobs:manage`, and `jobs:cross_realm` for work of other tenants |
| Queue or see jobs of other tenants | `jobs:cross_realm` |
| See background workers | `monitoring:read`, in Platform administration |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "This job runs for the platform." | That job type runs for the platform. | Choose **Platform** under **Scope**, then queue it. |
| **Tenant** cannot be selected | The job runs in another tenant. | Ask for the permission to start jobs in other tenants, or queue it from that tenant. |
| **Cancel job** cannot be selected | The job is already running or finished. | Wait for it to finish. |
| **Background workers** says that a Control Plane keeps its work back | It ended several times shortly after its start. | Read the records with the code `CORE-1007`: they name the reason and the work. The work begins by itself at the time that is shown. |
| "It is not known whether this job was started" | The Console did not hear back after queuing. | Select **Check**. When the job did not arrive, send it again or drop it. |

## Next steps

- [Update Nodes, Indexers and the Control Plane](../infrastructure/update-software.md)
- [Content packs on the platform](content-packs.md)
- [Review the audit trail](review-the-audit-trail.md)

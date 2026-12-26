---
description: "Look up a code of Forecast: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
---

# Forecast events

Every record of Forecast about what happened, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

What people did is on [its own page](forecast-audit.md).

## Connection

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FORECAST-2001` | More facts about an indicator could not be fetched (`enrichment.failed`) | Medium | The indicator stays as it is. The provider does not answer, refuses the key, or its daily limit is reached. | Test the provider. |
| `FORECAST-2002` | Lists are read from the database instead of the Indexer (`search.indexer_unavailable`) | Medium | They are complete, but large ones take longer. The Forecast Indexer does not answer. | Check the Forecast Indexer. |
| `FORECAST-2003` | A step of a source did not work (`source.step_failed`) | Medium | The other sources go on. The step is done again when the source is read the next time. The database did not answer, or the source did not when a sample was fetched. | The message holds the reason. Look at the last runs of the source. |
| `FORECAST-2004` | Source could not be read (`source.read_failed`) | Medium | Nothing new came from it. What it brought before stays in use. The record holds the reason. | Correct the reason the record names, such as the address or the sign-in of the source. |
| `FORECAST-2005` | Source is read again (`source.recovered`) | Info | The last read failed and this one worked. The record holds how many records came. | Nothing. |

## Data

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FORECAST-3001` | A stored document could not be read (`source.document_unreadable`) | Medium | It could not be checked. It is tried again. The database did not answer, or the document is missing there. | Check the database. If it repeats, read the source again. |
| `FORECAST-3002` | The reference data could not be loaded (`reference.load_failed`) | Medium | Names of places and groups can be missing. The database did not answer. | Check the database. |
| `FORECAST-3033` | Source read (`source.read`) | Info | The record holds how many records came, how many are new and how many were held back or rejected. | Nothing. |
| `FORECAST-3034` | Source read with gaps (`source.read_incomplete`) | Low | Some records could not be taken over. The record holds how many and why. | Nothing. |
| `FORECAST-3035` | Record of a source taken over (`source_record.taken_over`) | Info | Its statements, links and sightings are part of the intelligence now. | Nothing. |
| `FORECAST-3036` | Held record decided (`source_record.decided`) | Low | A record that was held back is used now or rejected. | Nothing. |
| `FORECAST-3037` | Records of a source taken over again (`source.replayed`) | Info | The stored records were read again with the settings of now. | Nothing. |
| `FORECAST-3038` | Import finished (`source.import_settled`) | Info | Every record of the import is taken over, held back or rejected. | Nothing. |
| `FORECAST-3039` | Old intelligence removed (`intelligence.expired_removed`) | Info | It was older than the time it is kept. What is protected from deletion stays. | Nothing. |
| `FORECAST-3040` | Intelligence changed (`intelligence.changed`) | Info | The entry holds what changed. | Nothing. |

## Room and load

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FORECAST-4001` | Old files of jobs were removed (`export.files_removed`) | Info | Their time is over: exports, imported tables that a stopped job had left, and uploads that broke off. The retention of these files. | Nothing. |
| `FORECAST-4003` | A download of a file broke off (`file.not_sent`) | Medium | The person has only a part of the file. The database did not answer, or the file is damaged or was removed meanwhile. | Download the file again. If it repeats, check the database. |
| `FORECAST-4004` | A table of indicators could not be read (`import.table_unreadable`) | Medium | Its import did not begin. The person can start it again, and the file is not sent again. The disk of this Control Plane did not give back what was written to it a moment before. | Check the disk and its free space. |

## Settings and policies

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FORECAST-5001` | The settings of Forecast could not be read (`settings.unreadable`) | Medium | The defaults are used. They were made by another version, or the database did not answer. | Open the settings, check them and save them again. |

## Access and security

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FORECAST-6001` | An action in Forecast could not be recorded (`audit.write_failed`) | High | The action was refused or undone, because nothing may happen without its record. The database did not answer. | Check the database and repeat the action. |
| `FORECAST-6002` | An indicator was not sent to outside providers (`enrichment.withheld`) | Info | Its handling mark or a setting forbids it. It is marked as not to be shared. | Nothing. |
| `FORECAST-6003` | A stored document was changed (`source.document_altered`) | High | It no longer matches what was recorded when it was read. Someone or something changed the document in the database. | Find out who can write to the database. Read the source again. |
| `FORECAST-6004` | Stored documents were checked (`source.documents_checked`) | Info | The record says how many and how many were changed. The regular check. | Nothing. Look at the changed ones when there are some. |
| `FORECAST-6014` | Subscription stopped (`subscription.not_allowed`) | Medium | The person who made it is not allowed to share this intelligence any more. | Give the subscription to another person. |

## Work

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FORECAST-7001` | A regular task of Forecast did not finish (`task.delayed`) | Medium | It is tried again with the next round. The record names the task. The database or the Indexer did not answer. | Nothing. If it repeats, check both. |
| `FORECAST-7002` | An automatic rule of Forecast did not run (`automation.failed`) | Medium | Nothing was changed by it. The rule has a fault, or the database did not answer. | Open the rule, check it and save it again. |
| `FORECAST-7003` | A watch could not be checked or reported (`watch.failed`) | Medium | It is checked again. The database did not answer. | Nothing. If it repeats, check the database. |
| `FORECAST-7005` | A change was not passed on to Atlas yet (`handoff.update_delayed`) | Low | It is tried again. Atlas or the database did not answer. | Nothing. |
| `FORECAST-7006` | Detections in Atlas were brought up to date (`handoff.updated`) | Info | Their indicators changed in Forecast. New facts about them. | Nothing. |
| `FORECAST-7007` | A notification of Forecast could not be created (`notification.not_created`) | Medium | The person was not told. The database did not answer. | Check the database. |
| `FORECAST-7008` | A report could not be released at its time (`report.release_failed`) | Medium | It is tried again. The database did not answer. | Open the report and release it by hand when it is urgent. |
| `FORECAST-7009` | Intelligence for a task could not be collected (`collection.failed`) | Medium | It is tried again. The source or the database did not answer. | Open the task and look at its last run. |
| `FORECAST-7010` | Old intelligence could not be removed (`retention.failed`) | Medium | It stays longer than planned. It is tried again. The database did not answer. | Check the database. |
| `FORECAST-7011` | Intelligence could not be shared (`sharing.failed`) | Medium | The partner does not have it yet. It is tried again. The partner does not answer, refuses the key, or the content may not be shared. | Open the target and test it. |
| `FORECAST-7012` | Shared intelligence could not be taken back (`sharing.withdrawal_failed`) | High | The partner still has it. It is tried again. The partner or the database does not answer. | Tell the partner when it lasts. |
| `FORECAST-7013` | It was not stored what a partner has (`sharing.not_recorded`) | Medium | The next round asks the partner what it has. The database did not answer. | Check the database. |
| `FORECAST-7014` | Intelligence was sent to a partner (`sharing.sent`) | Info | The record says how much. The regular round. | Nothing. |
| `FORECAST-7015` | Indicators were scored and the old ones ended (`indicators.aged`) | Info | The record says how many. The regular round. | Nothing. |
| `FORECAST-7114` | Intelligence delivered (`delivery.finished`) | Info | The destination has it. | Nothing. |
| `FORECAST-7115` | Intelligence could not be delivered (`delivery.failed`) | Medium | The destination does not have it. The record holds the answer. | Check the destination and send it again. |
| `FORECAST-7116` | Delivered intelligence taken back (`delivery.withdrawn`) | Low | The partner was told not to use it any more. | Nothing. |
| `FORECAST-7117` | Delivery waits to be sent (`delivery.queued`) | Info | It is sent as soon as the destination takes it. | Nothing. |
| `FORECAST-7118` | Publication ended (`publication.expired`) | Low | Its time is over. Those who received it are told not to use it any more. | Nothing. |
| `FORECAST-7119` | Withdrawal finished (`publication.withdrawal_finished`) | Info | Everyone who received the intelligence was told. | Nothing. |
| `FORECAST-7120` | Publishing of a report started (`report.publishing`) | Info | It is out when every destination has it. | Nothing. |
| `FORECAST-7121` | Delivery of a report in another state (`report.delivery_changed`) | Info | The entry holds the state. | Nothing. |
| `FORECAST-7122` | Report could not be published (`report.publish_failed`) | Medium | The readers do not have it. | Check the destination and publish it again. |
| `FORECAST-7123` | Publishing of a report is tried again (`report.publish_retried`) | Low | The last try failed. The entry holds when the next one is. | Nothing. |
| `FORECAST-7124` | Withdrawal of a report on its way (`report.withdrawal_sent`) | Info | The readers are told one after the other. | Nothing. |
| `FORECAST-7125` | Withdrawal of a report finished (`report.withdrawal_finished`) | Info | Every reader was told. | Nothing. |
| `FORECAST-7126` | Collection for a task finished (`collection.finished`) | Info | The entry holds how much was found. | Nothing. |
| `FORECAST-7127` | Collection for a task failed (`collection.run_failed`) | Medium | The task has no new intelligence. | Check the source of the task. |
| `FORECAST-7128` | Subscription served (`subscription.served`) | Info | The new intelligence for it was put together. | Nothing. |
| `FORECAST-7129` | Intelligence for a subscription chosen (`subscription.matched`) | Info | The entry holds what belongs to it now. | Nothing. |
| `FORECAST-7130` | Subscription ended (`subscription.expired`) | Low | Its time is over. | Renew it to go on. |
| `FORECAST-7132` | A handoff that Atlas refused still looks unfinished (`handoff.end_not_recorded`) | Medium | Nothing was changed in Atlas. The handoff stays in progress. The database did not answer. | Start the handoff again. |

## Findings and decisions

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FORECAST-8086` | State of the intelligence (`intelligence.measured`) | Info | The counts of this moment: indicators, sources and what waits for a person. Written once an hour while sources are read, otherwise once a day. | Nothing. |
| `FORECAST-8087` | Trouble with a source (`source.trouble_started`) | Medium | It could not be read as planned. | Open the source and look at what went wrong. |
| `FORECAST-8088` | Trouble with a source is over (`source.trouble_ended`) | Info | It is read as planned again. | Nothing. |
| `FORECAST-8089` | Conflict between sources open again (`conflict.reopened`) | Low | The sources do not agree again. | Decide which source is right. |
| `FORECAST-8090` | Source brought intelligence for a requirement (`requirement.source_matched`) | Info | The entry holds how many pieces were proposed. | Nothing. |
| `FORECAST-8091` | Score counted (`signal.measured`) | Info | The score of a piece of intelligence was counted from what is known now. | Nothing. |

## Program fault

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FORECAST-9010` | The license was counted only in one tenant (`license.count_unscoped`) | Medium | The count can be too low. A fault in the program. | Send the code to support. |
| `FORECAST-9011` | A part of Forecast registered itself wrongly (`program.registration_refused`) | High | The wrong entry was left out. A fault in the program. | Send the code and the part to support. |
| `FORECAST-9013` | The evidence of a relationship could not be written (`evidence.not_written`) | Medium | The change was not saved. Its content does not have the expected form. | Send the code to support. |

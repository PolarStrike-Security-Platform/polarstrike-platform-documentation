---
description: "Look up a code of Indexers: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-24"
---

# Indexer events

Every record of Indexers about what happened, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

## Start, stop and update

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-1001` | The Indexer starts (`service.starting`) | Info | It read its settings and begins to open its data. The service was started. | Nothing. |
| `INDEXER-1002` | The Indexer stopped (`service.stopped`) | Info | All accepted data is on the disk. The service was stopped. | Nothing. |
| `INDEXER-1003` | The Indexer was asked to stop (`service.stop_requested`) | Info | It finishes open work, then ends. A person, the service manager or an update stopped it. | Nothing. |
| `INDEXER-1004` | The Indexer cannot be stopped in the normal way (`service.signal_failed`) | High | One way to stop it does not work. Stopping by force can make the next start slower. The operating system refused the handler. | Restart the service. If it fails again, tell support. |
| `INDEXER-1006` | The Indexer does not restart by itself (`service.restart_refused`) | High | Work was left in a state that a person has to check. A task broke while it changed data. | Look at the records before this one. Then restart the service by hand. |
| `INDEXER-1007` | Data of an interrupted stop was taken back (`storage.recovered`) | Info | Nothing was lost. The Indexer or its host stopped without warning. | Nothing. Find out why it stopped. |
| `INDEXER-1008` | The recovery goes on at the next start (`storage.recovery_paused`) | Low | The Indexer was stopped while it read its write log. Nothing is lost. The service was stopped during its start. | Nothing. |
| `INDEXER-1009` | The start takes longer because all data is checked (`storage.check_repeated`) | Low | The short list of checked data could not be used or saved. The Indexer did not stop cleanly, or the disk is full. | Nothing. |
| `INDEXER-1010` | The Indexer stopped before all requests ended (`service.stop_forced`) | Low | Some requests were cut off. A long search was running. | Nothing. Repeat the search. |
| `INDEXER-1011` | The settings file has names this version does not know (`settings.not_known`) | Medium | They have no effect. Everything else in the file is used. Another version of the Indexer wrote them, or they are misspelled. | Correct or remove the names in the record when they stay after the next policy change. |
| `INDEXER-1012` | The Indexer does not do a part of its work for a while (`work.set_aside`) | High | It ended with it several times. It takes logs and answers searches, and tries this work again later. A damaged file, or too little memory for it. | Open the page of the Indexer. It says why the Indexer ended and when it tries again. |
| `INDEXER-1013` | The Indexer does its work in the background later (`work.waits`) | High | It takes logs and answers searches. It merges, moves and deletes nothing until then. It ended by itself several times in a row shortly after its start. | Open the page of the Indexer for the reason. A changed Indexer Policy starts the work at once. |

## Connection

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-2001` | An address accepts connections (`listener.opened`) | Info | Other parts reach the Indexer here. The Indexer started. | Nothing. |
| `INDEXER-2003` | A protected connection broke (`tls.connection_failed`) | Low | The other side connects again. The network broke, or too many connections are open. | Nothing. If it repeats, check the network. |
| `INDEXER-2004` | An input of the Indexer does not work (`input.failed`) | High | Nothing is received over it. It is tried again. The port is in use, not allowed, or the address is not on this host. | Free the port or change the input in the Console. |
| `INDEXER-2005` | An input works again (`input.recovered`) | Info | Data is received over it. The reason it failed is gone. | Nothing. |
| `INDEXER-2006` | The connection of an input reported a fault (`input.connection_failed`) | Low | The input works on. A sender broke off, or the network has a fault. | Nothing. If it repeats, check the sender. |
| `INDEXER-2007` | A live view ended (`search.live_ended`) | Low | The person can start it again. The connection broke, or the data could not be read. | Nothing. |
| `INDEXER-2008` | The Indexer reported to the Control Plane (`control_plane.registered`) | Info | It is shown in the Console. The Indexer started. | Nothing. |
| `INDEXER-2009` | The Indexer could not report to the Control Plane (`control_plane.register_failed`) | Medium | It tries again. The Control Plane is stopped or not reachable. | Check the connection to the Control Plane. |
| `INDEXER-2010` | The Indexer cannot report that it is alive (`heartbeat.failed`) | Medium | The Control Plane shows it as offline after a while. Storing and searching go on. The Control Plane is stopped or not reachable. | Check the connection to the Control Plane. |
| `INDEXER-2011` | The policy could not be fetched (`policy.fetch_failed`) | Medium | The Indexer works on with the last one. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `INDEXER-2012` | This Indexer does not help to choose the Control Plane that leads (`control_plane.choice_failed`) | Medium | Another computer helps in its place. Logs and searches are not touched. The files that it keeps for this are damaged, or the disk is full. | Check the disk and the folder in this record, then restart the Indexer. |
| `INDEXER-2013` | The kept list of Control Planes cannot be read (`control_plane.list_unreadable`) | Low | The Indexer asks the addresses of its settings and keeps the list it gets there. The file is damaged, another version wrote it, or the disk does not give it. | Nothing. If it repeats, delete the file control-planes.json in the identity folder of the Indexer. |

## Data

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-3001` | A sender sent something that is not a record (`input.record_refused`) | Low | It was left out. The others are stored. The sender uses another format, or it is not a log sender at all. | Check the format of the input and the sender. |
| `INDEXER-3002` | Received data is not stored yet (`input.storage_delayed`) | Medium | It is kept and tried again. The disk is full or slow. | Check the disk of the Indexer. |
| `INDEXER-3003` | A batch waits for its sender to try again (`ingest.retry_waits`) | Low | Nothing was stored twice and nothing is lost. The connection broke while the batch was sent. | Nothing. |
| `INDEXER-3004` | The record of stored batches cannot be used (`ingest.record_failed`) | High | New data is refused, so the senders keep it. Searches go on. The disk is full or damaged. | Check the disk. The Indexer opens the record again by itself, after a restart of its own if needed. |
| `INDEXER-3005` | A copy for another Indexer waits (`replication.waits`) | Medium | The data is safe here. It is sent as soon as the other one answers. The other Indexer is stopped or not reachable. | Check the other Indexer. |
| `INDEXER-3006` | The list of open copies cannot be used (`replication.record_failed`) | High | Indexes with copies take no new data until it works. Their senders keep it. The disk is full or damaged. | Check the disk. The Indexer opens the list again by itself. |
| `INDEXER-3007` | The Indexer could not store its own numbers (`metrics.write_failed`) | Medium | Its page shows older numbers. The disk is full. | Check the disk. |
| `INDEXER-3008` | An unfinished file was removed (`storage.unfinished_removed`) | Low | It was never confirmed to its sender, who sends it again. The Indexer stopped while it wrote. | Nothing. |
| `INDEXER-3009` | Data for an unknown Index was refused (`ingest.index_unknown`) | Low | The records were not stored. The sender keeps them and tries again. The Index was deleted or never made, or the name in the policy of the sender is wrong. | Make the Index, or put the right name into the policy of the sender. |
| `INDEXER-3010` | A file of received data cannot be used and is set aside (`input.batch_set_aside`) | High | What it holds is not in its Index. If it is a log file, searches of its hours say that they are not complete. The disk is damaged, someone changed or added the file, or what it holds cannot be stored. | Check the disk. Replace a log file by a good copy and start an integrity check, or remove the file if there is no copy. Keep any other file for support. |
| `INDEXER-3011` | Records that an input received were not stored (`input.records_lost`) | High | They were still in memory when the Indexer stopped. They are not on the disk. The disk was full or did not answer while the Indexer stopped. | Give the disk more room. If the sender keeps its records, let it send them again. |
| `INDEXER-3101` | Data was deleted (`index.data_deleted`) | Medium | Somebody asked for it, and the records cannot be brought back from this Indexer. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `INDEXER-3102` | Records were removed from an Index (`index.records_redacted`) | Medium | Somebody asked for it. The records that fit the search are gone, the rest of the Index stays. | Nothing, if it was planned. Otherwise ask the person who did it. |

## Room and load

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-4001` | An input waits because the memory is full (`input.memory_full`) | Medium | Senders over TCP are slowed down. Records over UDP can be lost. More data arrives than the Indexer can store. | Give the host more memory or add an Indexer. |
| `INDEXER-4003` | A search was refused because of the memory (`search.memory_refused`) | High | The person saw an error. A fault in the program. Searches should use the disk instead. | Repeat the search. Send the code to support. |
| `INDEXER-4004` | A background search waits (`search.background_refused`) | Low | It runs when there is room. Many searches are running. | Nothing. If it repeats, give the host more memory. |
| `INDEXER-4005` | The free room for large searches cannot be measured (`search.disk_unknown`) | Medium | Large searches use the disk without a limit. The operating system does not answer for this disk. | Check the disk. |
| `INDEXER-4006` | Files of finished searches cannot be freed (`storage.search_view_failed`) | High | They take room on the disk. A file is in use or the disk does not answer. | Check the disk, then restart the Indexer. |
| `INDEXER-4007` | The list of stored files could not be renewed (`storage.catalog_failed`) | Low | Searches read the folders instead and take longer. The disk does not answer, or a fault in the program. | Nothing. If it repeats, restart the Indexer. |
| `INDEXER-4008` | Small files were not joined to larger ones (`storage.merge_failed`) | Medium | Searches take longer. It is tried again. The disk is full or a file is in use. | Check the free room when it repeats. |
| `INDEXER-4009` | Small files were joined to larger ones (`storage.merged`) | Info | Searches are faster and need less room. The regular care of the storage. | Nothing. |
| `INDEXER-4010` | Data is not in its final files yet (`storage.write_delayed`) | High | It is safe in the write log. It is tried again. The disk is full or slow. | Free some room on the disk. |
| `INDEXER-4015` | Old data was moved to the slower disk (`storage.moved`) | Info | It can still be searched. The Index keeps new data on the fast disk only for a time. | Nothing. |
| `INDEXER-4016` | Old data could not be moved to the slower disk (`storage.move_failed`) | Medium | It stays on the fast disk. It is tried again. The slower disk is full or not there. | Check the slower disk. |
| `INDEXER-4017` | Old data was deleted (`retention.deleted`) | Info | Its time in the Index was over. The retention of the Index. | Nothing. Raise the retention when the data is needed longer. |
| `INDEXER-4018` | Old data could not be deleted (`retention.failed`) | Medium | It takes room longer than planned. It is tried again. A file is in use or the disk does not answer. | Check the disk when it repeats. |
| `INDEXER-4019` | Open searches ended because the clock was set back (`search.clock_set_back`) | Low | Their results cannot be paged any more. New searches work. The clock of the host was wrong and has been corrected. | Run the open searches again. |
| `INDEXER-4020` | A table made by a search cannot be read (`search.table_unreadable`) | Medium | A search that reads this table fails. All others go on. The disk is damaged, or someone changed or added the file. | Run the search that makes the table again, or remove the file. |
| `INDEXER-4021` | A folder for older data or snapshots cannot be used (`storage.folder_refused`) | High | The data stays where it is. The folder is tested again every 5 minutes. The service has no right to the folder, or the disk is full or not there. | Do what the message says. |
| `INDEXER-4022` | Open searches ended because their saved state cannot be read (`search.view_unreadable`) | Low | Their results cannot be paged any more. New searches work. The Indexer was updated while searches were open, or the disk is damaged. | Run the open searches again. |
| `INDEXER-4023` | Old data is deleted a little later (`retention.waits`) | Low | It takes room until then. The Indexer tries again within minutes. A search or a writer still uses it. | Nothing. Look at the open searches when it goes on for hours. |

## Settings and policies

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-5001` | A request could not be served right now (`request.refused`) | Low | The Control Plane tries again when it makes sense. The Indexer starts, stops, is full, or the request met a change. | Nothing. If it repeats, check the health of the Indexer. |
| `INDEXER-5002` | Searches may use more memory than is good for this host (`search.memory_setting_high`) | Medium | Storing and the operating system can run short. `query.memory_budget_mb` is above three quarters of the memory. | Lower it in the policy of the Indexer. |
| `INDEXER-5003` | The list of Indexes could not be used (`index.settings_refused`) | High | The Indexer answers no searches until it works. It is tried again. The list does not fit this version or is damaged. | Check the versions of the Control Plane and the Indexer. |
| `INDEXER-5004` | The list of Indexes could not be renewed (`index.settings_outdated`) | Medium | The last list is used until it is too old. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `INDEXER-5005` | A policy could not be used (`policy.refused`) | High | The Indexer keeps the last good one. A value in it is wrong for this Indexer or this version. | Correct the value named in the record and save the policy again. |
| `INDEXER-5006` | The last good policy could not be read or stored (`policy.store_failed`) | Medium | The running policy stays in use. After a restart the Control Plane must answer. The disk is full or damaged. | Check the disk. |
| `INDEXER-5007` | The Indexer uses its policy (`policy.applied`) | Info | The record says if a restart is needed for all of it. The policy was changed or the Indexer started. | Restart the Indexer when the record asks for it. |
| `INDEXER-5008` | An Index takes no new data because its pipeline cannot be used (`index.pipeline_held`) | High | The Nodes keep its new data and send it again. Its stored data can still be searched. The other Indexes work. The pipeline uses a step this version no longer has, or it is damaged. | Update the pack of this Index in the Control Plane. |

## Access and security

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-6001` | Stored data cannot be read or does not fit its record and is set aside (`storage.altered`) | Critical | Searches leave it out and say that their result is not complete. All other data is served. The disk is damaged, or someone changed the files or the rights to them after they were stored. | Check the disk and the rights to the files, then restore the part named in the record from a snapshot. |
| `INDEXER-6002` | Who read which data could not be recorded (`access.record_failed`) | Medium | The records are kept and written later. The disk is full, or the request named no tenant. | Check the disk. |
| `INDEXER-6003` | An action on this Indexer could not be recorded (`audit.write_failed`) | High | The action was done. Its record is missing. The disk is full. | Check the disk. |
| `INDEXER-6004` | A caller without a valid key or certificate was refused (`access.refused`) | Medium | Nothing was read or changed. A wrong or old key, or someone tries to get in. | Check the address named in the record. |
| `INDEXER-6005` | The certificate of a caller was refused (`certificate.refused`) | High | Nothing was read or changed. It is expired, was made for another tenant, or was not made by this platform. | Find the caller. Enroll it again when it belongs to you. |
| `INDEXER-6006` | The certificate of the Indexer was renewed (`certificate.renewed`) | Info | All connections use the new one. The old one would end soon. | Nothing. |
| `INDEXER-6007` | The certificate could not be renewed (`certificate.renewal_failed`) | Medium | It is tried again. The old one is still valid. The Control Plane does not answer or refuses. | Check the connection and the Certificates page when it repeats. |
| `INDEXER-6008` | The key for a lost certificate is not stored yet (`enrollment.recovery_key_missing`) | High | The Indexer works. It tries again. Without the key an expired certificate means a new enrollment. The Control Plane does not answer. | Nothing. Check the connection when it lasts. |
| `INDEXER-6009` | The Indexer is enrolled (`enrollment.completed`) | Info | It has its identity and its certificate. A person ran the join command. | Nothing. |
| `INDEXER-6010` | Stored data is encrypted from now on (`storage.encryption_started`) | Info | The key came from the Control Plane. Encryption is switched on in the policy. | Nothing. |
| `INDEXER-6011` | The Indexer waits to be enrolled (`enrollment.waiting`) | Low | It tries again by itself. The Control Plane does not answer, or the token is not accepted yet. | Check the address and the token. |
| `INDEXER-6012` | The list of trusted certificates could not be renewed (`trust.update_failed`) | Medium | The last list is used. The Control Plane does not answer. | Check the connection when it lasts. |
| `INDEXER-6013` | The removal of this Indexer was allowed (`uninstall.allowed`) | Info | The token was checked by the Control Plane. A person removes the Indexer. | Nothing. |
| `INDEXER-6014` | The Indexer asks for a new certificate (`enrollment.recovery_requested`) | Info | Its certificate is expired. The record holds the number of the request. The host was off for a long time. | Allow the request in the Console. |
| `INDEXER-6015` | A policy was refused because its signature is wrong (`policy.altered`) | Critical | The Indexer keeps the last good one. The policy was changed on its way or on the disk, or the signing key changed. | Find out who changed it. Check the signing keys when they were renewed. |
| `INDEXER-6016` | The settings on the host were changed by hand (`policy.changed_locally`) | Medium | The policy of the Control Plane was put back. Someone edited the file on the host. | Make the change in the Console. Ask who edited the file. |
| `INDEXER-6019` | A legal hold could not be confirmed (`hold.unconfirmed`) | High | The data stays protected here. The disk or the Control Plane did not answer. | Open the hold in the Console and check its state. |
| `INDEXER-6021` | Stored data was changed or is missing (`integrity.broken`) | Critical | The check of the stored data found files that do not fit their proof. Searches may miss or show wrong records. Somebody changed files on the host, or the disk is broken. | Keep the disk as it is for the investigation. Restore the Index from a snapshot or from its copy. |
| `INDEXER-6022` | A caller used a revoked certificate (`certificate.revoked_used`) | High | It was refused. Nothing was read or changed. A removed Node or Indexer still runs, or somebody has a copy of its certificate. | Find the host and stop it. Treat the key as stolen when the host should be gone. |
| `INDEXER-6023` | A caller asked for data of a tenant this Indexer does not serve (`tenant.not_served`) | High | It was refused. Nothing was read or changed. Each Indexer serves only the tenant it enrolled into. A Node destination or a setting names the wrong Indexer, or a credential of another tenant was used. | Check which Indexer the caller was sent to. Treat the key as stolen when no setting explains it. |
| `INDEXER-6024` | Data that was set aside is searched again (`storage.readmitted`) | Info | It was checked again and fits its record, or it was deleted. The files were restored, or the disk answers again. | Nothing. |
| `INDEXER-6025` | The update service of this computer does not know the Indexer (`host_record.missing`) | Medium | The Indexer works. Updates from the Console cannot start until it is known. The disk is full, or an update runs right now. | Nothing. The Indexer tries again with every report. |
| `INDEXER-6101` | Data was put under a legal hold (`index.legal_hold_placed`) | Medium | Nobody can delete this data, and no retention removes it, until the hold is released. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `INDEXER-6102` | A legal hold was released (`index.legal_hold_released`) | Medium | The data follows its normal retention again and may be deleted. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `INDEXER-6103` | The data of a tenant was made unreadable (`realm.crypto_erased`) | High | The key of the tenant was destroyed. Nobody can read its data on this Indexer any more, and this cannot be undone. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `INDEXER-6104` | The data of a tenant could not be erased (`realm.crypto_erase_failed`) | Critical | The key of the tenant may still exist, and its data can still be read. | Repeat the erasure until it is confirmed. |
| `INDEXER-6201` | Data was searched (`data.searched`) | Info | The record names who searched, in which Indexes and with which search. | Nothing. |
| `INDEXER-6202` | Data was exported (`data.exported`) | Low | Records left the platform as a file. The record names who took them and how many. | Nothing. |
| `INDEXER-6203` | A search was refused (`data.search_refused`) | Medium | Somebody asked for data they may not read. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `INDEXER-6204` | The platform searched for its own work (`data.platform_searches`) | Info | Detection rules, schedules and checks read data without a person. They are counted, not listed. | Nothing. |
| `INDEXER-6205` | The Control Plane refused to enroll this Indexer (`enrollment.refused`) | Medium | The Indexer stores nothing until it is enrolled. The token is used, expired or for another tenant. | Make a new token and enroll the Indexer again. |
| `INDEXER-6206` | The Indexer uses the new keys of its Control Plane (`keys.taken`) | Info | It makes a new certificate at once. Searches and new data were not interrupted. Somebody changed the keys of the platform with the recovery code. | Nothing. |

## Work

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-7002` | A part is missing in the report to the Control Plane (`report.incomplete`) | Low | The Control Plane shows the last numbers. A file could not be read or the Control Plane was slow. | Nothing. |
| `INDEXER-7003` | The record of a command cannot be used (`command.recovery_needed`) | High | This command is not carried out. The Indexer tries the others again by itself. The disk is full or damaged. | Check the disk. Send the command again when it is still needed. |
| `INDEXER-7004` | The result of a command is not known to the Control Plane yet (`command.result_waits`) | Low | It is kept and sent again. The Control Plane does not answer. | Nothing. |
| `INDEXER-7005` | The Indexer carries out a command (`command.started`) | Info | The record names it. A person or the Control Plane sent it. | Nothing. |
| `INDEXER-7006` | The update of this Indexer failed (`update.failed`) | High | It keeps the version it has. The package could not be downloaded, does not fit or the disk is full. | Solve the reason and start the update again. |
| `INDEXER-7007` | The check of the stored data did not finish (`integrity.check_failed`) | High | It is not known if all data is unchanged. A file could not be read. | Start the check again. |
| `INDEXER-7009` | An operation failed after its caller left (`operation.failed`) | High | It was accepted but is not done. The disk is full, or a fault in the program. | Check the object named before this record and repeat the action. |
| `INDEXER-7010` | A snapshot was made (`snapshot.created`) | Info | The data can be restored from it. The plan or a person started it. | Nothing. |
| `INDEXER-7011` | Data was restored from a snapshot (`snapshot.restored`) | Low | The record says how much. A person started it. | Check that the data is there. |
| `INDEXER-7012` | A snapshot could not be made (`snapshot.failed`) | High | The last one stays. The target is full or does not answer. | Check the target of the snapshots. |
| `INDEXER-7013` | A snapshot is incomplete (`snapshot.incomplete`) | High | It lacks some hours. All other data can be restored from it, and the complete snapshots before it stay. The files of these hours are damaged, or other work held them for too long. | Open snapshot.missing.jsonl in the snapshot. It names every hour with its tenant, Index and reason. |
| `INDEXER-7014` | A restore that was cut short left a folder (`snapshot.restore_unfinished`) | Medium | Searches do not read it, but it takes room on the disk. The restore was stopped before its end. | Restore again, which also removes it, or run the command in this record. |
| `INDEXER-7015` | The next update of this Indexer cannot be installed yet (`update.not_ready`) | Medium | Nothing was changed. The Console shows the reason beside the update. The Indexer loaded the package days before its window and tried it. The disk is too full, the package does not fit, or the update service of the computer does not run. | Solve the reason. It is tried again by itself. |

## Program fault

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-9010` | A finished search could not be closed (`search.state_failed`) | High | Its place stays taken until the restart. A fault in the program. | Restart the Indexer when searches are refused. Send the code to support. |
| `INDEXER-9011` | A request failed because of a fault in the Indexer (`request.failed`) | High | The Control Plane got an error. Nothing was changed. A fault in the program or the disk. | Send the code and the correlation id to support. |
| `INDEXER-9012` | The record of a change to stored data cannot be used (`change.record_failed`) | High | Open changes wait. Nothing is changed twice. The disk is full or damaged. | Check the disk, then restart the Indexer. |
| `INDEXER-9013` | A command was not carried out (`command.refused`) | Medium | Nothing was changed. Its form is wrong, or it is not allowed any more. | Send it again. Update the Indexer when it repeats. |

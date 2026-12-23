---
description: "Look up a code of Indexers: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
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
| `INDEXER-1005` | The Indexer stops because an important task broke (`service.failed`) | Critical | Accepted data is safe in the write log and is read at the next start. A fault in the program or a disk that does not answer. | Check the disk, then start the Indexer. Send the code to support. |
| `INDEXER-1006` | The Indexer does not restart by itself (`service.restart_refused`) | High | Work was left in a state that a person has to check. A task broke while it changed data. | Look at the records before this one. Then restart the service by hand. |
| `INDEXER-1007` | Data of an interrupted stop was taken back (`storage.recovered`) | Info | Nothing was lost. The Indexer or its host stopped without warning. | Nothing. Find out why it stopped. |
| `INDEXER-1008` | The recovery goes on at the next start (`storage.recovery_paused`) | Low | The Indexer was stopped while it read its write log. Nothing is lost. The service was stopped during its start. | Nothing. |
| `INDEXER-1009` | The start takes longer because all data is checked (`storage.check_repeated`) | Low | The short list of checked data could not be used or saved. The Indexer did not stop cleanly, or the disk is full. | Nothing. |
| `INDEXER-1010` | The Indexer stopped before all requests ended (`service.stop_forced`) | Low | Some requests were cut off. A long search was running. | Nothing. Repeat the search. |

## Connection

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-2001` | An address accepts connections (`listener.opened`) | Info | Other parts reach the Indexer here. The Indexer started. | Nothing. |
| `INDEXER-2002` | The protected address does not work (`listener.missing`) | High | Only the address for the enrollment answers. The Indexer has no certificate yet. | Enroll the Indexer. |
| `INDEXER-2003` | A protected connection broke (`tls.connection_failed`) | Low | The other side connects again. The network broke, or too many connections are open. | Nothing. If it repeats, check the network. |
| `INDEXER-2004` | An input of the Indexer does not work (`input.failed`) | High | Nothing is received over it. It is tried again. The port is in use, not allowed, or the address is not on this host. | Free the port or change the input in the Console. |
| `INDEXER-2005` | An input works again (`input.recovered`) | Info | Data is received over it. The reason it failed is gone. | Nothing. |
| `INDEXER-2006` | The connection of an input reported a fault (`input.connection_failed`) | Low | The input works on. A sender broke off, or the network has a fault. | Nothing. If it repeats, check the sender. |
| `INDEXER-2007` | A live view ended (`search.live_ended`) | Low | The person can start it again. The connection broke, or the data could not be read. | Nothing. |
| `INDEXER-2008` | The Indexer reported to the Control Plane (`control_plane.registered`) | Info | It is shown in the Console. The Indexer started. | Nothing. |
| `INDEXER-2009` | The Indexer could not report to the Control Plane (`control_plane.register_failed`) | Medium | It tries again. The Control Plane is stopped or not reachable. | Check the connection to the Control Plane. |
| `INDEXER-2010` | The Indexer cannot report that it is alive (`heartbeat.failed`) | Medium | The Control Plane shows it as offline after a while. Storing and searching go on. The Control Plane is stopped or not reachable. | Check the connection to the Control Plane. |
| `INDEXER-2011` | The policy could not be fetched (`policy.fetch_failed`) | Medium | The Indexer works on with the last one. The Control Plane does not answer. | Check the connection to the Control Plane. |

## Data

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-3001` | A sender sent something that is not a record (`input.record_refused`) | Low | It was left out. The others are stored. The sender uses another format, or it is not a log sender at all. | Check the format of the input and the sender. |
| `INDEXER-3002` | Received data is not stored yet (`input.storage_delayed`) | Medium | It is kept and tried again. The disk is full or slow. | Check the disk of the Indexer. |
| `INDEXER-3003` | A batch waits for its sender to try again (`ingest.retry_waits`) | Low | Nothing was stored twice and nothing is lost. The connection broke while the batch was sent. | Nothing. |
| `INDEXER-3004` | The record of stored batches cannot be used (`ingest.record_failed`) | High | Batches are not confirmed, so the senders keep them. The disk is full or damaged. | Check the disk, then restart the Indexer. |
| `INDEXER-3005` | A copy for another Indexer waits (`replication.waits`) | Medium | The data is safe here. It is sent as soon as the other one answers. The other Indexer is stopped or not reachable. | Check the other Indexer. |
| `INDEXER-3006` | The list of open copies cannot be used (`replication.record_failed`) | High | Changes are not sent to other Indexers until it works. The disk is full or damaged. | Check the disk, then restart the Indexer. |
| `INDEXER-3007` | The Indexer could not store its own numbers (`metrics.write_failed`) | Medium | Its page shows older numbers. The disk is full. | Check the disk. |
| `INDEXER-3008` | An unfinished file was removed (`storage.unfinished_removed`) | Low | It was never confirmed to its sender, who sends it again. The Indexer stopped while it wrote. | Nothing. |
| `INDEXER-3009` | Data for an unknown Index was refused (`ingest.index_unknown`) | Low | The records were not stored. The sender keeps them and tries again. The Index was deleted or never made, or the name in the policy of the sender is wrong. | Make the Index, or put the right name into the policy of the sender. |
| `INDEXER-3101` | Data was deleted (`index.data_deleted`) | Medium | Somebody asked for it, and the records cannot be brought back from this Indexer. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `INDEXER-3102` | Records were removed from an Index (`index.records_redacted`) | Medium | Somebody asked for it. The records that fit the search are gone, the rest of the Index stays. | Nothing, if it was planned. Otherwise ask the person who did it. |

## Room and load

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-4001` | An input waits because the memory is full (`input.memory_full`) | Medium | Senders over TCP are slowed down. Records over UDP can be lost. More data arrives than the Indexer can store. | Give the host more memory or add an Indexer. |
| `INDEXER-4002` | Summaries were not renewed (`rollup.failed`) | Medium | Dashboards that use them show older numbers. It is tried again. The disk is full or a file cannot be read. | Check the disk when it repeats. |
| `INDEXER-4003` | A search was refused because of the memory (`search.memory_refused`) | High | The person saw an error. A fault in the program. Searches should use the disk instead. | Repeat the search. Send the code to support. |
| `INDEXER-4004` | A background search waits (`search.background_refused`) | Low | It runs when there is room. Many searches are running. | Nothing. If it repeats, give the host more memory. |
| `INDEXER-4005` | The free room for large searches cannot be measured (`search.disk_unknown`) | Medium | Large searches use the disk without a limit. The operating system does not answer for this disk. | Check the disk. |
| `INDEXER-4006` | Files of finished searches cannot be freed (`storage.search_view_failed`) | High | They take room on the disk. A file is in use or the disk does not answer. | Check the disk, then restart the Indexer. |
| `INDEXER-4007` | The list of stored files could not be renewed (`storage.catalog_failed`) | Low | Searches read the folders instead and take longer. The disk does not answer, or a fault in the program. | Nothing. If it repeats, restart the Indexer. |
| `INDEXER-4008` | Small files were not joined to larger ones (`storage.merge_failed`) | Medium | Searches take longer. It is tried again. The disk is full or a file is in use. | Check the free room when it repeats. |
| `INDEXER-4009` | Small files were joined to larger ones (`storage.merged`) | Info | Searches are faster and need less room. The regular care of the storage. | Nothing. |
| `INDEXER-4010` | Data is not in its final files yet (`storage.write_delayed`) | High | It is safe in the write log. It is tried again. The disk is full or slow. | Free some room on the disk. |
| `INDEXER-4011` | Old data could not be moved to the archive (`archive.failed`) | Medium | It stays on the disk of the Indexer. It is tried again. The archive does not answer, or the sign-in is refused. | Check the archive of the Index. |
| `INDEXER-4012` | Old data was moved to the archive (`archive.stored`) | Info | It can be brought back. The Index keeps data on the disk only for a time. | Nothing. |
| `INDEXER-4013` | Data could not be copied to the open table format (`storage.convert_failed`) | Medium | Searches use the normal files. It is tried again. The disk is full or a file cannot be read. | Check the disk when it repeats. |
| `INDEXER-4014` | Data was copied to the open table format (`storage.converted`) | Info | Other tools can read it. It is switched on for the Index. | Nothing. |
| `INDEXER-4015` | Old data was moved to the slower disk (`storage.moved`) | Info | It can still be searched. The Index keeps new data on the fast disk only for a time. | Nothing. |
| `INDEXER-4016` | Old data could not be moved to the slower disk (`storage.move_failed`) | Medium | It stays on the fast disk. It is tried again. The slower disk is full or not there. | Check the slower disk. |
| `INDEXER-4017` | Old data was deleted (`retention.deleted`) | Info | Its time in the Index was over. The retention of the Index. | Nothing. Raise the retention when the data is needed longer. |
| `INDEXER-4018` | Old data could not be deleted (`retention.failed`) | Medium | It takes room longer than planned. It is tried again. A file is in use or the disk does not answer. | Check the disk when it repeats. |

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

## Access and security

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-6001` | Stored data does not fit its record and the Indexer stops (`storage.altered`) | Critical | A file was changed, removed or damaged after it was stored. The disk is damaged, or someone changed the files. | Do not start it again and again. Check the disk, then restore the part named in the record from a snapshot. |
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
| `INDEXER-6017` | The Control Plane does not sign its policies (`policy.unsigned`) | Medium | The Indexer takes them only over its protected connection. Signing is switched off. | Switch it on in the settings of the Control Plane. |
| `INDEXER-6018` | A lock for protected data was not given back (`hold.release_failed`) | High | The next start waits for it. The program was stopped at a bad moment. | Restart the Indexer. |
| `INDEXER-6019` | A legal hold could not be confirmed (`hold.unconfirmed`) | High | The data stays protected here. The disk or the Control Plane did not answer. | Open the hold in the Console and check its state. |
| `INDEXER-6020` | A change of stored files was not added to the proof (`storage.proof_failed`) | High | The data is there. The proof that nothing was changed has a gap. The disk is full. | Check the disk, then start a check of the stored data. |
| `INDEXER-6021` | Stored data was changed or is missing (`integrity.broken`) | Critical | The check of the stored data found files that do not fit their proof. Searches may miss or show wrong records. Somebody changed files on the host, or the disk is broken. | Keep the disk as it is for the investigation. Restore the Index from a snapshot or from its copy. |
| `INDEXER-6022` | A caller used a revoked certificate (`certificate.revoked_used`) | High | It was refused. Nothing was read or changed. A removed Node or Indexer still runs, or somebody has a copy of its certificate. | Find the host and stop it. Treat the key as stolen when the host should be gone. |
| `INDEXER-6023` | A caller asked for data of a tenant this Indexer does not serve (`tenant.not_served`) | High | It was refused. Nothing was read or changed. Each Indexer serves only the tenant it enrolled into. A Node destination or a setting names the wrong Indexer, or a credential of another tenant was used. | Check which Indexer the caller was sent to. Treat the key as stolen when no setting explains it. |
| `INDEXER-6101` | Data was put under a legal hold (`index.legal_hold_placed`) | Medium | Nobody can delete this data, and no retention removes it, until the hold is released. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `INDEXER-6102` | A legal hold was released (`index.legal_hold_released`) | Medium | The data follows its normal retention again and may be deleted. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `INDEXER-6103` | The data of a realm was made unreadable (`realm.crypto_erased`) | High | The key of the realm was destroyed. Nobody can read its data on this Indexer any more, and this cannot be undone. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `INDEXER-6104` | The data of a realm could not be erased (`realm.crypto_erase_failed`) | Critical | The key of the realm may still exist. Repeat the erasure until it is confirmed. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `INDEXER-6201` | Data was searched (`data.searched`) | Info | The record names who searched, in which Indexes and with which search. | Nothing. |
| `INDEXER-6202` | Data was exported (`data.exported`) | Low | Records left the platform as a file. The record names who took them and how many. | Nothing. |
| `INDEXER-6203` | A search was refused (`data.search_refused`) | Medium | Somebody asked for data they may not read. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `INDEXER-6204` | The platform searched for its own work (`data.platform_searches`) | Info | Detection rules, schedules and checks read data without a person. They are counted, not listed. | Nothing. |
| `INDEXER-6205` | The Control Plane refused to enroll this Indexer (`enrollment.refused`) | Medium | The Indexer stores nothing until it is enrolled. The token is used, expired or for another tenant. | Make a new token and enroll the Indexer again. |

## Work

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-7001` | A search runs without its archived data (`search.archive_unavailable`) | Low | The result says which time is missing. The archive does not answer. | Check the archive, then repeat the search. |
| `INDEXER-7002` | A part is missing in the report to the Control Plane (`report.incomplete`) | Low | The Control Plane shows the last numbers. A file could not be read or the Control Plane was slow. | Nothing. |
| `INDEXER-7003` | The record of a command cannot be used (`command.recovery_needed`) | High | No new command is carried out until it works. The disk is full or damaged. | Check the disk, then restart the Indexer. |
| `INDEXER-7004` | The result of a command is not known to the Control Plane yet (`command.result_waits`) | Low | It is kept and sent again. The Control Plane does not answer. | Nothing. |
| `INDEXER-7005` | The Indexer carries out a command (`command.started`) | Info | The record names it. A person or the Control Plane sent it. | Nothing. |
| `INDEXER-7006` | The update of this Indexer failed (`update.failed`) | High | It keeps the version it has. The package could not be downloaded, does not fit or the disk is full. | Solve the reason and start the update again. |
| `INDEXER-7007` | The check of the stored data did not finish (`integrity.check_failed`) | High | It is not known if all data is unchanged. A file could not be read. | Start the check again. |
| `INDEXER-7008` | Archived data could not be brought back (`archive.restore_failed`) | Medium | The archive itself is unchanged. The archive does not answer or the disk is full. | Check both and start it again. |
| `INDEXER-7009` | An operation failed after its caller left (`operation.failed`) | High | It was accepted but is not done. The disk is full, or a fault in the program. | Check the object named before this record and repeat the action. |
| `INDEXER-7010` | A snapshot was made (`snapshot.created`) | Info | The data can be restored from it. The plan or a person started it. | Nothing. |
| `INDEXER-7011` | Data was restored from a snapshot (`snapshot.restored`) | Low | The record says how much. A person started it. | Check that the data is there. |
| `INDEXER-7012` | A snapshot could not be made (`snapshot.failed`) | High | The last one stays. The target is full or does not answer. | Check the target of the snapshots. |

## Program fault

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-9010` | A finished search could not be closed (`search.state_failed`) | High | Its place stays taken until the restart. A fault in the program. | Restart the Indexer when searches are refused. Send the code to support. |
| `INDEXER-9011` | A request failed because of a fault in the Indexer (`request.failed`) | High | The Control Plane got an error. Nothing was changed. A fault in the program or the disk. | Send the code and the correlation id to support. |
| `INDEXER-9012` | The record of a change to stored data cannot be used (`change.record_failed`) | High | Open changes wait. Nothing is changed twice. The disk is full or damaged. | Check the disk, then restart the Indexer. |
| `INDEXER-9013` | A command was not carried out (`command.refused`) | Medium | Nothing was changed. Its form is wrong, or it is not allowed any more. | Send it again. Update the Indexer when it repeats. |

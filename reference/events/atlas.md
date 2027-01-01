---
description: "Look up a code of Atlas: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
---

# Atlas events

Every record of Atlas about what happened, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

What people did is on [its own page](atlas-audit.md).

## Start, stop and update

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `ATLAS-1001` | Reading old data stopped (`collector.backfill_stopped`) | High | It is tried again from the same place. Nothing is skipped or read twice. A fault in the program. | Send the code to support when it comes again. |
| `ATLAS-1003` | This Node has nothing to collect (`collector.idle`) | Info | It waits for its first input. No input is switched on in its policy. | Add an input to the Node Policy. |
| `ATLAS-1004` | Collecting started (`collector.started`) | Info | The sources are read. The Node started or its policy changed. | Nothing. |

## Connection

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `ATLAS-2001` | A directory could not be read (`directory.sync_failed`) | Medium | People and hosts in Atlas stay as they were. The directory does not answer or refuses the sign-in. | Check the directory with its test. |
| `ATLAS-2002` | A live view was interrupted (`live.interrupted`) | Low | The page goes on by itself from the last record. The Indexer does not answer, or the connection broke. | Nothing. If it repeats, check the Indexer. |
| `ATLAS-2005` | The list of fields could not be read (`search.fields_unavailable`) | Medium | The editor suggests nothing. Searches work. The Indexer does not answer. | Check the Indexer. |
| `ATLAS-2007` | A source of threat intelligence could not be read (`intel.source_failed`) | Medium | The indicators it brought before stay in use. It is tried again. The source does not answer, refuses the key, or sent something unreadable. | Open the source and test it. |
| `ATLAS-2008` | Syslog cannot be received on an address (`syslog.listener_failed`) | High | Senders to this address reach nobody. The port is in use or not allowed. | Free the port or change the input. |
| `ATLAS-2009` | Syslog is received on an address (`syslog.listener_opened`) | Info | Senders can send here. The Node started or the input was saved. | Nothing. |
| `ATLAS-2010` | A syslog connection broke (`syslog.receive_failed`) | Low | The sender connects again. The network broke, or too many connections are open. | Nothing. If it repeats, check the sender. |
| `ATLAS-2011` | Changes of files are noticed later (`collector.watch_unavailable`) | Low | The files are checked at a fixed interval. The operating system allows no more file watchers. | Nothing. Raise the limit of the host when it matters. |
| `ATLAS-2012` | An Indexer could not join (`indexer.join_failed`) | Medium | It tries again by itself, and its token was not used. The database did not answer, or the Control Plane was still starting. | Nothing. If it repeats, check the database. |
| `ATLAS-2020` | An Indexer cannot run the parser of an Index (`index.parser_held`) | High | The lines for this Index wait at their Nodes. Nothing is lost. The pack needs a newer version of the Indexer. | Update the Indexer, or install the version of the pack before. |
| `ATLAS-2021` | An Index that only its Indexer knew is in the catalog again (`index.found`) | Medium | Its records can be searched. The database came back from a copy that is older than the Index. | Check its description and how long it is kept, under Indexes. |
| `ATLAS-2022` | The table of countries could not be read (`countries.not_read`) | Medium | Records lack the country of an address, and iplocation finds none. The file that the Indexer Policy names is not on this computer, or a row in it is wrong. | Check the path in the Indexer Policy, and the file. |
| `ATLAS-2023` | An Indexer did not get its certificate (`indexer.certificate_failed`) | High | It asks again by itself. An Indexer without a certificate takes no records and no searches. The authority that signs certificates did not answer, or refused. | Check the authority under Settings, Certificates. |
| `ATLAS-2024` | An Indexer asked something that could not be answered (`indexer.answer_failed`) | Medium | It asks again by itself. The database did not answer. | Nothing. If it repeats, check the database. |
| `ATLAS-2025` | An Indexer did not take the list of those who may talk to it (`indexer.lists_refused`) | High | The list before still counts there. A Node or a Control Plane that is new is turned away. The Indexer has an older version, or a certificate in the list cannot be read. | Update the Indexer. If it repeats, check the authority under Settings, Certificates. |
| `ATLAS-2026` | The orders of an Indexer could not be compared with the database (`indexer.orders_not_compared`) | Low | New orders are signed and kept. The Indexer gets them when it answers. The Indexer is stopped, busy or not reachable. | Check the Indexer when it repeats. |
| `ATLAS-2027` | An Indexer holds an order that this deployment did not sign (`indexer.order_not_ours`) | High | The order is not taken in. While it is there, the Indexer removes no records. The Indexer belonged to another deployment, or the key of this one was lost. | Compare the Indexer with the deployment it came from before anything is deleted on it. |
| `ATLAS-2028` | An Indexer did not take its new settings (`indexer.settings_refused`) | High | It goes on with the settings before. A parser or a port in the settings needs another version of the Indexer. | Update the Indexer, or undo the last change of its packs or its policy. |
| `ATLAS-2029` | What was done with an Index reaches its Indexers later (`index.orders_delayed`) | Low | It is written down, and it is tried again within seconds. The database or an Indexer did not answer. | Nothing. If it repeats, check the Indexers. |
| `ATLAS-2030` | A legal hold that only an Indexer knew is in the list again (`legal_hold.found`) | Medium | The records stay as they are held. The database came back from a copy that is older than the hold. | Check the hold on the page of its Index. |
| `ATLAS-2031` | How an Indexer is could not be written down (`indexer.state_not_written`) | Low | Its page shows the state from before. After a minute and a half it counts as away, although it answers. The database did not take the change. | Check the database. It is written down with the next state, every 30 seconds. |
| `ATLAS-2032` | An Indexer knows a newer list of the Control Planes than the database (`indexer.knows_more`) | Medium | It keeps its own list until the platform has taken over what it knows. Everything else goes on. The database came back from an older copy. | Nothing. The platform asks all Indexers and says what it found. |
| `ATLAS-2033` | The Indexers that work together were told who they are (`indexer.stated`) | Low | A new one was named, one was given up for good, or one has another address. Each of them gets the new list. Somebody joined or removed an Indexer, or moved one. | Nothing. |
| `ATLAS-2034` | The Indexers could not be told who works together (`indexer.not_stated`) | Medium | They go on with the list of before. A new Indexer gets no records until it is named. The database did not answer, or an Indexer gave an answer that cannot be read. | It is tried again every few seconds. If it repeats, read the message. |
| `ATLAS-2035` | An Indexer works with the others now (`indexer.works_with_others`) | Low | New records go to it, and searches read what it has. It joined, and all Indexers that can be reached know it. | Nothing. |
| `ATLAS-2036` | An Index is made again, because no Indexer had it (`index.made_anew`) | Medium | It holds no records yet. Nothing was lost: none was ever stored in it. The Indexer that began to make it was lost before another one had it. | Nothing. |

## Data

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `ATLAS-3003` | The status of a collector is shown late (`collector.status_delayed`) | Low | Its data is stored. The database did not answer. | Nothing. |
| `ATLAS-3004` | The records behind an alert could not be read (`alert.records_unreadable`) | Low | The alert itself is complete. The Indexer does not answer, or the records are past their retention. | Check the Indexer. |
| `ATLAS-3006` | Records were lost before they could be read (`collector.records_missed`) | High | The record says when. New records are collected. The log of the host is too small or was cleared while the Node was stopped. | Make the log of the host larger. If nobody cleared it, treat it as a security event. |
| `ATLAS-3007` | A source could not be read (`collector.read_failed`) | Medium | It is tried again from the same place. Nothing is skipped. The Node has no right to read it, or it does not exist. | Check the rights of the Node and the name of the source. |
| `ATLAS-3008` | The list of files already read was damaged (`collector.list_replaced`) | Medium | A new one was made. Some files can be read twice. The disk failed or the host stopped while it was written. | Nothing. |
| `ATLAS-3009` | A file was changed after it was read (`collector.object_changed`) | Low | The record says if it was read again. The source writes into old files. | Set the source to write new files. |
| `ATLAS-3036` | Source is silent (`source.silent`) | Medium | Nothing arrives from it any more, so rules find nothing in its data. | Look at the sender and at the way to it. |
| `ATLAS-3037` | Source delivers again (`source.delivers_again`) | Info | Data arrives again. The record holds how long nothing came. | Nothing. |
| `ATLAS-3038` | Source has a problem (`source.problem`) | Medium | Its data may be late, incomplete or not readable. The record holds what is wrong. | Correct what the record names on the source or its sender. |
| `ATLAS-3039` | Problem of a source is over (`source.problem_over`) | Info | Its data arrives as expected again. | Nothing. |
| `ATLAS-3040` | A source can be read again (`collector.read_again`) | Info | Reading goes on from the same place. The disk or share is back. | Nothing. |
| `ATLAS-3041` | Items of a source cannot be read (`collector.item_unreadable`) | Medium | Reading goes on behind them. The event names the first ten objects and messages. Lines of a file are collected with replacement characters. They are damaged, or they do not have the format of the input. | Repair them at the source, or correct the format of the input. |
| `ATLAS-3042` | A store lists objects but does not send them (`collector.object_refused`) | Medium | The input goes on with the next object and asks for these ones again. The event names the first ten of them. The credential may not read them or not use their encryption key, or they are archived. | Give the credential these rights, or restore the archived objects. |
| `ATLAS-3043` | Received syslog of another tenant was set aside (`syslog.other_tenant`) | Medium | It is not sent to the tenant that the Node has now. It is deleted after 30 days. The Node belonged to another tenant when the messages came. | Nothing. If you need the messages, let the Node join their tenant again. |
| `ATLAS-3044` | Syslog messages were lost (`syslog.messages_lost`) | High | The record says how many since the last one. Senders over TCP wait and lose nothing here. The room for waiting logs is used up, or more messages came than the Node can take. | Check that the Indexer can be reached. Give waiting logs more room, or let the senders use TCP. |
| `ATLAS-3045` | Sources wait because too many logs already wait for their Indexer (`collector.paused`) | Medium | They go on at the same place later. Sources for other Indexers are still read, and syslog is still taken. The Indexer cannot be reached, or it takes less than the Node reads. | Check the Indexer. Keep rotated files until reading goes on. |
| `ATLAS-3046` | Sources are read again after they waited (`collector.goes_on`) | Info | Reading goes on from the same place. Waiting logs were delivered, so there is room again. | Nothing. |
| `ATLAS-3047` | Nobody received syslog for a while (`syslog.not_received`) | Medium | What was sent over UDP in this time is lost. The record says from when to when. The Node was stopped or ended by itself. An update keeps the ports open and loses nothing. | Nothing. Where no message may be missing, let the senders use TCP or put a second Node behind the same address. |

## Room and load

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `ATLAS-4001` | Ended indicators are still in the list (`intel.cleanup_waits`) | Low | They are removed with the next reading. The database did not answer. | Nothing. |
| `ATLAS-4002` | The place reached in a source could not be saved (`collector.position_not_saved`) | Medium | After a restart some records can be read twice. The disk is full or the folder cannot be written. | Free some room on the disk. |

## Settings and policies

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `ATLAS-5001` | A setting of Atlas could not be read (`settings.unreadable`) | Medium | The default is used until it can be read. The database did not answer, or the stored value is damaged. | Open the setting, check it and save it again. |
| `ATLAS-5004` | A rule that is tested in steps could not be judged (`rule.rollout_failed`) | Medium | It stays at its step. The database or the Indexer did not answer. | Open the rule and check its test. |
| `ATLAS-5007` | New settings for collecting were refused (`collector.settings_refused`) | High | The Node collects with the last good ones. A value does not fit to this Node. | Correct the input named in the record. |
| `ATLAS-5008` | A setting of an input is wrong (`collector.input_invalid`) | High | This part of the input is left out. Its records are still collected. The pattern or the time zone is written wrongly, or the Control Plane is newer than the Node. | Correct the input in the Console, or update the Node. |
| `ATLAS-5009` | An input does not fit to this host (`collector.input_unsupported`) | Low | It collects nothing here. Windows logs exist only on Windows. | Remove the input from the policy of this Node. |
| `ATLAS-5109` | An Indexer gets its new settings later (`indexer.settings_delayed`) | Low | It works with the settings it has. Many changes came at the same time. | Nothing. |
| `ATLAS-5110` | A rule was switched off because its schedule is wrong (`rule.schedule_invalid`) | High | It finds nothing until it is switched on again. The schedule never comes, for example on 30 February. | Correct the schedule and switch the rule on. |
| `ATLAS-5111` | An input cannot be used by this Node (`collector.input_held`) | High | It collects nothing and keeps its position. The other inputs go on. The Control Plane is newer than the Node, or a setting is wrong. | Update the Node, or correct the input in the Console. |

## Access and security

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `ATLAS-6001` | The records behind an alert were not shown (`alert.records_hidden`) | Info | The person may see the alert, but not the Index behind it. The role of the person. | Give the role access to the Index when it is wanted. |
| `ATLAS-6002` | A stored pipeline or its fields were changed outside Atlas (`pipeline.altered`) | High | It is not used. The database was changed. | Install the pack of the pipeline again. Find out who changed the database. |
| `ATLAS-6003` | A stored search was changed outside Atlas (`search.record_altered`) | High | It is not shown. The database was changed. | Find out who changed it. Run the search again. |
| `ATLAS-6004` | A report was paused (`report.paused`) | High | It is not sent until a person allows it again. Its right to read the data ended. | Open the report and approve it again. |
| `ATLAS-6005` | A report has no right to read its data and could not be paused (`report.access_lost`) | High | It sends nothing. The database did not answer. | Open the report and pause it. |
| `ATLAS-6006` | Records are held back because values cannot be hidden (`collector.redaction_failed`) | Critical | Nothing is sent from this input, so no private value leaves the host. The rule for hiding values is written wrongly. | Correct the rule in the Console. |
| `ATLAS-6015` | It was not recorded who searched (`search.records_lost`) | High | Too many different searches came at once. The searches were answered. The record holds how many of them are missing in the audit Index. A program that searches without a pause, or a database that did not answer for a long time. | Find out who searched so much, in Discover under History. |
| `ATLAS-6016` | The last records of who searched are missing (`search.records_not_kept`) | Medium | They wait in memory for up to half a minute, and this Control Plane stopped before they were taken. The database did not answer while the Control Plane stopped. | Nothing. If it repeats, check the database. |
| `ATLAS-6017` | An Indexer joined (`indexer.joined`) | Info | The Control Plane calls it now and gives it its certificate and its settings. Somebody ran the join command with a token. | Nothing when it was planned. Otherwise remove the Indexer. |

## Work

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `ATLAS-7001` | It is not known if a technology received a detection (`detection.receiver_unknown`) | Low | It is asked again. The other technology does not answer. | Nothing. Check the technology when it lasts. |
| `ATLAS-7002` | The result of a rule run is not known yet (`detection.result_unknown`) | Medium | It is asked again. No alert is made twice. The Indexer does not answer. | Check the Indexer when it lasts. |
| `ATLAS-7003` | It was not checked if a rule sees all its data (`detection.check_delayed`) | Medium | It is checked with the next round. The Indexer does not answer or is busy. | Nothing. If it lasts, check the Indexer. |
| `ATLAS-7004` | Rules no longer see all their data (`detection.coverage_lost`) | High | Attacks in the missing data raise no alert. An Index is missing, has no data, or an Indexer is gone. | Open the rules with a warning and check their Index. |
| `ATLAS-7005` | Nobody was told that rules lost data (`detection.notice_failed`) | Medium | The state is shown on the rules. The notice is tried again. The database did not answer. | Check the rules page. |
| `ATLAS-7006` | A package of another technology was refused (`exchange.refused`) | Medium | Nothing was added. The sender was told. It has no valid name or version. | Check the technology that sent it. |
| `ATLAS-7007` | A package of another technology was added (`exchange.received`) | Info | Its rules or hunts can be used. The other technology sent it. | Nothing. |
| `ATLAS-7008` | A technology took back what it sent (`exchange.recalled`) | Low | The rule or hunt is switched off. The technology found it wrong or too old. | Check if you still need it. |
| `ATLAS-7009` | A case could not be given to the other technology (`case.handoff_failed`) | Medium | It is tried again. The other technology does not answer. | Check the technology. The case itself is complete. |
| `ATLAS-7011` | A notice could not be created (`notice.not_created`) | Medium | The person was not told. The change itself is done. The database did not answer. | Check the database. |
| `ATLAS-7012` | A directory was read (`directory.synced`) | Info | The record says how many entries came. The regular round. | Nothing. |
| `ATLAS-7013` | A baseline could not be computed (`baseline.failed`) | Medium | The last one is used. It is tried again. The Indexer or the database did not answer. | Check the Indexer when it repeats. |
| `ATLAS-7015` | Data could not be fetched from a source (`puller.failed`) | Medium | It is tried again with the next round. Nothing is skipped. The source or the database does not answer. | Open the source and look at its last run. |
| `ATLAS-7016` | Files were changed after they were read (`puller.object_changed`) | Low | The record says if they were read again. The source writes into old files. | Set the source to write new files. |
| `ATLAS-7017` | Reading old data waits (`backfill.waits`) | Medium | It goes on by itself. It could not be found out whether the person who started it may still do that. | Check the database. |
| `ATLAS-7018` | A pack could not be brought up to date (`pack.reconcile_failed`) | Medium | It works as it is. It is tried again. The database or the Indexer did not answer. | Open the pack when it lasts. |
| `ATLAS-7019` | A pack was installed (`pack.installed`) | Info | Its dashboards, rules and reports can be used. Atlas brought it or a connector needs it. | Nothing. |
| `ATLAS-7021` | The pack of a removed connector was removed (`pack.removed`) | Info | Its data stays. The connector was removed. | Nothing. |
| `ATLAS-7022` | A pack could not be installed, changed or removed (`pack.failed`) | Medium | Everything is as it was before. See the reason in the record. | Solve the reason and start it again. |
| `ATLAS-7023` | A pack is installed only in part (`pack.recovery_needed`) | High | Some of its content is there. It is tried again. The database or the Indexer did not answer in the middle. | Open the pack and press Recover. |
| `ATLAS-7026` | A search failed (`search.failed`) | Medium | The person sees the reason. The query has a fault, or an Indexer does not answer. | Open the search and read its message. |
| `ATLAS-7027` | An export ended without a file (`export.failed`) | Medium | Nothing can be downloaded. The search failed, or the storage is full. | Start the export again. |
| `ATLAS-7028` | A report could not be made (`report.failed`) | Medium | It is tried again as often as it is set. A panel failed, or an Indexer does not answer. | Open the report and look at its last run. |
| `ATLAS-7029` | A report was made but not sent (`report.not_sent`) | Medium | It can be downloaded on its page. The mail server does not answer, or the person may not get it. | Check the mail senders, then send it again. |
| `ATLAS-7030` | Not all people were told about a report (`report.notice_limited`) | Low | Too many people can manage it. Many members have the right to manage reports. | Name the people for the report. |
| `ATLAS-7031` | Runs of a report were left out (`report.runs_skipped`) | Low | They were due while Atlas was stopped. The Control Plane was stopped. | Start the report by hand when you need it. |
| `ATLAS-7032` | Old report files were removed (`report.files_removed`) | Info | Their time is over. The retention of reports. | Nothing. |
| `ATLAS-7033` | The risk of an alert could not be counted (`risk.failed`) | Medium | It is tried again. The database did not answer. | Nothing. If it repeats, check the database. |
| `ATLAS-7034` | An alert is missing in the risk of its host or person (`risk.abandoned`) | High | All tries failed. See the reason in the record. | Look at the alert by hand. Send the code to support. |
| `ATLAS-7035` | A host or person reached the risk limit (`risk.limit_reached`) | Low | An alert was raised for it. Many alerts name the same host or person. | Open it and look at its alerts. |
| `ATLAS-7086` | It is not known if an alert was passed on (`detection.action_unknown`) | Medium | It is checked and sent again when it did not arrive. The other system did not answer, or the Control Plane was interrupted. | Nothing. If it lasts, check the integration. |
| `ATLAS-7087` | A step of a playbook was interrupted (`playbook.interrupted`) | Medium | It goes on from what is recorded. No step runs twice without being asked. The database did not answer, or the Control Plane was interrupted. | Open the run when it does not go on. |
| `ATLAS-7088` | A part of the detection round did not work (`detection.round_failed`) | Medium | The other rules run. It is tried again with the next round. The database did not answer. | Nothing. If it repeats, check the database. |
| `ATLAS-7089` | Detection rule failed (`rule.run_failed`) | Medium | The rule could not look at its events. It is tried again by itself, and the time it missed is searched then. The record holds the reason. | Nothing while it fails now and then. When it keeps failing, correct the reason the record names. |
| `ATLAS-7090` | Detection rule needs a person (`rule.needs_a_person`) | High | Trying again does not help, so the rule finds nothing. Once it works, it searches the time it missed. | Correct what the record names, such as the query or the Indexes the rule reads. |
| `ATLAS-7091` | Detection rule works again (`rule.works_again`) | Info | The rule looked at its events. The record holds how long it did not work. | Nothing. |
| `ATLAS-7092` | Detection rule is slow (`rule.slow`) | Low | A run takes more than half of the time between two runs. Above that time runs are late. | Let the rule search fewer Indexes or a shorter time. |
| `ATLAS-7093` | Playbook finished (`playbook.finished`) | Info | Every step was done. The record names the alert or the case it ran for. | Nothing. |
| `ATLAS-7094` | Playbook did not finish (`playbook.failed`) | Medium | A step failed, so the steps after it may not have run. The record names the step and the reason. | Check what the steps before it did, correct the failed step and run the playbook again. |
| `ATLAS-7095` | Result of a playbook is not known (`playbook.unsure`) | Medium | A step was sent and no answer came. | Look in the other system whether it was done before it is sent again. |

## Findings and decisions

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `ATLAS-8070` | Alert opened (`alert.opened`) | Medium | A detection rule found something. The severity is the one of the rule. | Open the alert and decide what it is. |
| `ATLAS-8071` | Alert acknowledged (`alert.acknowledged`) | Medium | Somebody looks at it. The record holds how long it waited. | Nothing. The person named in the record looks at it. |
| `ATLAS-8072` | Alert assigned (`alert.assigned`) | Medium | The person named in the record takes care of it. | Nothing. |
| `ATLAS-8073` | Alert without an owner (`alert.unassigned`) | Medium | Nobody takes care of it any more. | Assign it to a person. |
| `ATLAS-8074` | Alert closed (`alert.closed`) | Medium | Somebody decided what it was. The record holds the decision and how long it took. | Nothing. |
| `ATLAS-8075` | Alert opened again (`alert.reopened`) | Medium | It was closed and needs somebody again. | Assign it to a person and decide again what it is. |

## Program fault

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `ATLAS-9010` | A part of Atlas registered itself wrongly (`program.registration_refused`) | High | The wrong entry was left out. A fault in the program. | Send the code and the part to support. |
| `ATLAS-9011` | Merged hosts or people point at each other in a circle (`entity.chain_broken`) | High | Their page cannot be shown. A fault in the program. | Undo the last merge. Send the code to support. |
| `ATLAS-9013` | An approval and the change behind it do not fit together (`approval.state_different`) | Medium | The change is not done until they do. The database was not reachable between two steps. | Open the request and decide it again. |
| `ATLAS-9015` | Received syslog waits for an input that is gone (`syslog.queue_unknown`) | Medium | It stays on the disk. The input was removed while records were waiting. | Add the input again, or remove the waiting records. |

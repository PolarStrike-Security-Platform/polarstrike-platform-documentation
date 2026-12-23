---
description: "Look up a code of Atlas: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
---

# Atlas audit trail

Every record of Atlas about what people did, changed or were refused, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

What happened without a person is on [its own page](atlas.md).

## Connection

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `ATLAS-2012` | Joining of an Indexer started (`indexer_enrollment.start`) | Medium | An Indexer can join with a token that works once. |
| `ATLAS-2013` | Indexer retired (`indexer.decommissioned`) | Medium | It takes no more records. Its data is on other Indexers. |
| `ATLAS-2014` | Indexer removed (`indexer.revoked`) | High | It is refused from now on and must join again to come back. |
| `ATLAS-2015` | Taking of records by an Indexer changed (`indexer.ingest_admission`) | Medium | The Indexer was told to take records or to stop. The record holds how far it is. |
| `ATLAS-2016` | Trouble of a source acknowledged (`source.health.acknowledged`) | Info | Somebody looks at it. |
| `ATLAS-2017` | Trouble of a source waived (`source.health.issue_waived`) | Low | Somebody decided that it stays as it is. |
| `ATLAS-2018` | Source works again (`source.health.recovery_verified`) | Info | Its records arrive as before. |

## Data

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `ATLAS-3010` | Index added (`index.create`) | Low | Records can be written to it. |
| `ATLAS-3011` | Index changed (`index.update`) | Low | Its settings are different. |
| `ATLAS-3012` | Deletion of an Index requested (`index.delete`) | High | Every record in it is deleted once the deletion is approved. |
| `ATLAS-3013` | Deletion of an Index approved (`index.deletion.approved`) | High | Every record in it is being deleted. |
| `ATLAS-3014` | Deletion of an Index rejected (`index.deletion.rejected`) | Low | The Index stays. |
| `ATLAS-3015` | Request to delete an Index withdrawn (`index.deletion.withdrawn`) | Info | The Index stays. |
| `ATLAS-3016` | Time records are kept changed (`index.retention_changed`) | Medium | Records older than the new time are deleted. |
| `ATLAS-3017` | Index closed for writing (`index.read_only_enabled`) | Low | It can be searched. New records are refused. |
| `ATLAS-3018` | Index open for writing (`index.read_only_disabled`) | Low | New records are accepted again. |
| `ATLAS-3019` | Index protected from deletion (`index.legal_hold_placed`) | Medium | No record in it is deleted until the protection ends. |
| `ATLAS-3020` | Protection of an Index ended (`index.legal_hold_released`) | Medium | Old records are deleted again. |
| `ATLAS-3021` | Index changed on its Indexers (`index.mutation`) | Low | The change of an Index is being carried out. The record holds how far it is. |
| `ATLAS-3022` | Place of an Index checked (`index.placement_reconciled`) | Info | It is on the Indexers it belongs to. |
| `ATLAS-3023` | Values in an Index erased (`index.redact`) | Medium | The named values cannot be read any more. |
| `ATLAS-3024` | Data View added (`data_view.create`) | Low | People can search the Indexes in it under one name. |
| `ATLAS-3025` | Data View changed (`data_view.update`) | Low | Searches that use it read other Indexes or fields. |
| `ATLAS-3026` | Data View removed (`data_view.delete`) | Low | Dashboards and searches that used it show an error. |
| `ATLAS-3027` | Event schema added (`event_schema.create`) | Low | Sources can be mapped to it. |
| `ATLAS-3028` | Person or device tied to the inventory (`entity.inventory_linked`) | Info | Its owner and importance are known. |
| `ATLAS-3029` | Other name of a person or device added (`entity.alias_added`) | Info | Events with this name belong to it. |
| `ATLAS-3030` | Other name of a person or device ended (`entity.alias_closed`) | Info | New events with this name do not belong to it. |
| `ATLAS-3031` | Two persons or devices merged (`entity.merged`) | Low | They turned out to be the same. |
| `ATLAS-3032` | Person or device split (`entity.split`) | Low | It turned out to be two. |
| `ATLAS-3033` | Decision about a person or device taken back (`entity.decision_reverted`) | Low | It is as it was before. |
| `ATLAS-3034` | Check of the place of an Index requested (`index.placement_reconciliation_requested`) | Info | It is moved to the Indexers it belongs to if it is on others. |

## Settings and policies

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `ATLAS-5010` | Detection Rule added (`detection_rule.create`) | Low | It finds nothing until it is enabled. |
| `ATLAS-5011` | Detection Rule changed (`detection_rule.update`) | Low | The next run uses the new version. |
| `ATLAS-5012` | Detection Rule removed (`detection_rule.delete`) | Medium | It finds nothing any more. Its alerts stay. |
| `ATLAS-5013` | Detection Rule enabled (`detection_rule.enable`) | Low | It runs on its schedule. |
| `ATLAS-5014` | Detection Rule disabled (`detection_rule.disable`) | Medium | It finds nothing until it is enabled again. |
| `ATLAS-5015` | Detection Rule retired (`detection_rule.retire`) | Low | It does not run any more and stays readable. |
| `ATLAS-5016` | Detection Rule put into use (`detection_rule.deploy`) | Low | The named version runs from now on. |
| `ATLAS-5017` | Earlier Detection Rule in use again (`detection_rule.rollback`) | Low | The earlier version runs from now on. |
| `ATLAS-5018` | Detection Rule copied (`detection_rule.duplicate`) | Info | The copy does not run until it is enabled. |
| `ATLAS-5019` | Exception to a Detection Rule added (`detection_rule_exception.create`) | Low | Events that fit the exception raise no alert. |
| `ATLAS-5020` | Exception to a Detection Rule ended (`detection_rule_exception.revoke`) | Low | Events that fitted it raise alerts again. |
| `ATLAS-5021` | Detection Rules enabled (`detection_rule.bulk.enable`) | Low | They run on their schedules. |
| `ATLAS-5022` | Detection Rules disabled (`detection_rule.bulk.disable`) | Medium | They find nothing until they are enabled again. |
| `ATLAS-5023` | Detection Rules retired (`detection_rule.bulk.retire`) | Low | They do not run any more and stay readable. |
| `ATLAS-5024` | Detection Rule sent to review (`detection_rule_version.submit`) | Info | Somebody else has to agree before it is used. |
| `ATLAS-5025` | Detection Rule reviewed (`detection_rule_version.review`) | Low | The reviewer agreed or asked for changes. |
| `ATLAS-5026` | New Detection Rule used everywhere (`detection_rule.rollout.promoted`) | Low | The trial went well. |
| `ATLAS-5027` | New Detection Rule taken back (`detection_rule.rollout.rolled_back`) | Medium | The earlier version runs again. |
| `ATLAS-5028` | Detection Rule exported (`detection_rule.version.exported`) | Info | It was saved to a file. |
| `ATLAS-5029` | Detection Rule checked (`detection_rule.validation_run`) | Info | It ran against sample events. The record holds the result. |
| `ATLAS-5030` | Event proposed as a sample for a Detection Rule (`detection_rule.event_proposed`) | Info | Somebody else decides whether the rule is checked with it. |
| `ATLAS-5031` | Baseline added (`baseline.create`) | Low | It learns what is normal before it raises alerts. |
| `ATLAS-5032` | Baseline changed (`baseline.update`) | Low | It learns again when its data is different. |
| `ATLAS-5033` | Baseline removed (`baseline.delete`) | Low | It raises no more alerts. |
| `ATLAS-5034` | Baseline switched on (`baseline.enable`) | Low | It runs on its schedule. |
| `ATLAS-5035` | Baseline switched off (`baseline.disable`) | Low | It raises no alerts until it is switched on again. |
| `ATLAS-5036` | Baseline replaced (`baseline.superseded`) | Info | A newer one is used. |
| `ATLAS-5037` | Baseline turned into a Detection Rule (`baseline.migrated_to_rule`) | Info | The rule does the same work. |
| `ATLAS-5038` | Indexer changed (`indexer.update`) | Low | Its name or another detail is different. |
| `ATLAS-5039` | Settings of an Indexer changed (`indexer.configuration.updated`) | Low | The Indexer takes them at its next contact. |
| `ATLAS-5040` | Settings of an Indexer sent again (`indexer.configuration.payload_refreshed`) | Info | Something its settings are made from has changed. |
| `ATLAS-5041` | Own settings of an Indexer changed (`indexer.configuration.overrides_updated`) | Low | This Indexer differs from its Indexer Policy. |
| `ATLAS-5042` | Indexer Policy given to an Indexer (`indexer.configuration.policy_assigned`) | Low | The Indexer works with this policy. |
| `ATLAS-5043` | Indexer follows the general Indexer Policy (`indexer.configuration.policy_inherited`) | Low | It has no policy of its own any more. |
| `ATLAS-5044` | Technology of an Indexer changed (`indexer.product.assigned`) | Medium | It keeps the data of another technology. |
| `ATLAS-5045` | Indexer Policy added (`indexer_policy.create`) | Low | Indexers can be given this policy. |
| `ATLAS-5046` | Indexer Policy changed (`indexer_policy.update`) | Low | Its Indexers follow the new version once it is published. |
| `ATLAS-5047` | Indexer Policy removed (`indexer_policy.delete`) | Medium | Its Indexers follow the general policy. |
| `ATLAS-5048` | Indexer Policy published (`indexer_policy.activate`) | Medium | Every Indexer of the policy takes the new settings at its next contact. |
| `ATLAS-5049` | Indexer Policy switched off (`indexer_policy.deactivate`) | Medium | Its Indexers follow the general policy. |
| `ATLAS-5050` | Indexer Policy given to Indexers (`indexer_policy.assign`) | Low | The named Indexers work with this policy. |
| `ATLAS-5051` | Rollout of an Indexer Policy started (`indexer_policy_rollout.create`) | Low | The new settings reach the Indexers step by step. |
| `ATLAS-5052` | Source added (`source.create`) | Low | Its records are collected once it is switched on. |
| `ATLAS-5053` | Settings of a source changed (`source.configuration`) | Low | The record holds how far the change is. |
| `ATLAS-5054` | Place to go on reading a source changed (`source.continuity`) | Medium | Records may be read again or left out. The record holds how far it is. |
| `ATLAS-5055` | Source switched on, paused or retired (`source_lifecycle.update`) | Low | The record holds the new state. |
| `ATLAS-5056` | Settings of a fetched source changed (`puller.configuration`) | Low | The record holds how far the change is. |
| `ATLAS-5057` | Change of a fetched source given up (`puller.configuration.abandoned`) | Low | The old settings stay. |
| `ATLAS-5058` | Fetched source turned into a source of a Node Policy (`puller.migrated`) | Low | Nodes collect it from now on. |
| `ATLAS-5059` | Fetched source back to its old form (`puller.migration_rolled_back`) | Low | The Control Plane fetches it again. |
| `ATLAS-5060` | Pipeline added (`pipeline.create`) | Low | Records can be changed by it before they are stored. |
| `ATLAS-5061` | Pipeline removed (`pipeline.delete`) | Low | Records are stored without it. |
| `ATLAS-5062` | Draft of a pipeline discarded (`pipeline.draft_deleted`) | Info | The version in use stays. |
| `ATLAS-5063` | Pipeline checked (`pipeline.evaluated`) | Info | It ran with sample records. The record holds the result. |
| `ATLAS-5064` | Rollout of a pipeline started (`pipeline.rollout`) | Medium | Records are changed by the new version on the named Nodes. |
| `ATLAS-5065` | Rollout of a pipeline cancelled (`pipeline.rollout.cancelled`) | Low | The Nodes keep the version they have. |
| `ATLAS-5066` | Rollout of a pipeline given up (`pipeline.rollout.abandoned`) | Low | The Nodes keep the version they have. |
| `ATLAS-5067` | Difference of a pipeline reviewed (`pipeline.drift.reviewed`) | Info | A Node runs another version than planned, and somebody looked at it. |
| `ATLAS-5068` | Pack installed (`pack.installation`) | Medium | Its dashboards, rules and searches can be used. The record holds how far it is. |
| `ATLAS-5069` | Pack installed (`pack.install`) | Low | Its dashboards, rules and searches can be used. |
| `ATLAS-5070` | Pack updated (`pack.upgrade`) | Low | Its dashboards, rules and searches are the ones of the new version. |
| `ATLAS-5071` | Settings of a pack changed (`pack.configure`) | Low | Its parts use the new values. |
| `ATLAS-5072` | Earlier pack in use again (`pack.rollback`) | Medium | Its dashboards, rules and searches are the ones of the earlier version. |
| `ATLAS-5073` | Pack removed (`pack.delete`) | Medium | Its dashboards, rules and searches are gone. |
| `ATLAS-5074` | Pack imported from a file (`pack.import`) | Low | It can be installed. |
| `ATLAS-5075` | Part of a pack switched on or off (`pack.asset_state`) | Low | The record names the part. |
| `ATLAS-5076` | Part taken over by a pack (`pack.definition.adopted`) | Info | The built-in pack takes care of it from now on. |
| `ATLAS-5077` | Own settings of a pack kept (`pack.authored_settings_reconciled`) | Info | They survived the update of the pack. |
| `ATLAS-5078` | Indexes of a pack's rules updated (`pack.rule_index_scope_reconciled`) | Info | The rules search the Indexes their data goes to. |
| `ATLAS-5079` | Rule for own packs changed (`pack.policy.realm_authored`) | Medium | People can or cannot install packs they made themselves. |
| `ATLAS-5080` | Rollout of a pack started (`pack.rollout.start`) | Low | Tenants get it step by step. |
| `ATLAS-5081` | Rollout of a pack goes on (`pack.rollout.promote`) | Low | The next tenants get it. |
| `ATLAS-5082` | Rollout of a pack stopped (`pack.rollout.halt`) | Medium | No further tenant gets it. |
| `ATLAS-5083` | Maker of packs trusted (`pack_publisher.create`) | Low | Packs signed by this maker can be installed. |
| `ATLAS-5084` | Maker of packs no longer trusted (`pack_publisher.delete`) | Low | New packs of this maker are refused. |
| `ATLAS-5085` | Dashboard added (`dashboard.create`) | Info | It can be opened by whoever it is shared with. |
| `ATLAS-5086` | Dashboard changed (`dashboard.update`) | Info | Everybody who opens it sees the new version. |
| `ATLAS-5087` | Dashboard removed (`dashboard.deleted`) | Info | Reports made from it stop. |
| `ATLAS-5088` | Dashboard copied (`dashboard.duplicated`) | Info | The copy can be changed freely. |
| `ATLAS-5089` | Dashboard imported from a file (`dashboard.imported`) | Info | It can be used. |
| `ATLAS-5090` | Dashboard exported (`dashboard.exported`) | Info | It was saved to a file. |
| `ATLAS-5091` | Sharing of a dashboard changed (`dashboard.sharing_updated`) | Info | Other people can or cannot open it. |
| `ATLAS-5092` | First dashboard chosen (`dashboard.realm_default_set`) | Info | Everybody sees it first. |
| `ATLAS-5093` | Panel added (`visualization.create`) | Info | Dashboards can use it. |
| `ATLAS-5094` | Panel changed (`visualization.update`) | Info | Every dashboard that uses it shows the new version. |
| `ATLAS-5095` | Panel removed (`visualization.delete`) | Info | Dashboards that used it show an empty place. |
| `ATLAS-5096` | Rules for risk points changed (`risk.settings_updated`) | Low | Risks are counted in another way. |
| `ATLAS-5097` | Prices of storage changed (`cost.model_saved`) | Low | Costs are counted with the new prices. |
| `ATLAS-5098` | Budget added (`cost.budget_created`) | Low | A warning comes before it is used up. |
| `ATLAS-5099` | Budget changed (`cost.budget_updated`) | Low | The warning follows the new amount. |
| `ATLAS-5100` | Budget removed (`cost.budget_deleted`) | Low | No warning comes any more. |
| `ATLAS-5101` | Sigma rules imported (`sigma.import`) | Low | They are Detection Rules now and do not run until they are enabled. |
| `ATLAS-5102` | Required data added (`readiness.requirement.created`) | Low | The platform checks that this data arrives. |
| `ATLAS-5103` | Required data removed (`readiness.requirement.retired`) | Low | The platform does not check it any more. |
| `ATLAS-5104` | Intelligence source added (`threat_intelligence_source.create`) | Low | Its values are looked for in new events. |
| `ATLAS-5105` | Intelligence source changed (`threat_intelligence_source.update`) | Low | Its values are fetched with the new settings. |
| `ATLAS-5106` | Intelligence source removed (`threat_intelligence_source.delete`) | Low | Its values are not looked for any more. |
| `ATLAS-5107` | Intelligence source switched on (`threat_intelligence_source.enable`) | Low | Its values are looked for in new events. |
| `ATLAS-5108` | Intelligence source switched off (`threat_intelligence_source.disable`) | Low | Its values are not looked for. |

## Access and security

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `ATLAS-6007` | Erasing all data of a tenant requested (`realm.crypto_erase`) | High | Its keys are destroyed once this is approved. Nobody can read the data after that. |
| `ATLAS-6008` | Erasing all data of a tenant approved (`realm.crypto_erase.approved`) | High | Its keys are being destroyed. |
| `ATLAS-6009` | Erasing all data of a tenant rejected (`realm.crypto_erase.rejected`) | Low | The data stays. |
| `ATLAS-6010` | Request to erase all data of a tenant withdrawn (`realm.crypto_erase.withdrawn`) | Info | The data stays. |
| `ATLAS-6011` | Identity of an Indexer renewed (`indexer.identity.renewal`) | Low | It gets a new key and certificate. The record holds how far it is. |
| `ATLAS-6012` | Storage key of an Indexer replaced (`indexer.storage_key.rotate`) | Medium | New data is encrypted with the new key. |
| `ATLAS-6013` | Password of a source replaced (`source_http_push_credential.rotate`) | Medium | Whoever sends records needs the new one. |

## Work

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `ATLAS-7036` | Detection Rule ran by hand (`detection_rule.run_now`) | Info | It ran outside its schedule. |
| `ATLAS-7038` | Detection Rule runs over older events (`detection.backfill_requested`) | Info | The record names the time that is searched. |
| `ATLAS-7039` | Running over older events cancelled (`detection.backfill_cancelled`) | Low | Alerts that were already raised stay. |
| `ATLAS-7040` | Running over older events given up (`detection.backfill_command_abandoned`) | Low | Nothing was searched. |
| `ATLAS-7041` | Missed time of a Detection Rule settled (`detection.schedule_gap_closed`) | Info | It was searched later, or somebody decided that it is not needed. |
| `ATLAS-7042` | Settling a missed time given up (`detection.gap_closure_abandoned`) | Low | The time is still not searched. |
| `ATLAS-7043` | Action of a Detection Rule cancelled (`detection_action.cancel`) | Low | It is not done any more. |
| `ATLAS-7044` | Action of a Detection Rule tried again (`detection_action.retry`) | Low | It is sent once more. |
| `ATLAS-7045` | Action of a Detection Rule marked as done (`detection_action.record_delivery`) | Low | A person confirmed that it arrived. |
| `ATLAS-7046` | Action of a Detection Rule closed without result (`detection_action.close_unresolved`) | Medium | Nobody knows whether it arrived. |
| `ATLAS-7047` | Playbook changed (`soar.playbook_updated`) | Low | The next run uses the new version. |
| `ATLAS-7048` | Playbook added (`soar_playbook.create`) | Low | It can be run by hand or by a Detection Rule. |
| `ATLAS-7049` | Playbook removed (`soar_playbook.delete`) | Low | Detection Rules that used it do nothing in its place. |
| `ATLAS-7050` | Playbook started (`soar.execution_admitted`) | Low | The record names who or what started it. |
| `ATLAS-7051` | Start of a playbook given up (`soar.admission_abandoned`) | Low | It did not run. |
| `ATLAS-7052` | Step of a playbook cancelled (`soar_step.cancel`) | Low | The playbook stops here. |
| `ATLAS-7053` | Step of a playbook tried again (`soar_step.retry`) | Low | It is done once more. |
| `ATLAS-7054` | Step of a playbook marked as done (`soar_step.record_completion`) | Low | A person confirmed it. |
| `ATLAS-7055` | Step of a playbook closed without result (`soar_step.close_unresolved`) | Medium | Nobody knows whether it was done. |
| `ATLAS-7056` | Proof added to a step of a playbook (`soar_step.add_evidence`) | Info | The record names it. |
| `ATLAS-7057` | Playbook goes on (`soar_step.resume`) | Info | The step it waited for is settled. |
| `ATLAS-7058` | Decision about a step given up (`soar_step.decision_abandoned`) | Low | The step still waits. |
| `ATLAS-7059` | Maintenance of an Indexer (`indexer.maintenance`) | Low | An Indexer is checked or its data is restored. The record holds how far it is. |
| `ATLAS-7060` | Maintenance of an Indexer reviewed (`indexer.maintenance_review`) | Low | A person decided what happened after a result that was not clear. |
| `ATLAS-7061` | Saved search added (`log_saved_search.create`) | Info | It can be run again and on a schedule. |
| `ATLAS-7062` | Saved search changed (`log_saved_search.update`) | Info | The next run uses the new version. |
| `ATLAS-7063` | Saved search removed (`log_saved_search.delete`) | Info | Its schedule ends. |
| `ATLAS-7064` | Schedule of a saved search changed (`log_saved_search_schedule.update`) | Info | It runs at the new times. |
| `ATLAS-7065` | Schedule of a saved search removed (`log_saved_search_schedule.delete`) | Info | It runs only by hand. |
| `ATLAS-7066` | Export of search results requested (`query.export_queued`) | Low | The results are being saved to a file. |
| `ATLAS-7067` | Export of search results cancelled (`query.export_cancel_requested`) | Low | No file is kept. |
| `ATLAS-7068` | Exported search results downloaded (`query.export_downloaded`) | Medium | The records left the platform with this person. |
| `ATLAS-7069` | Sending of search results changed (`saved_search.delivery_policy_changed`) | Low | Other people get the results. |
| `ATLAS-7070` | Change of the sending of search results given up (`saved_search.delivery_policy_abandoned`) | Low | The old setting stays. |
| `ATLAS-7071` | Search results sent by schedule (`saved_search.automatic_delivery_admitted`) | Low | The record names who got them. |
| `ATLAS-7072` | Search results sent (`saved_search.result_delivery_admitted`) | Low | The record names who got them. |
| `ATLAS-7073` | Sending of search results given up (`saved_search.result_delivery_admission_abandoned`) | Low | Nobody got them. |
| `ATLAS-7074` | Arrival of search results confirmed (`saved_search.result_delivery_observed`) | Info | The other side took them. |
| `ATLAS-7075` | File of search results released (`saved_search.result_export_released`) | Low | It can be downloaded or sent. |
| `ATLAS-7076` | File of search results looked at (`saved_search.result_export_preview_released`) | Info | Nothing has been sent. |
| `ATLAS-7077` | Report added (`report.create`) | Info | It is made and sent on its schedule. |
| `ATLAS-7078` | Report changed (`report.updated`) | Info | The next one follows the new settings. |
| `ATLAS-7079` | Report removed (`report.deleted`) | Info | It is not made any more. |
| `ATLAS-7080` | Report retired (`report.retired`) | Info | It is not made any more. Older ones can still be opened. |
| `ATLAS-7081` | Report made by hand (`report.run_now`) | Info | It was made outside its schedule. |
| `ATLAS-7082` | Report sent again (`report.delivery_retried`) | Low | The first try did not arrive. |
| `ATLAS-7083` | Report taken back (`report.artifact_withdrawn`) | Low | The file cannot be opened any more. |
| `ATLAS-7084` | Messages to another system sent again (`integration.replay`) | Low | The record holds how many arrived. |
| `ATLAS-7085` | Request for intelligence sent (`intelligence_request.sent`) | Medium | Forecast or another source was asked about the values in the record. |

## Findings and decisions

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `ATLAS-8001` | Alert acknowledged (`alert.ack`) | Info | Somebody looks at it. |
| `ATLAS-8002` | Alert acknowledged for the first time (`atlas.alert.first_operator_acknowledged`) | Info | The record holds how long the alert waited for a person. |
| `ATLAS-8003` | Alert assigned (`alert.assign`) | Info | The person named in the record takes care of it. |
| `ATLAS-8004` | Alert closed (`alert.close`) | Info | Somebody decided what it was. The record holds the result. |
| `ATLAS-8005` | Alert reopened (`alert.reopen`) | Low | It needs somebody again. |
| `ATLAS-8006` | Alert in another state (`alert_status.update`) | Info | The record holds the old and the new state. |
| `ATLAS-8007` | Alerts acknowledged (`alert_bulk.ack`) | Info | Somebody looks at them. |
| `ATLAS-8008` | Alerts closed (`alert_bulk.close`) | Info | Somebody decided what they were. |
| `ATLAS-8009` | Case opened (`case.create`) | Info | The alerts in it are handled together. |
| `ATLAS-8010` | Case changed (`case.update`) | Info | Its title, severity or another detail is different. |
| `ATLAS-8011` | Case assigned (`case.assign`) | Info | The person named in the record takes care of it. |
| `ATLAS-8012` | Case in another state (`case_status.update`) | Info | The record holds the old and the new state. Closing a case closes its alerts. |
| `ATLAS-8013` | Cases merged (`case.merge`) | Low | Everything is in the case named in the record. |
| `ATLAS-8014` | Case split (`case.split`) | Low | Some of its alerts are in a new case. |
| `ATLAS-8015` | Case protected from deletion (`case.hold`) | Low | It stays until somebody takes the protection away. |
| `ATLAS-8016` | Case archived (`case.archive`) | Low | It is kept and no longer shown among the open ones. |
| `ATLAS-8017` | Case taken out of the archive (`case.restore`) | Info | It is shown among the others again. |
| `ATLAS-8018` | Alert added to a case (`case_alert.create`) | Info | The alert is handled in this case. It can be in other cases too. |
| `ATLAS-8019` | Alert taken out of a case (`case_alert.delete`) | Info | The alert itself stays. |
| `ATLAS-8020` | Event kept in a case (`case.event_attached`) | Info | A copy of the event stays in the case, also after the Index deleted it. |
| `ATLAS-8021` | Comment added to a case (`case_comment.create`) | Info | Everybody who can open the case can read it. |
| `ATLAS-8022` | Note added to a case (`case_note.create`) | Info | Everybody who can open the case can read it. |
| `ATLAS-8023` | Task added to a case (`case_task.create`) | Info | The record names who does it. |
| `ATLAS-8024` | File added to a case (`case_attachment.create`) | Low | It was checked before it was stored. |
| `ATLAS-8025` | File of a case downloaded (`case_attachment.downloaded`) | Low | The record names the person and the file. |
| `ATLAS-8026` | File removed from a case (`case_attachment.remove`) | Low | It cannot be downloaded any more. |
| `ATLAS-8027` | Case exported (`case_export.create`) | Low | Everything in it was saved to one file. |
| `ATLAS-8028` | Case handed over (`case_handoff.sent`) | Medium | Another team or system got the case. |
| `ATLAS-8029` | Handing over of a case taken back (`case_handoff.withdraw`) | Low | The other side was told. |
| `ATLAS-8030` | Case tied to a ticket (`case_ticket.bound`) | Info | Changes are carried to the ticket system. |
| `ATLAS-8031` | Response in a case requested (`case_response.create`) | Medium | It waits for its review. |
| `ATLAS-8032` | Response in a case reviewed (`case_response.review`) | Medium | It runs, or it does not. |
| `ATLAS-8033` | Person informed about a case (`case_stakeholder.create`) | Info | The person gets the updates of this case. |
| `ATLAS-8034` | Person no longer informed about a case (`case_stakeholder.remove`) | Info | The person gets no more updates of this case. |
| `ATLAS-8035` | Open work on Detection Rules counted (`detection_rule.debt.reconciled`) | Info | The list of rules that need care is up to date. |
| `ATLAS-8036` | Open work on a Detection Rule assigned (`detection_rule.debt.assigned`) | Info | The person named in the record takes care of it. |
| `ATLAS-8037` | Open work on a Detection Rule waived (`detection_rule.debt.waived`) | Low | Somebody decided that it stays as it is. |
| `ATLAS-8038` | Open work on a Detection Rule reopened (`detection_rule.debt.reopened`) | Info | It needs somebody again. |
| `ATLAS-8039` | Open work on a Detection Rule tied to a change (`detection_rule.debt.remediation_linked`) | Info | The change is expected to settle it. |
| `ATLAS-8040` | Hunt added (`hunt.create`) | Info | Its question and its first steps are written down. |
| `ATLAS-8041` | Hunt changed (`hunt.update`) | Info | Its question or plan is different. |
| `ATLAS-8042` | Hunt started (`hunt.start`) | Info | Somebody is searching. |
| `ATLAS-8043` | Hunt finished (`hunt.conclude`) | Low | The record holds what was found. |
| `ATLAS-8044` | Entry added to a hunt (`hunt.add_entry`) | Info | It is part of the record of the hunt. |
| `ATLAS-8045` | Search added to a hunt (`hunt.add_query`) | Info | Everybody in the hunt can run it. |
| `ATLAS-8046` | Search removed from a hunt (`hunt.remove_query`) | Info | Its results in the record stay. |
| `ATLAS-8047` | Event kept in a hunt (`hunt.add_pin`) | Info | It stays in the hunt, also after the Index deleted it. |
| `ATLAS-8048` | Event taken out of a hunt (`hunt.remove_pin`) | Info | The event itself is not touched. |
| `ATLAS-8049` | Hunt followed a value (`hunt.pivot`) | Info | The next search looks for the value in the record. |
| `ATLAS-8050` | Step added to a hunt (`hunt.create_step`) | Info | It belongs to the plan. |
| `ATLAS-8051` | Step of a hunt changed (`hunt.update_step`) | Info | The plan is different. |
| `ATLAS-8052` | Result of a hunt step written down (`hunt.record_step_result`) | Info | The record holds it. |
| `ATLAS-8053` | Step removed from a hunt (`hunt.remove_step`) | Info | The plan is shorter. |
| `ATLAS-8054` | Finding added to a hunt (`hunt.create_finding`) | Low | Something was found that matters. |
| `ATLAS-8055` | Finding of a hunt changed (`hunt.update_finding`) | Low | Its text or weight is different. |
| `ATLAS-8056` | Finding removed from a hunt (`hunt.remove_finding`) | Low | It turned out not to matter. |
| `ATLAS-8057` | Finding of a hunt turned into a case (`hunt.link_finding_case`) | Low | It is handled in the case named in the record. |
| `ATLAS-8058` | Finding of a hunt tied to a Detection Rule (`hunt.link_finding_detection`) | Info | The rule finds it from now on. |
| `ATLAS-8059` | Detection Rule proposed by a hunt (`hunt.propose_detection`) | Info | Somebody decides whether it is used. |
| `ATLAS-8060` | People of a hunt changed (`hunt.set_collaborators`) | Info | Other people can work on it. |
| `ATLAS-8061` | Comment added to a hunt (`hunt.add_comment`) | Info | Everybody in the hunt can read it. |
| `ATLAS-8062` | Comment removed from a hunt (`hunt.remove_comment`) | Info | It is not shown any more. |
| `ATLAS-8063` | Change of a hunt given up (`hunt.command_abandoned`) | Info | The hunt is as it was. |
| `ATLAS-8064` | Risk points added by hand (`risk.contribution_added`) | Low | The risk of the person or device is higher. |
| `ATLAS-8065` | Risk points taken away (`risk.contribution_withdrawn`) | Low | The risk of the person or device is lower. |
| `ATLAS-8066` | Risk points reviewed (`risk.contribution_reviewed`) | Info | Somebody agreed or corrected them. |
| `ATLAS-8067` | Risk acknowledged (`risk.notable_acknowledged`) | Info | Somebody looks at this person or device. |
| `ATLAS-8068` | Risk closed (`risk.notable_closed`) | Info | Somebody decided what it was. |
| `ATLAS-8069` | Required data checked (`readiness.assessment.recorded`) | Info | The record holds what is there and what is missing. |

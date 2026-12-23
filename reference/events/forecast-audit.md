---
description: "Look up a code of Forecast: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
---

# Forecast audit trail

Every record of Forecast about what people did, changed or were refused, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

What happened without a person is on [its own page](forecast.md).

## Start, stop and update

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `FORECAST-1001` | Move of the evidence records started (`forecast.ledger_migration.start`) | Medium | Old records are brought to the new form. |

## Data

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `FORECAST-3003` | Indicator added (`forecast.indicator.create`) | Info | The value is known as described and can be matched. |
| `FORECAST-3004` | Indicator changed (`forecast.indicator.update`) | Info | Its confidence, lifetime or description is different. |
| `FORECAST-3005` | Indicator revoked (`forecast.indicator.revoke`) | Low | It is not valid any more and raises no matches. |
| `FORECAST-3006` | Indicator valid again (`forecast.indicator.unrevoke`) | Low | It can be matched again. |
| `FORECAST-3007` | Indicator removed (`forecast.indicator.delete`) | Low | It is gone, with its history. |
| `FORECAST-3008` | Indicators imported (`forecast_indicator.import`) | Info | The record holds how many were taken. |
| `FORECAST-3009` | Facts about an indicator requested (`forecast_indicator.enrich`) | Info | Other sources are asked what they know about it. |
| `FORECAST-3010` | Intelligence object added (`forecast.object.create`) | Info | It can be linked and used in reports. |
| `FORECAST-3011` | Intelligence object changed (`forecast.object.update`) | Info | The earlier version stays readable. |
| `FORECAST-3012` | Intelligence object published (`forecast.object.publish`) | Low | Everybody with the clearance can read it. |
| `FORECAST-3013` | Intelligence object revoked (`forecast.object.revoke`) | Low | It is marked as not valid everywhere. |
| `FORECAST-3014` | Intelligence object valid again (`forecast.object.unrevoke`) | Low | It can be used again. |
| `FORECAST-3015` | Intelligence object removed (`forecast.object.delete`) | Low | Links to it are gone. |
| `FORECAST-3016` | Link between two intelligence objects added (`forecast.relationship.create`) | Info | The graph shows it. |
| `FORECAST-3017` | Link between two intelligence objects removed (`forecast.relationship.delete`) | Info | The graph does not show it any more. |
| `FORECAST-3018` | Intelligence written by hand (`forecast.intelligence.manual.create`) | Info | A person added it, not a source. |
| `FORECAST-3019` | Intelligence changed (`forecast.intelligence.edit`) | Info | The earlier version stays readable. |
| `FORECAST-3020` | Statement about intelligence added (`forecast.intelligence.assert`) | Info | The record names who says it and how sure they are. |
| `FORECAST-3021` | Intelligence linked (`forecast.intelligence.relate`) | Info | The graph shows the link. |
| `FORECAST-3022` | Intelligence revoked (`forecast.intelligence.revoke`) | Low | It is marked as not valid everywhere. |
| `FORECAST-3023` | Intelligence valid again (`forecast.intelligence.reinstate`) | Low | It can be used again. |
| `FORECAST-3024` | Held record released (`forecast.source_record.release`) | Low | It is used like any other record of the source. |
| `FORECAST-3025` | Held record rejected (`forecast.source_record.reject`) | Low | It is not used. |
| `FORECAST-3026` | Reference data loaded (`forecast.reference_data.load`) | Info | Known lists, for example ATT&CK, are up to date. |
| `FORECAST-3027` | File added to an investigation (`forecast.investigation.attachment.upload`) | Low | It is checked before anybody can open it. |
| `FORECAST-3028` | File of an investigation reviewed (`forecast.investigation.attachment.review`) | Low | It can be opened, or it stays locked. |
| `FORECAST-3029` | File of an investigation downloaded (`forecast.investigation.attachment.download`) | Low | The record names the person and the file. |
| `FORECAST-3030` | File removed from an investigation (`forecast.investigation.attachment.remove`) | Low | It cannot be opened any more. |
| `FORECAST-3031` | Intelligence protected from deletion (`forecast.retention.legal_hold.create`) | Medium | It is kept until the protection ends. |
| `FORECAST-3032` | Protection of intelligence ended (`forecast.retention.legal_hold.release`) | Medium | It is deleted when its time is over. |

## Settings and policies

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `FORECAST-5002` | Intelligence watched (`forecast.intelligence.watch`) | Info | The person is told when something about it changes. |
| `FORECAST-5003` | Intelligence no longer watched (`forecast.intelligence.unwatch`) | Info | The person is not told about changes any more. |
| `FORECAST-5004` | Value watched (`threat_intel.watch`) | Info | The person is told when something about it changes. |
| `FORECAST-5005` | Source added (`forecast.source.draft.create`) | Low | It collects nothing until it is activated. |
| `FORECAST-5006` | Source changed (`forecast.source.draft.save`) | Low | The change is used once it is activated. |
| `FORECAST-5007` | Source copied (`forecast.source.draft.clone`) | Info | The copy collects nothing until it is activated. |
| `FORECAST-5008` | Settings of a source checked (`forecast.source.validate`) | Info | The record holds what is wrong with them. |
| `FORECAST-5009` | Sample of a source fetched (`forecast.source.sample.fetch`) | Info | The sample was not stored as intelligence. |
| `FORECAST-5010` | Source marked as ready (`forecast.source.lifecycle.mark_ready`) | Info | It waits for its activation. |
| `FORECAST-5011` | Activation of a source requested (`forecast.source.lifecycle.request_activation`) | Info | Somebody else has to agree. |
| `FORECAST-5012` | Source activated (`forecast.source.lifecycle.activate`) | Low | It collects on its schedule. |
| `FORECAST-5013` | Source paused (`forecast.source.lifecycle.pause`) | Low | It collects nothing until it goes on. |
| `FORECAST-5014` | Source goes on (`forecast.source.lifecycle.resume`) | Low | It collects on its schedule again. |
| `FORECAST-5015` | Source put under quarantine (`forecast.source.lifecycle.quarantine`) | Medium | Its records are held until somebody looked at them. |
| `FORECAST-5016` | Source taken out of quarantine (`forecast.source.lifecycle.restore`) | Low | Its records are used again. |
| `FORECAST-5017` | Source retired (`forecast.source.lifecycle.retire`) | Low | It collects nothing any more. What it brought stays. |
| `FORECAST-5018` | Sources imported (`forecast.source.import.accept`) | Low | They collect nothing until they are activated. |
| `FORECAST-5019` | Import of sources looked at (`forecast.source.import.preview`) | Info | Nothing was changed. |
| `FORECAST-5020` | Intelligence of a source withdrawn (`forecast.source.withdraw`) | Medium | Everything that came only from it is not valid any more. |
| `FORECAST-5021` | Simple source added (`forecast.source.legacy.create`) | Low | It collects on its schedule. |
| `FORECAST-5022` | Simple source changed (`forecast.source.legacy.edit`) | Low | The next fetch uses the new settings. |
| `FORECAST-5023` | Simple source removed (`forecast.source.legacy.delete`) | Low | It collects nothing any more. |
| `FORECAST-5024` | Enrichment service added (`forecast_enricher.create`) | Low | It can be asked about values. |
| `FORECAST-5025` | Enrichment service changed (`forecast_enricher.update`) | Low | The next question uses the new settings. |
| `FORECAST-5026` | Enrichment service removed (`forecast_enricher.delete`) | Low | It is not asked any more. |
| `FORECAST-5027` | List of harmless values added (`forecast_warninglist.create`) | Low | Values on it raise no alerts. |
| `FORECAST-5028` | List of harmless values changed (`forecast_warninglist.update`) | Low | Values on it raise no alerts. |
| `FORECAST-5029` | List of harmless values removed (`forecast_warninglist.delete`) | Low | Its values are treated like all others. |
| `FORECAST-5030` | Automation rule added (`forecast_automation_rule.create`) | Low | It does nothing until it is switched on. |
| `FORECAST-5031` | Automation rule changed (`forecast_automation_rule.update`) | Low | New intelligence follows the new rule. |
| `FORECAST-5032` | Automation rule removed (`forecast_automation_rule.delete`) | Low | It does nothing any more. |
| `FORECAST-5033` | Event policy changed (`forecast.event_policy.draft`) | Info | It is not used until it is approved. |
| `FORECAST-5034` | Event policy tried (`forecast.event_policy.simulate`) | Info | Nothing was changed. |
| `FORECAST-5035` | Event policy sent to review (`forecast.event_policy.submit`) | Info | Somebody else has to agree. |
| `FORECAST-5036` | Event policy in use (`forecast.event_policy.activate`) | Low | New events follow it. |
| `FORECAST-5037` | Event policy approved (`forecast.event_policy.approved`) | Low | New events follow it. |
| `FORECAST-5038` | Event policy declined (`forecast.event_policy.declined`) | Low | It is not used. |
| `FORECAST-5039` | Event policy switched off (`forecast.event_policy.disable`) | Low | New events do not follow it any more. |
| `FORECAST-5040` | Community added (`forecast.community.create`) | Low | Intelligence can be shared with it. |
| `FORECAST-5041` | Community changed (`forecast.community.update`) | Low | Its name or rules are different. |
| `FORECAST-5042` | Community removed (`forecast.community.delete`) | Low | Nothing is shared with it any more. |
| `FORECAST-5043` | Destination added (`forecast_destination.create`) | Low | Intelligence can be sent to it. |
| `FORECAST-5044` | Destination changed (`forecast_destination.update`) | Low | The next delivery uses the new settings. |
| `FORECAST-5045` | Destination in use (`forecast.destination.activate`) | Low | Intelligence is sent to it. |
| `FORECAST-5046` | Destination paused (`forecast.destination.pause`) | Low | Nothing is sent to it for now. |
| `FORECAST-5047` | Destination goes on (`forecast.destination.resume`) | Low | Intelligence is sent to it again. |
| `FORECAST-5048` | Destination retired (`forecast.destination.retire`) | Low | Nothing is sent to it any more. |
| `FORECAST-5049` | Destination checked (`forecast.destination.test`) | Info | It was reached, or the record names why not. |
| `FORECAST-5050` | Settings of Forecast changed (`forecast_settings.update`) | Medium | They apply at once. |
| `FORECAST-5051` | Settings of Forecast exported (`forecast.settings.export`) | Info | They were saved to a file without passwords. |
| `FORECAST-5052` | Forecast stopped in an emergency (`forecast.settings.emergency_disable`) | High | Nothing is collected or shared until it is started again. |
| `FORECAST-5053` | Forecast started again after an emergency (`forecast.settings.emergency_recover`) | Medium | Collecting and sharing go on. |

## Access and security

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `FORECAST-6005` | Intelligence object shared (`forecast.object.grant`) | Low | The named people can read it. |
| `FORECAST-6006` | Sharing of an intelligence object ended (`forecast.object.grant.remove`) | Low | The named people cannot read it any more. |
| `FORECAST-6007` | Member added to a community (`forecast.community.member_add`) | Low | The member gets what is shared with it. |
| `FORECAST-6008` | Member removed from a community (`forecast.community.member_remove`) | Low | The member gets nothing any more. |
| `FORECAST-6009` | Mail address of a reader changed (`forecast.audience.email_destination`) | Low | Reports go to the new address. |
| `FORECAST-6010` | Consent to mails changed (`forecast.audience.email_consent`) | Info | The person gets mails, or not any more. |
| `FORECAST-6011` | Version for other readers made (`forecast.release_derivative.create`) | Low | Values they may not see are left out. |
| `FORECAST-6012` | Exception for a release requested (`forecast.release_exception.request`) | Medium | Somebody wants to share more than the rules allow. |
| `FORECAST-6013` | Exception for a release decided (`forecast.release_exception.decide`) | Medium | It may be shared, or it may not. |

## Work

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `FORECAST-7016` | Intelligence published (`forecast.intelligence.publish`) | Medium | It goes to the people and systems named in the record. |
| `FORECAST-7017` | Intelligence exported (`forecast.intelligence.export`) | Low | It left the platform as a file. |
| `FORECAST-7018` | Indicators published (`threat_intel.publish`) | Medium | They go to the systems named in the record. |
| `FORECAST-7019` | Indicator used for detection (`threat_intel.promote`) | Medium | Atlas looks for it in new events. |
| `FORECAST-7020` | State of a handover read again (`threat_intel.handoff.refresh`) | Info | The record holds what the other technology did with it. |
| `FORECAST-7021` | ATT&CK layer exported (`forecast.attack.navigator_export`) | Info | It was saved to a file. |
| `FORECAST-7022` | Facts about a value proposed (`forecast.enrichment.proposed`) | Info | A person decides whether they are taken over. |
| `FORECAST-7023` | Source fetched by hand (`forecast.source.run.start`) | Info | It ran outside its schedule. |
| `FORECAST-7024` | Run of a source changed (`forecast.source.run.command`) | Low | It was cancelled or tried again. The record names which. |
| `FORECAST-7025` | Work assigned (`forecast.queue.assign`) | Info | The person named in the record does it. |
| `FORECAST-7026` | Work put off (`forecast.queue.defer`) | Info | It comes back on the day in the record. |
| `FORECAST-7027` | Work taken up again (`forecast.queue.resume`) | Info | It is shown among the open ones. |
| `FORECAST-7028` | Facts about values requested (`forecast.job.enrichment.create`) | Info | Other sources are asked what they know. |
| `FORECAST-7029` | Change of many records requested (`forecast.job.bulk.create`) | Info | It runs in the background. |
| `FORECAST-7030` | Export of intelligence requested (`forecast.job.export.create`) | Low | It is being saved to a file. |
| `FORECAST-7031` | Export of intelligence downloaded (`forecast.export.download`) | Medium | The intelligence left the platform with this person. |
| `FORECAST-7032` | Background job cancelled (`forecast.job.cancel`) | Low | What it already did stays. |
| `FORECAST-7033` | Background job tried again (`forecast.job.retry`) | Info | It starts where it stopped. |
| `FORECAST-7034` | Report started (`forecast.report.draft.create`) | Info | Nobody else can read it yet. |
| `FORECAST-7035` | Report changed (`forecast.report.draft.save`) | Info | The draft is saved. |
| `FORECAST-7036` | Section of a report saved (`forecast.report.section.save`) | Info | The draft is saved. |
| `FORECAST-7037` | Judgment in a report saved (`forecast.report.judgment.save`) | Info | The record holds how sure the writer is. |
| `FORECAST-7038` | Judgment in a report withdrawn (`forecast.report.judgment.retire`) | Info | It is not part of the report any more. |
| `FORECAST-7039` | Source added to a report (`forecast.report.citation.add`) | Info | The report names where it knows this from. |
| `FORECAST-7040` | Source removed from a report (`forecast.report.citation.remove`) | Info | The report does not name it any more. |
| `FORECAST-7041` | Sources of a report checked (`forecast.report.citations.validate`) | Info | The record holds which ones are missing or not allowed. |
| `FORECAST-7042` | Evidence added to a report (`forecast.report.evidence_block.added`) | Info | It is shown in the report. |
| `FORECAST-7043` | Evidence removed from a report (`forecast.report.evidence_block.retired`) | Info | It is not shown in the report any more. |
| `FORECAST-7044` | Change of a report proposed (`forecast.report.edit.propose`) | Info | The writer decides about it. |
| `FORECAST-7045` | Proposed change of a report decided (`forecast.report.edit.decide`) | Info | It is in the report, or it is not. |
| `FORECAST-7046` | Report sent to review (`forecast.report.review.submit`) | Info | Somebody else reads it. |
| `FORECAST-7047` | Reader for a report chosen (`forecast.report.review.assign`) | Info | The person named in the record reviews it. |
| `FORECAST-7048` | Report reviewed (`forecast.report.review.decide`) | Low | The reviewer agreed or asked for changes. |
| `FORECAST-7049` | Comment on a report added (`forecast.report.review.comment.add`) | Info | The writer answers it. |
| `FORECAST-7050` | Comment on a report settled (`forecast.report.review.comment.resolve`) | Info | It is not shown among the open ones. |
| `FORECAST-7051` | Report approved or rejected (`forecast.report.approval.decide`) | Low | It can be published, or it goes back to the writer. |
| `FORECAST-7052` | Readers of a report looked at (`forecast.report.audience.preview`) | Info | Nothing has been sent. |
| `FORECAST-7053` | Report sealed (`forecast.report.package.seal`) | Low | Its content cannot be changed any more. |
| `FORECAST-7054` | Publishing of a report planned (`forecast.report.schedule`) | Low | It goes out at the time in the record. |
| `FORECAST-7055` | Planned publishing of a report cancelled (`forecast.report.cancel_schedule`) | Low | It does not go out. |
| `FORECAST-7056` | Report published (`forecast.report.publish`) | Medium | It goes to the readers named in the record. |
| `FORECAST-7057` | Report replaced by a newer one (`forecast.report.supersede`) | Low | Readers are led to the newer one. |
| `FORECAST-7058` | Report withdrawn (`forecast.report.withdraw`) | Medium | Readers are told not to use it any more. |
| `FORECAST-7059` | Report archived (`forecast.report.archive`) | Info | It is kept and no longer shown among the others. |
| `FORECAST-7060` | New edition of a report looked at (`forecast.report.update.preview`) | Info | Nothing has been sent. |
| `FORECAST-7061` | Report marked as unchanged (`forecast.report.no_material_change`) | Info | The last edition still counts. |
| `FORECAST-7062` | File of a report made (`forecast.report.render`) | Info | It can be downloaded. |
| `FORECAST-7063` | Report downloaded (`forecast.report.download`) | Low | The record names the person. |
| `FORECAST-7064` | Collection task added (`forecast.collection_task.create`) | Info | Sources or people look for what is missing. |
| `FORECAST-7065` | Collection task changed (`forecast.collection_task.draft.save`) | Info | The draft is saved. |
| `FORECAST-7066` | Collection task given again (`forecast.collection_task.retask`) | Info | Another source or person looks for it. |
| `FORECAST-7067` | Source added to a collection task (`forecast.collection_task.source.add`) | Info | It is asked too. |
| `FORECAST-7068` | Source of a collection task asked (`forecast.collection_task.source.task`) | Info | It looks for what is missing. |
| `FORECAST-7069` | Source of a collection task declined (`forecast.collection_task.source.decline`) | Info | It does not look for it. |
| `FORECAST-7070` | Source of a collection task not available (`forecast.collection_task.source.unavailable`) | Low | Another one is needed. |
| `FORECAST-7071` | Source of a collection task available again (`forecast.collection_task.source.restore`) | Info | It can be asked. |
| `FORECAST-7072` | Collection task approved (`forecast.collection_task.approve`) | Low | It may start. |
| `FORECAST-7073` | Collection task waits for its turn (`forecast.collection_task.queue`) | Info | It starts as soon as it can. |
| `FORECAST-7074` | Collection task started (`forecast.collection_task.start`) | Info | Sources or people are looking. |
| `FORECAST-7075` | Collection task blocked (`forecast.collection_task.block`) | Medium | The record holds what is missing. |
| `FORECAST-7076` | Collection task goes on (`forecast.collection_task.resume`) | Info | Sources or people are looking again. |
| `FORECAST-7077` | Collection task finished (`forecast.collection_task.satisfy`) | Info | What was missing is found. |
| `FORECAST-7078` | Collection task cancelled (`forecast.collection_task.cancel`) | Low | Nobody looks for it any more. |
| `FORECAST-7079` | Collection task reopened (`forecast.collection_task.reopen`) | Info | What was found was not enough. |
| `FORECAST-7080` | Collection by hand finished (`forecast.collection_execution.complete`) | Info | The record holds what was found. |
| `FORECAST-7081` | Collection by hand failed (`forecast.collection_execution.fail`) | Low | Nothing was found. |
| `FORECAST-7082` | Collection by hand cancelled (`forecast.collection_execution.cancel`) | Low | Nobody looks for it any more. |
| `FORECAST-7083` | Request for information acknowledged (`forecast.rfi.acknowledge`) | Info | Somebody looks at it. |
| `FORECAST-7084` | Question about a request for information asked (`forecast.rfi.clarification`) | Info | The person who asked has to answer. |
| `FORECAST-7085` | Time for a request for information estimated (`forecast.rfi.estimate`) | Info | The record holds the day. |
| `FORECAST-7086` | Request for information answered (`forecast.rfi.reply`) | Info | The answer waits for its release. |
| `FORECAST-7087` | Answer to a request for information released (`forecast.rfi.release`) | Low | The person who asked can read it. |
| `FORECAST-7088` | Approval for publishing requested (`forecast.publication.approval.request`) | Low | It is not published until somebody agrees. |
| `FORECAST-7089` | Approval for publishing decided (`forecast.publication.approval.decide`) | Low | It is published, or it is not. |
| `FORECAST-7090` | Publication withdrawn (`forecast.publication.withdraw`) | Medium | The receivers are told not to use it any more. |
| `FORECAST-7091` | Delivery confirmed (`forecast.delivery.acknowledge`) | Info | The receiver has it. |
| `FORECAST-7092` | Confirmation of a delivery requested (`forecast.delivery.request_acknowledgement`) | Info | The receiver is asked whether it arrived. |
| `FORECAST-7093` | Receiver answered a delivery (`forecast.delivery.recipient_response`) | Info | The record holds the answer. |
| `FORECAST-7094` | Delivery tried again (`forecast.delivery.retry`) | Info | The first try did not arrive. |
| `FORECAST-7095` | Delivery cancelled (`forecast.delivery.cancel`) | Low | The receiver does not get it. |
| `FORECAST-7096` | Request of another organization answered (`forecast.exchange.request.answer`) | Low | The record names what they got. |
| `FORECAST-7097` | Package for sharing added (`forecast.dissemination_package.create`) | Info | Nothing is shared until it is approved. |
| `FORECAST-7098` | Package for sharing changed (`forecast.dissemination_package.save`) | Info | The draft is saved. |
| `FORECAST-7099` | Intelligence added to a package (`forecast.dissemination_package.items.add`) | Info | It is shared with the package. |
| `FORECAST-7100` | Intelligence removed from a package (`forecast.dissemination_package.items.remove`) | Info | It is not shared with the package. |
| `FORECAST-7101` | Package for sharing sent to review (`forecast.dissemination_package.submit`) | Info | Somebody else has to agree. |
| `FORECAST-7102` | Package for sharing reviewed (`forecast.dissemination_package.decide`) | Low | It may be shared, or it goes back. |
| `FORECAST-7103` | Package shared (`forecast.dissemination_package.run`) | Medium | It goes to the receivers named in the record. |
| `FORECAST-7104` | Shared package withdrawn (`forecast.dissemination_package.withdraw`) | Medium | The receivers are told not to use it any more. |
| `FORECAST-7105` | Package for sharing archived (`forecast.dissemination_package.archive`) | Info | It is kept and no longer shown among the others. |
| `FORECAST-7106` | Sharing of a package planned (`forecast.package.schedule`) | Low | It goes out at the time in the record. |
| `FORECAST-7107` | Planned sharing of a package cancelled (`forecast.package.schedule.cancel`) | Low | It does not go out. |
| `FORECAST-7108` | Subscription added (`forecast.dissemination_subscription.create`) | Low | The receiver gets new intelligence of this kind. |
| `FORECAST-7109` | Subscription paused (`forecast.dissemination_subscription.pause`) | Low | The receiver gets nothing for now. |
| `FORECAST-7110` | Subscription goes on (`forecast.dissemination_subscription.resume`) | Low | The receiver gets new intelligence again. |
| `FORECAST-7111` | Subscription renewed (`forecast.dissemination_subscription.renew`) | Low | It lasts until the day in the record. |
| `FORECAST-7112` | Detection Rule proposed from intelligence (`forecast.detection_candidate.generate`) | Info | Somebody decides whether Atlas uses it. |
| `FORECAST-7113` | Proposed Detection Rule checked again (`forecast.detection_candidate.recheck`) | Info | The record holds whether it still fits. |

## Findings and decisions

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `FORECAST-8001` | Verdict about intelligence given (`forecast.intelligence.set_verdict`) | Low | The record holds whether it is harmful. |
| `FORECAST-8002` | Sighting added (`forecast.intelligence.record_sighting`) | Info | The value was seen. The record names where and when. |
| `FORECAST-8003` | Use of a handover judged (`threat_intel.handoff.assess`) | Info | Somebody decided whether it helped. |
| `FORECAST-8004` | Attribution judged (`forecast.attribution.judgment.created`) | Low | The record names who is behind it and how sure the person is. |
| `FORECAST-8005` | Remedy for a vulnerability proposed (`forecast.vulnerability.remediation.proposed`) | Info | Somebody else reviews it. |
| `FORECAST-8006` | Remedy for a vulnerability reviewed (`forecast.vulnerability.remediation.reviewed`) | Low | It is used, or it is not. |
| `FORECAST-8007` | Evidence checked (`forecast.evidence.verify`) | Info | The record holds whether it is as it was received. |
| `FORECAST-8008` | Origin of intelligence checked (`forecast.lineage.verify`) | Info | The record holds whether the chain is complete. |
| `FORECAST-8009` | Conflict between sources settled (`forecast.conflict.resolve`) | Low | The record holds which statement counts. |
| `FORECAST-8010` | Same or different decided (`forecast.identity.resolve`) | Low | The record holds whether two names mean the same thing. |
| `FORECAST-8011` | Two identities merged (`forecast.identity.merge`) | Low | They turned out to be the same. |
| `FORECAST-8012` | Identity split (`forecast.identity.split`) | Low | It turned out to be two. |
| `FORECAST-8013` | Decision about an identity taken back (`forecast.identity.revert`) | Low | It is as it was before. |
| `FORECAST-8014` | Score set by hand (`forecast.signal.override`) | Low | The counted score is not used until this is taken back. |
| `FORECAST-8015` | Score counted again (`forecast.signal.clear_override`) | Info | The score set by hand is gone. |
| `FORECAST-8016` | Trouble of a source handled (`forecast.source.incident.command`) | Info | It was acknowledged, settled or opened again. The record names which. |
| `FORECAST-8017` | Source questioned (`forecast.source.challenge.create`) | Low | Somebody doubts what it says. |
| `FORECAST-8018` | Doubt about a source reviewed (`forecast.source.challenge.review`) | Low | The record holds the decision. |
| `FORECAST-8019` | Doubt about a source checked (`forecast.source.challenge.verify`) | Info | The record holds what was found. |
| `FORECAST-8020` | Proposal of an automation rule accepted (`automation.proposal.accept`) | Low | It was carried out. |
| `FORECAST-8021` | Proposal of an automation rule rejected (`automation.proposal.reject`) | Info | Nothing was changed. |
| `FORECAST-8022` | Handover by an event policy reviewed (`forecast.event_policy.handoff_review`) | Info | Somebody looked at what the policy did. |
| `FORECAST-8023` | Investigation added (`forecast.investigation.draft.create`) | Info | Its question is written down. |
| `FORECAST-8024` | Investigation changed (`forecast.investigation.draft.save`) | Info | Its question or plan is different. |
| `FORECAST-8025` | Investigation removed (`forecast.investigation.draft.delete`) | Low | It was still a draft. |
| `FORECAST-8026` | Investigation copied (`forecast.investigation.structure.duplicate`) | Info | The copy has the same structure and no evidence. |
| `FORECAST-8027` | Investigation started (`forecast.investigation.lifecycle.activate`) | Info | Somebody works on it. |
| `FORECAST-8028` | Investigation paused (`forecast.investigation.lifecycle.pause`) | Info | Nobody works on it for now. |
| `FORECAST-8029` | Investigation goes on (`forecast.investigation.lifecycle.resume`) | Info | Somebody works on it again. |
| `FORECAST-8030` | Investigation concluded (`forecast.investigation.lifecycle.conclude`) | Low | The record holds the result. |
| `FORECAST-8031` | Investigation reopened (`forecast.investigation.lifecycle.reopen`) | Low | It needs somebody again. |
| `FORECAST-8032` | Investigation archived (`forecast.investigation.lifecycle.archive`) | Info | It is kept and no longer shown among the open ones. |
| `FORECAST-8033` | Section of an investigation saved (`forecast.investigation.section.save`) | Info | Everybody in it sees the new text. |
| `FORECAST-8034` | Person added to an investigation (`forecast.investigation.collaborator.upsert`) | Info | The person can work on it. |
| `FORECAST-8035` | Person removed from an investigation (`forecast.investigation.collaborator.remove`) | Info | The person cannot open it any more. |
| `FORECAST-8036` | Hypothesis added (`forecast.investigation.hypothesis.create`) | Info | The evidence is weighed for and against it. |
| `FORECAST-8037` | Hypothesis changed (`forecast.investigation.hypothesis.update`) | Info | Its text or standing is different. |
| `FORECAST-8038` | Evidence weighed for a hypothesis (`forecast.investigation.hypothesis.evidence.save`) | Info | The record holds whether it speaks for it. |
| `FORECAST-8039` | Evidence added to an investigation (`forecast.investigation.evidence.add`) | Info | It can be cited in the result. |
| `FORECAST-8040` | Evidence no longer used in an investigation (`forecast.investigation.evidence.retire`) | Info | It stays readable. |
| `FORECAST-8041` | Finding added to an investigation (`forecast.investigation.finding.create`) | Info | It waits for its review. |
| `FORECAST-8042` | Finding of an investigation changed (`forecast.investigation.finding.update`) | Info | Its text or confidence is different. |
| `FORECAST-8043` | Finding of an investigation reviewed (`forecast.investigation.finding.review`) | Low | Somebody else agreed or asked for changes. |
| `FORECAST-8044` | Task added to an investigation (`forecast.investigation.task.create`) | Info | The record names who does it. |
| `FORECAST-8045` | Task of an investigation in another state (`forecast.investigation.task.transition`) | Info | The record holds the new state. |
| `FORECAST-8046` | Comment added to an investigation (`forecast.investigation.comment.create`) | Info | Everybody in it can read it. |
| `FORECAST-8047` | Comment in an investigation settled (`forecast.investigation.comment.resolve`) | Info | It is not shown among the open ones. |
| `FORECAST-8048` | Mention acknowledged (`forecast.investigation.mention.acknowledge`) | Info | The person saw that somebody named them. |
| `FORECAST-8049` | Picture of the graph kept (`forecast.investigation.graph_snapshot.create`) | Info | It shows the links as they are now. |
| `FORECAST-8050` | Event added to the timeline (`forecast.investigation.timeline_event.create`) | Info | The investigation shows it in its place. |
| `FORECAST-8051` | Method of an investigation saved (`forecast.investigation.method.save`) | Info | The record names the method. |
| `FORECAST-8052` | Investigation turned into a report (`forecast.investigation.report.convert`) | Low | The report starts with its findings. |
| `FORECAST-8053` | Assumption added (`investigation.assumption.create`) | Info | It is written down so it can be checked. |
| `FORECAST-8054` | Assumption changed (`investigation.assumption.update`) | Info | Its text or standing is different. |
| `FORECAST-8055` | Evidence rated against the hypotheses (`investigation.ach.rate`) | Info | The comparison of the hypotheses is up to date. |
| `FORECAST-8056` | Missing knowledge written down (`investigation.collection_gap.create`) | Info | Somebody has to find it out. |
| `FORECAST-8057` | Missing knowledge settled (`investigation.collection_gap.close`) | Info | It was found, or it is not needed any more. |
| `FORECAST-8058` | Investigation exported (`investigation.snapshot.export`) | Low | It left the platform as a file. |
| `FORECAST-8059` | Intelligence requirement added (`forecast.requirement.create_draft`) | Info | It says what somebody needs to know. |
| `FORECAST-8060` | Intelligence requirement changed (`forecast.requirement.save_draft`) | Info | The draft is saved. |
| `FORECAST-8061` | Intelligence requirement copied (`forecast.requirement.duplicate_draft`) | Info | The copy is a draft. |
| `FORECAST-8062` | Intelligence requirement in work (`forecast.requirement.activate`) | Low | Sources and people work on it. |
| `FORECAST-8063` | Intelligence requirement paused (`forecast.requirement.pause`) | Info | Nobody works on it for now. |
| `FORECAST-8064` | Intelligence requirement goes on (`forecast.requirement.resume`) | Info | It is worked on again. |
| `FORECAST-8065` | Intelligence requirement answered (`forecast.requirement.satisfy`) | Low | The record holds the answer. |
| `FORECAST-8066` | Intelligence requirement reopened (`forecast.requirement.reopen`) | Low | The answer was not enough. |
| `FORECAST-8067` | Intelligence requirement retired (`forecast.requirement.retire`) | Info | Nobody needs it any more. |
| `FORECAST-8068` | Intelligence for a requirement searched (`forecast.requirement.match_run`) | Info | The record holds how much was found. |
| `FORECAST-8069` | Found intelligence accepted for a requirement (`forecast.requirement.match.accept`) | Info | It counts as part of the answer. |
| `FORECAST-8070` | Found intelligence rejected for a requirement (`forecast.requirement.match.reject`) | Info | It does not fit the question. |
| `FORECAST-8071` | Answer to a requirement given (`forecast.requirement.answer_submit`) | Info | Somebody else reviews it. |
| `FORECAST-8072` | Answer to a requirement reviewed (`forecast.requirement.answer_review`) | Low | It counts, or it goes back. |
| `FORECAST-8073` | Feedback to an answer given (`forecast.requirement.feedback_record`) | Info | The record holds whether it helped. |
| `FORECAST-8074` | Feedback to an answer requested (`forecast.requirement.feedback.request`) | Info | The reader is asked whether it helped. |
| `FORECAST-8075` | Feedback to an answer not needed (`forecast.requirement.feedback.waive`) | Info | Nobody is asked. |
| `FORECAST-8076` | Evidence tied to a requirement (`forecast.requirement.evidence.link`) | Info | It counts as part of the answer. |
| `FORECAST-8077` | Report tied to a requirement (`forecast.requirement.deliverable.link`) | Info | The report answers it. |
| `FORECAST-8078` | Report untied from a requirement (`forecast.requirement.deliverable.unlink`) | Info | The report does not answer it any more. |
| `FORECAST-8079` | Requirement turned into an investigation (`forecast.requirement.convert.investigation`) | Info | It is answered there. |
| `FORECAST-8080` | Requirement turned into a request for information (`forecast.requirement.convert.rfi`) | Info | Somebody else is asked. |
| `FORECAST-8081` | Estimate written down (`forecast.estimate.record`) | Info | It can be compared with what really happens. |
| `FORECAST-8082` | Scenario added (`forecast.scenario.create`) | Info | It describes what could happen. |
| `FORECAST-8083` | Signpost added (`forecast.signpost.create`) | Info | When it is seen, the scenario becomes more likely. |
| `FORECAST-8084` | Signpost seen (`forecast.signpost.observe`) | Low | The scenario it belongs to becomes more likely. |
| `FORECAST-8085` | Warning acknowledged (`forecast.warning.acknowledge`) | Low | Somebody took note of it. |

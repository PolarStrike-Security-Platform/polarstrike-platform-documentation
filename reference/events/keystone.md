---
description: "Look up a code of Keystone: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
---

# Keystone events

Every record of Keystone about what happened, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

## Start, stop and update

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `KEYSTONE-1001` | This Node scans (`scanner.started`) | Info | It asks the Control Plane for work. The Node started with the scanner role. | Nothing. |

## Connection

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `KEYSTONE-2001` | A ticket could not be made or closed (`ticket.refused`) | Medium | It is tried again. The ticket system does not answer, or refuses the values. | Test the integration and check its required fields. |
| `KEYSTONE-2002` | A file that a person asked for was not sent (`scanner.file_not_sent`) | Medium | The person sees an error. The Control Plane does not answer. | Ask for the file again. |
| `KEYSTONE-2003` | Open scans could not be fetched (`scanner.no_work_list`) | Medium | The Node asks again. Other scanners can do the work. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `KEYSTONE-2004` | The networks this Node can reach are not up to date (`scanner.networks_not_reported`) | Low | Scans go to it as before. The Control Plane does not answer. | Nothing. |

## Data

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `KEYSTONE-3002` | The networks of a scanner could not be given a zone (`scanner.zone_unknown`) | Medium | Scans of these networks can go to another scanner. The database did not answer. | Open the zones and check the scanner. |
| `KEYSTONE-3003` | Old history removed (`keystone.history.removed`) | Info | Its time in the settings of Keystone is over. The record holds what went, how many and how long they are kept. | Nothing. |

## Settings and policies

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `KEYSTONE-5001` | Part of a scan was left out because of the license (`license.limit_reached`) | Medium | The record says what. The license allows no more systems. | Open the Licensing page. |
| `KEYSTONE-5002` | The plan of a report is wrong (`report.schedule_invalid`) | Medium | The report is not made. The time or the version of the format does not fit. | Correct the plan of the report. |
| `KEYSTONE-5003` | Own rules are not used because built-in rules cover them (`rules.custom_ignored`) | Medium | The built-in rules decide. Both say different things about the same thing. | Remove the own rules or change what they look for. |
| `KEYSTONE-5006` | The plan of a scan is wrong (`scan.schedule_invalid`) | High | The scan does not start. The time or the time zone does not fit. | Correct the plan of the target. |
| `KEYSTONE-5007` | The Node knows how fast it may scan (`scanner.limits_set`) | Info | The record names the limits. The Node started, or its Node Policy changed. | Nothing. |
| `KEYSTONE-5008` | Scan target added (`keystone.scan_target.create`) | Low | It is scanned on its schedule or by hand. | Nothing. |
| `KEYSTONE-5009` | Scan target changed (`keystone.scan_target.update`) | Low | The next scan uses the new settings. | Nothing. |
| `KEYSTONE-5010` | Scan target removed (`keystone.scan_target.delete`) | Low | It is not scanned any more. Its findings stay. | Nothing. |
| `KEYSTONE-5014` | Exception to a rule added (`keystone.rule.exception_create`) | Medium | The named systems are not judged by it. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `KEYSTONE-5015` | Exception to a rule ended (`keystone.rule.exception_revoke`) | Low | The named systems are judged by it again. | Nothing. |
| `KEYSTONE-5016` | New rules prepared (`keystone.rule.pack_stage`) | Low | They are checked before they are used. | Nothing. |
| `KEYSTONE-5017` | New rules tried (`keystone.rule.pack_simulate`) | Info | The record holds which findings would change. | Nothing. |
| `KEYSTONE-5018` | New rules in use (`keystone.rule.pack_activate`) | Medium | Findings are being judged again. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `KEYSTONE-5019` | Earlier rules in use again (`keystone.rule.pack_rollback`) | Medium | Findings are being judged again. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `KEYSTONE-5020` | Judging again tried once more (`keystone.rule.reevaluation_retry`) | Low | The first try did not finish. | Nothing. |
| `KEYSTONE-5021` | Rule for actions prepared (`keystone.action_policy.stage`) | Low | It is not used yet. | Nothing. |
| `KEYSTONE-5022` | Rule for actions tried (`keystone.action_policy.simulate`) | Info | The record holds what it would do. | Nothing. |
| `KEYSTONE-5023` | Rule for actions in use (`keystone.action_policy.activate`) | Medium | Findings that fit it start the named actions. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `KEYSTONE-5024` | Earlier rule for actions in use again (`keystone.action_policy.rollback`) | Medium | Findings start the actions of the earlier rule. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `KEYSTONE-5025` | Zone added (`keystone.zone.create`) | Low | Its targets are scanned by the Nodes in it. | Nothing. |
| `KEYSTONE-5026` | Zone changed (`keystone.zone.update`) | Low | Its name or range is different. | Nothing. |
| `KEYSTONE-5027` | Zone removed (`keystone.zone.delete`) | Low | Its targets belong to no zone. | Nothing. |
| `KEYSTONE-5028` | Node added to a zone (`keystone.zone.bind_node`) | Low | It scans the targets of the zone. | Nothing. |
| `KEYSTONE-5029` | Node removed from a zone (`keystone.zone.unbind_node`) | Low | It does not scan the targets of the zone any more. | Nothing. |
| `KEYSTONE-5030` | Cluster added (`keystone.cluster.register`) | Low | Its certificates and settings are scanned. | Nothing. |
| `KEYSTONE-5031` | Cluster changed (`keystone.cluster.update`) | Low | The next scan uses the new settings. | Nothing. |
| `KEYSTONE-5032` | Cluster removed (`keystone.cluster.delete`) | Low | It is not scanned any more. | Nothing. |
| `KEYSTONE-5033` | Control plane server of a cluster added or changed (`keystone.cluster.control_plane_node.upsert`) | Low | It is scanned with the cluster. | Nothing. |
| `KEYSTONE-5034` | Control plane server of a cluster removed (`keystone.cluster.control_plane_node.delete`) | Low | It is not scanned any more. | Nothing. |
| `KEYSTONE-5035` | Compliance framework added (`keystone.compliance.framework.create`) | Low | Findings are counted against it. | Nothing. |
| `KEYSTONE-5036` | Compliance framework changed (`keystone.compliance.framework.update`) | Low | Findings are counted against the new version. | Nothing. |
| `KEYSTONE-5037` | Compliance framework removed (`keystone.compliance.framework.delete`) | Low | Findings are not counted against it any more. | Nothing. |
| `KEYSTONE-5038` | Scope of an assessment prepared (`keystone.compliance.assessment_scope.stage`) | Low | It is not used yet. | Nothing. |
| `KEYSTONE-5039` | Scope of an assessment in use (`keystone.compliance.assessment_scope.activate`) | Low | Only the systems in it are counted. | Nothing. |
| `KEYSTONE-5040` | Import added (`keystone.import_source.create`) | Low | Findings of another tool can be brought in. | Nothing. |
| `KEYSTONE-5041` | Import removed (`keystone.import_source.delete`) | Low | Its findings are not updated any more. | Nothing. |
| `KEYSTONE-5042` | Settings of Keystone changed (`keystone.settings.update`) | Low | The next scan uses them. | Nothing. |
| `KEYSTONE-5043` | Scan work of a Control Plane changed (`keystone.server_worker_policy.set`) | Low | It runs more or fewer scans at once. | Nothing. |
| `KEYSTONE-5045` | Scanning by a Control Plane changed (`keystone.server_participation.set`) | Low | It scans itself, or leaves it to the Nodes. | Nothing. |

## Access and security

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `KEYSTONE-6001` | An action in Keystone could not be recorded (`audit.write_failed`) | High | The action was done. Its record is missing in the Audit trail. The database did not answer. | Check the database. Note who did what when it matters. |
| `KEYSTONE-6002` | The proof for a certificate authority was not removed (`authority.cleanup_failed`) | Low | It does no harm. The name server or web server did not answer. | Remove the entry by hand when it stays. |
| `KEYSTONE-6003` | A certificate could not be made (`certificate.issue_failed`) | High | Nothing was given out. The certificate authority refused, or a key could not be made. | Open the request and read its message. |
| `KEYSTONE-6004` | It is not known if a certificate was given out (`certificate.state_unknown`) | High | The request waits for a check, so that no second one is made. The certificate authority or the database did not answer at the last step. | Look in the certificate authority and settle the request. |
| `KEYSTONE-6005` | The key of a certificate that was not made is still stored (`certificate.key_left`) | High | Nobody uses it. The database did not answer. | Remove the secret by hand. |
| `KEYSTONE-6006` | Keystone made a key for the fingerprints of source code (`evidence.key_created`) | Info | The same secret in two places can be found without storing it. The first scan of source code. | Nothing. |
| `KEYSTONE-6007` | Certificate authority connected (`keystone.certificate_authority.create`) | Medium | Certificates can be ordered from it. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `KEYSTONE-6008` | Certificate authority changed (`keystone.certificate_authority.update`) | Low | The next order uses the new settings. | Nothing. |
| `KEYSTONE-6009` | Certificate authority disconnected (`keystone.certificate_authority.delete`) | Medium | No certificates can be ordered from it. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `KEYSTONE-6010` | Certificate authority checked (`keystone.certificate_authority.test`) | Info | It was reached, or the record names why not. | Nothing. |
| `KEYSTONE-6011` | File of a host read (`keystone.host_file.read`) | Medium | A person looked at a file through a Node. The record names the file and the host. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `KEYSTONE-6012` | Source code read (`keystone.code_source.read`) | Medium | A person looked at a file of a scanned project. The record names it. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `KEYSTONE-6013` | The process that reads files for scans keeps rights it does not need (`scan.reader_unprotected`) | Medium | Scans work. A harmful file could do more than it should. The record names the right. This version of the operating system cannot take it away. | Update the operating system of the Control Plane, or let a Node scan. |
| `KEYSTONE-6014` | The process that reads files for scans keeps rights it does not need on this Node (`scanner.reader_unprotected`) | Medium | Scans work. A harmful file could do more than it should. The record names the right. This version of the operating system cannot take it away. | Update the operating system of the Node. |
| `KEYSTONE-6015` | A step of a change to a key or a certificate did not end well (`lifecycle.step_failed`) | Medium | The change shows what is known about it and what stopped it. The provider, the Node or the database did not answer, or refused the step. | Open the change in Keystone and follow what it says. |

## Work

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `KEYSTONE-7001` | An automatic action was not carried out (`action.failed`) | Medium | It is tried again. The database or the receiver did not answer. | Open the action policy and look at its last runs. |
| `KEYSTONE-7002` | A scan of a build pipeline could not be judged (`pipeline.scan_failed`) | Medium | The pipeline got an error instead of a result. The database did not answer. | Run the pipeline again. |
| `KEYSTONE-7003` | Scans of build pipelines were closed without a result (`pipeline.scans_closed`) | Low | Nobody finished them. The pipeline was stopped. | Run the pipeline again. |
| `KEYSTONE-7004` | It is not known if a ticket was made or closed (`ticket.state_unknown`) | Medium | It is not made twice. The ticket system or the database did not answer in time. | Look in the ticket system. |
| `KEYSTONE-7006` | Open certificate work was taken up again (`certificate.renewals_recovered`) | Low | It goes on where it stopped. The Control Plane was restarted. | Nothing. |
| `KEYSTONE-7009` | A report is not ready yet (`report.delayed`) | Medium | It is tried again. The database or the storage did not answer. | Nothing. If it lasts, open the report. |
| `KEYSTONE-7010` | New built-in rules are in use (`rules.release_applied`) | Info | All assets are judged again. The Control Plane was updated. | Nothing. |
| `KEYSTONE-7011` | Assets are judged again (`rules.assets_rejudged`) | Info | A rule or an exception changed. A person changed it, or its time was over. | Nothing. |
| `KEYSTONE-7012` | Assets could not be judged again (`rules.rejudge_failed`) | Medium | Findings can be out of date. It is tried again. The database did not answer. | Check the database when it repeats. |
| `KEYSTONE-7013` | A part of a scan is done (`scan.job_done`) | Info | The record says how much was found. A person or the plan started it. | Nothing. |
| `KEYSTONE-7014` | A part of a scan begins (`scan.job_started`) | Info | The record says what is scanned. A person or the plan started it. | Nothing. |
| `KEYSTONE-7015` | The result of a scan could not be stored (`scan.result_lost`) | High | The scan has no new findings. All tries failed. | Start the scan again. Check the database. |
| `KEYSTONE-7016` | The result of a scan is stored later (`scan.result_delayed`) | Medium | It is kept and tried again. The database did not answer. | Nothing. If it repeats, check the database. |
| `KEYSTONE-7017` | A part of a scan failed (`scan.job_failed`) | Medium | See the reason in the record. The target does not answer, refuses the sign-in, or is not allowed. | Open the scan and solve the reason. |
| `KEYSTONE-7018` | A scan was stopped and starts again later (`scan.interrupted`) | Medium | Its place in the line could not be kept. The database did not answer, or the host was too busy. | Nothing. If it repeats, check the load of the host. |
| `KEYSTONE-7019` | A scan could not be closed (`scan.not_finished`) | Medium | It is tried again. The database did not answer. | Check the database. |
| `KEYSTONE-7020` | Scans were closed because nobody finished them (`scan.closed_without_result`) | Low | The Node that had them is gone. A Node stopped in the middle of a scan. | Check the Node and start the scans again. |
| `KEYSTONE-7021` | A planned scan can start twice (`scan.schedule_stuck`) | Medium | Its next time could not be stored. The database did not answer. | Check the database. |
| `KEYSTONE-7023` | Other names in a certificate were not added as targets (`scan.names_ignored`) | Low | The scan is complete without them. The license or a rule does not allow them. | Add the names by hand when you need them. |
| `KEYSTONE-7024` | Other names in a certificate were added as targets (`scan.names_added`) | Info | They were scanned too. The setting that adds them is on. | Nothing. |
| `KEYSTONE-7025` | A planned scan was left out (`scan.skipped`) | Low | The one before still runs. The scan takes longer than its interval. | Choose a longer interval or add a scanner. |
| `KEYSTONE-7026` | The Node finished some scans (`scanner.batch_done`) | Info | The results are on their way to the Control Plane. Work was there. | Nothing. |
| `KEYSTONE-7027` | A scan was stopped in the middle (`scanner.job_lost`) | Medium | Another scanner or a later run does it again. The Control Plane did not answer for too long, or the scanner stopped. | Check the connection to the Control Plane. |
| `KEYSTONE-7028` | The result of a scan could not be sent (`scanner.result_not_sent`) | High | The scan is done again. The certificate of the Node cannot be used, or the Control Plane refused the result. | Check the certificate of the Node and the connection. |
| `KEYSTONE-7029` | Scan cancelled (`keystone.scan.cancel`) | Low | Findings up to this point stay. | Nothing. |
| `KEYSTONE-7030` | Action for a finding tried again (`keystone.action_policy.dispatch_retry`) | Low | The first try did not arrive. | Nothing. |
| `KEYSTONE-7031` | Report made (`keystone.report.generate`) | Info | It can be downloaded. | Nothing. |
| `KEYSTONE-7032` | Schedule of a report changed (`keystone.report_schedule.upsert`) | Info | The report is made and sent at the new times. | Nothing. |
| `KEYSTONE-7033` | Schedule of a report removed (`keystone.report_schedule.delete`) | Info | The report is made only by hand. | Nothing. |
| `KEYSTONE-7034` | Crypto bill of materials imported (`keystone.import.cbom`) | Info | The systems in it are judged like scanned ones. | Nothing. |
| `KEYSTONE-7035` | Another Control Plane finished an automatic action (`action.taken_over`) | Low | It was carried out once. The action took longer than expected. | Nothing. |
| `KEYSTONE-7036` | Scan started (`scan.started`) | Info | The record names what is scanned and who or what started it. | Nothing. |
| `KEYSTONE-7037` | Scan finished (`scan.finished`) | Info | Everything was looked at. The record holds how many assets and findings are new and how many findings are fixed. | Nothing. |
| `KEYSTONE-7038` | Scan finished with gaps (`scan.incomplete`) | Low | Some parts could not be looked at, so a weakness there is not known. The record holds how many and why. | Nothing. |
| `KEYSTONE-7039` | Scan failed (`scan.failed`) | Medium | Nothing could be looked at. The record holds why. | Correct the reason and scan again. |
| `KEYSTONE-7040` | Scan ended early (`scan.cancelled`) | Info | Somebody cancelled it. What it found until then is kept. | Nothing. |
| `KEYSTONE-7041` | Key change waits for approval (`change.waits`) | Low | A change of a key or certificate needs a second person before it is made. | A second person approves or refuses it. |
| `KEYSTONE-7042` | Key change made (`change.made`) | Info | The other system accepted the change of a key or certificate. Whether it works is checked next. | Nothing. |
| `KEYSTONE-7043` | Key change works (`change.checked`) | Info | The new key or certificate is in use. | Nothing. |
| `KEYSTONE-7044` | Key change failed (`change.failed`) | High | The key or certificate was not changed. The record holds why. | Correct the reason the record names and start the change again. |
| `KEYSTONE-7045` | Result of a key change is not known (`change.unsure`) | High | The change was sent and no answer came. | Look in the other system before it is sent again. |
| `KEYSTONE-7046` | Key change taken back (`change.taken_back`) | Medium | The key or certificate from before is in use again. | Find out why the new one did not work before trying again. |
| `KEYSTONE-7047` | Certificate issued (`certificate.issued`) | Info | The certificate authority made the certificate. It still has to be put in place. | Nothing. |
| `KEYSTONE-7048` | Certificate not issued (`certificate.not_issued`) | High | The certificate authority refused it or did not answer. The old certificate still expires. | Check the certificate authority and ask again before the old certificate expires. |
| `KEYSTONE-7049` | Certificate may be issued (`certificate.unsure`) | High | The certificate authority did not say whether it made the certificate. | Look there before asking again. |
| `KEYSTONE-7050` | Import finished (`import.finished`) | Info | The list of keys and certificates from another tool is in the inventory. | Nothing. |
| `KEYSTONE-7051` | Import failed (`import.failed`) | Medium | The inventory was not changed. The record holds why. | Correct the file or the source and import again. |
| `KEYSTONE-7052` | Report ready (`report.ready`) | Info | It can be opened and downloaded on the Reports page. | Nothing. |
| `KEYSTONE-7053` | Report failed (`report.failed`) | Medium | It could not be made after several tries. The record holds why. | Correct the reason and make the report again. |
| `KEYSTONE-7054` | Changed rules applied (`rules.applied`) | Info | Every asset was judged again after a change of the rules. The record holds what changed. | Nothing. |
| `KEYSTONE-7055` | Changed rules not applied (`rules.not_applied`) | High | Some assets are still judged by the rules from before. | Open the rules and apply them again. |
| `KEYSTONE-7056` | The result of a scan waits on the Node (`scanner.result_waits`) | Medium | The Node keeps the result and sends it again. The Control Plane does not answer. | Check the connection to the Control Plane. |

## Findings and decisions

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `KEYSTONE-8001` | Approval for a scan requested (`keystone.scan_approval.request`) | Info | The scan waits until somebody else agrees. | Nothing. |
| `KEYSTONE-8002` | Approval for a scan decided (`keystone.scan_approval.decide`) | Low | The scan runs, or it does not. | Nothing. |
| `KEYSTONE-8003` | Finding opened again (`keystone.finding.open`) | Info | It needs somebody. | Nothing. |
| `KEYSTONE-8004` | Finding marked as fixed (`keystone.finding.resolved`) | Info | The next scan shows whether it is. | Nothing. |
| `KEYSTONE-8005` | Risk of a finding accepted (`keystone.finding.accepted`) | Medium | It stays as it is. The record holds the reason. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `KEYSTONE-8006` | Finding put aside (`keystone.finding.suppressed`) | Low | It is not shown until the day in the record. | Nothing. |
| `KEYSTONE-8007` | Finding in work (`keystone.finding.remediation_pending`) | Info | Somebody is fixing it. | Nothing. |
| `KEYSTONE-8008` | Ticket for a finding added (`keystone.finding.ticket.created`) | Info | The team named in the ticket fixes it. | Nothing. |
| `KEYSTONE-8009` | Ticket for a finding confirmed (`keystone.finding.ticket.reconciled_delivered`) | Info | A person confirmed that the ticket system has it. | Nothing. |
| `KEYSTONE-8010` | Ticket for a finding did not arrive (`keystone.finding.ticket.reconciled_not_delivered`) | Low | A person confirmed that the ticket system does not have it. It can be sent again. | Nothing. |
| `KEYSTONE-8011` | Finding opened (`finding.opened`) | Medium | A scan found weak or missing cryptography. The severity is the one of the rule. | Open the finding and do what its rule says. |
| `KEYSTONE-8012` | Finding is back (`finding.reopened`) | Medium | It was fixed or set aside and is there again. | Open the finding and fix it again, or set it aside with a reason. |
| `KEYSTONE-8013` | Finding fixed (`finding.fixed`) | Info | A scan no longer sees it, or somebody marked it as fixed. The record holds how long it was open. | Nothing. |
| `KEYSTONE-8014` | Severity of a finding changed (`finding.severity_changed`) | Low | The rules or the facts about the asset changed. | Nothing. |
| `KEYSTONE-8015` | Certificate expires soon (`certificate.expires`) | Medium | What uses it stops working on the day it expires. It is told 30 and 7 days before. | Renew it before that day. |
| `KEYSTONE-8016` | Certificate expired (`certificate.expired`) | High | What uses it is refused now. | Replace it. |
| `KEYSTONE-8017` | Build passed the check (`build.passed`) | Info | The code has no cryptography the rules refuse. | Nothing. |
| `KEYSTONE-8018` | Build stopped (`build.stopped`) | Medium | The code uses cryptography the rules refuse. The record holds how many places. | Replace the cryptography in the places the record counts, then build again. |
| `KEYSTONE-8019` | Build not checked (`build.not_checked`) | Medium | The check did not finish, so nothing is known about this code. The record holds why. | Correct the reason and run the check again. |
| `KEYSTONE-8020` | State of the cryptography (`posture.measured`) | Info | The counts of this moment: scores, findings, certificates, protocols and keys. Written once a day and after scans. | Nothing. |

## Program fault

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `KEYSTONE-9010` | Keystone cannot work with its built-in lists (`catalog.invalid`) | Critical | Its pages and scans are not available. The program files are damaged. | Install the Control Plane again. |
| `KEYSTONE-9011` | An asset was stored without a check of the license (`license.check_missing`) | High | The asset is complete. The count of the license can be too low. A fault in the program. | Send the code to support. |
| `KEYSTONE-9012` | A part of Keystone registered itself wrongly (`program.registration_refused`) | High | The wrong entry was left out. A fault in the program. | Send the code and the part to support. |
| `KEYSTONE-9013` | A scan of source code asked for an approval it does not need (`repository.approval_unexpected`) | Medium | The scan did not run. A fault in the program. | Send the code to support. |
| `KEYSTONE-9014` | New built-in rules could not be used (`rules.release_failed`) | High | The old ones stay in use. The signature does not fit, or the database did not answer. | Install the Control Plane again when it repeats. |
| `KEYSTONE-9015` | A scan was not started (`scanner.job_refused`) | Medium | Its order is damaged or too old. The clocks of both hosts differ, or the order waited too long. | Check the clocks, then start the scan again. |

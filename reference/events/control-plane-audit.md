---
description: "Look up a code of the Control Plane: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-24"
---

# Control Plane audit trail

Every record of the Control Plane about what people did, changed or were refused, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

What happened without a person is on [its own page](control-plane.md).

## Start, stop and update

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `CP-1017` | Move to the new host started (`license.data_transfer_started`) | Medium | The data of this host is being copied to the host the license belongs to now. |
| `CP-1018` | Move to the new host finished (`license.data_transfer_completed`) | Medium | Everything is on the new host. |
| `CP-1019` | Move to the new host tried again (`license.data_transfer_retried`) | Low | The copy starts where it stopped. |
| `CP-1020` | Move to the new host declined (`license.data_transfer_declined`) | Low | The data stays on this host. |
| `CP-1021` | Switch to the new host requested (`license.data_transfer_switch_requested`) | Medium | The new host takes over as soon as the copy is complete. |
| `CP-1022` | Change of the main deployment prepared (`federation.transfer.prepared`) | Medium | Nothing has changed yet. |
| `CP-1023` | Leaving the main deployment requested (`federation.transfer.activation_requested`) | Medium | This Control Plane works on its own as soon as the main one confirms it. |
| `CP-1024` | Main deployment changed (`federation.transfer.activated`) | High | This deployment is linked to the new main deployment from now on. |
| `CP-1025` | Cancelling the change of the main deployment requested (`federation.transfer.cancellation_requested`) | Medium | Everything stays as it was. |
| `CP-1026` | Change of the main deployment cancelled (`federation.transfer.cancellation_confirmed`) | Low | Everything stays as it was, on both sides. |
| `CP-1027` | Linking to a main deployment started (`federation.transfer.enrollment_dispatched`) | Info | This Control Plane asks the new main one to take it. |
| `CP-1028` | The new main deployment knows this one (`federation.transfer.enrollment_confirmed`) | Info | Nothing has changed here yet. A person activates the change. |
| `CP-1029` | End of a link confirmed (`federation.transfer.retirement_confirmed`) | Low | The other deployment does not list this one any more. |
| `CP-1030` | Change of the leading Control Plane requested (`control_plane.transfer.requested`) | Medium | Another Control Plane takes over the shared work. |
| `CP-1044` | List of versions is not genuine (`update.index_verify_failed`) | High | Its signature does not fit. No version was offered from it. |
| `CP-1045` | File of a version is damaged (`update.mirror_checksum_mismatch`) | High | It is not the file its maker published. It was thrown away. |
| `CP-1046` | Stopping of a running update requested (`update.native_cancellation.requested`) | Low | The component is asked to stop and go back. |
| `CP-1047` | Stopping of a running update given up (`update.native_cancellation.abandoned`) | Low | The update goes on. |
| `CP-1048` | Stopping of a running update settled (`update.native_cancellation.resolved`) | Info | The record names the version the component runs. |
| `CP-1049` | Repair of an update requested (`update.native_repair.requested`) | Medium | A person asked to bring the component back to a working state. |
| `CP-1050` | Repair of an update given up (`update.native_repair.abandoned`) | Low | The component stays as it is. |
| `CP-1051` | Repair of an update confirmed (`update.native_repair.receipt_recorded`) | Info | The component reported what it did. |
| `CP-1052` | Repair of an update taken back (`update.native_repair.dispatch_revoked`) | Low | The component never got it. |
| `CP-1053` | Repair of an update replaced (`update.native_repair.superseded`) | Low | A newer repair is used instead. |
| `CP-1054` | Version withdrawn by its maker (`updates.release.withdrawn`) | Medium | It is not offered any more. Components that run it should be updated. |
| `CP-1055` | Control Plane leads (`control_plane.leadership.acquired`) | Medium | It does the shared work for all Control Planes from now on. |
| `CP-1061` | Change of the main deployment ended without an answer (`federation.transfer.abandoned`) | High | The other deployment may still list this one. Remove it there. |
| `CP-1085` | An order of a Control Plane was refused (`control_plane.order_refused`) | High | The Control Plane that wrote it did not run the technology at that time. Nothing of it was done. |
| `CP-1086` | Update of the platform begun (`updates.round.begun`) | Info | Every Control Plane, Indexer and Node gets the version that the record names. It says who decided it. |
| `CP-1087` | Update of the platform stopped (`updates.round.stopped`) | Medium | Nothing more begins until a person decides. The record says why. |
| `CP-1088` | Update of the platform goes on (`updates.round.goes_on`) | Low | A person tried it again, or did not want to wait for the next window. |
| `CP-1089` | Everything goes back to the version before (`updates.round.taken_back`) | Medium | What the update changed gets its earlier version again. |
| `CP-1090` | Update of the platform finished (`updates.round.done`) | Info | Everything that answered has the version that the record names. |
| `CP-1091` | One component is updated before its window (`updates.step.now`) | Low | A person asked for it. |
| `CP-1092` | One component is updated although nobody stands in for it (`updates.step.without_cover`) | High | A person decided it and proved who they are. Its work rests until it is back. |
| `CP-1093` | Program of a component changed (`updates.step.done`) | Info | The record names the version before and the new one. |
| `CP-1094` | Program of a component went back to its version (`updates.step.went_back`) | Medium | The new version did not work there. The record says why. |
| `CP-1095` | Settings of updates changed (`updates.settings.changed`) | Low | Updates begin by themselves or after a yes, or a building has another window. |
| `CP-1096` | Version brought in a file (`updates.release.brought`) | Low | Its packages are on every Control Plane that keeps files. |
| `CP-1097` | Computer is restarted on purpose (`computer.away`) | Low | Its work was given to others before. Nobody is woken until the time in the record. |
| `CP-1098` | Computer is back (`computer.back`) | Info | It does its work again. |

## Connection

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `CP-2023` | Invitation for a linked deployment created (`federation.member_enrollment.started`) | Low | Another deployment can be linked with it once. |
| `CP-2024` | Deployment linked (`federation.member.enrolled`) | Medium | It is part of this group of Control Planes. |
| `CP-2025` | Component is in another state (`component.status_changed`) | Medium | A Node, an Indexer or a Control Plane became reachable, unreachable or is in trouble. The record names the old and the new state. |
| `CP-2027` | Control Plane changed (`control_plane.updated`) | Medium | The record names what is different: its name, building, technologies, replica or who stands in for it. |
| `CP-2028` | Command for another Control Plane made (`control_plane.join.started`) | Low | One computer can ask with it. A person has to let it join. |
| `CP-2029` | Joining of a Control Plane ended by itself (`control_plane.join.ended`) | High | A second computer used the same command, or the code was wrong three times. |
| `CP-2030` | Connection for updates prepared (`updates.cloud_connection.prepared`) | Low | It waits for the confirmation in the Cloud portal. |
| `CP-2031` | Connection for updates given up (`updates.cloud_connection.abandoned`) | Low | Updates are not fetched from the Cloud. |
| `CP-2032` | Ending the connection for updates requested (`updates.cloud_connection.disconnect_requested`) | Low | Updates are not fetched from the Cloud any more. |
| `CP-2033` | Connection for updates is in another state (`updates.cloud_connection.state_changed`) | Low | The record names the old and the new state. |
| `CP-2034` | Cloud refused the connection for updates (`updates.cloud_connection.access_denied`) | Medium | Check the license and connect again. |
| `CP-2037` | Node removed (`node.revoke`) | High | It is refused from now on and must join again to come back. |
| `CP-2038` | Another Control Plane joined (`control_plane.joined`) | Medium | It works for this deployment from now on. |
| `CP-2039` | Command for another Control Plane taken back (`control_plane.join.cancelled`) | Low | It does not work any more. |
| `CP-2041` | A Control Plane got the keys of the deployment (`control_plane.keys_given`) | Medium | It needs them as a replica of the leader. A person chose this level for it. |
| `CP-2042` | Technology started again (`technology.started`) | Low | It rested, because Control Planes ended while they ran it. |
| `CP-2043` | Building added (`building.created`) | Info | Control Planes, Nodes and Indexers can be placed in it. |
| `CP-2044` | Place for the backups named (`backup.place.named`) | High | Every backup goes there from now on. The database and all keys are in it, sealed. |
| `CP-2045` | Place for the backups removed (`backup.place.removed`) | High | No backup is made any more. The files that are there stay. |
| `CP-2046` | New recovery code made (`backup.recovery_code.made`) | High | New backups open with it. The record says from when on it can change the keys of the platform. |
| `CP-2047` | Backup opened (`backup.opened`) | Medium | The person can read the data of that day in it, as far as the own rights go. |
| `CP-2048` | Something brought back from a backup (`backup.thing_brought_back`) | Medium | The record names what it is and the day it comes from. |
| `CP-2049` | Everything brought back from a backup (`backup.everything_brought_back`) | High | The deployment is as it was at that moment, on another computer. The other Control Planes join again. |
| `CP-2050` | Keys of the platform changed (`deployment_keys.changed`) | High | Every machine takes the new keys by itself. The certificates of before count for 14 days at most. |
| `CP-2051` | Keys of the platform from before ended (`deployment_keys.former_ended`) | High | Only certificates of the new authority count. A machine that did not take the new keys joins again. |
| `CP-2052` | All sessions and API keys ended (`deployment_keys.sessions_ended`) | High | Each person chooses a new password and sets up the app for codes again. |
| `CP-2053` | Records of another building arrived (`buildings.joined`) | Medium | It led alone for a time. The record names the building, how many of its records came, and the number and the check sum of the last one. |
| `CP-2054` | Conflict of two buildings settled (`conflicts.settled`) | Medium | Both had changed the same while they led alone, and a person chose. The record names the field and holds a check sum of the value that was not taken, never the value. |
| `CP-2055` | A person said that the clock of the leader is right (`platform_clock.confirmed`) | Medium | It was in doubt, and nothing was deleted because of its age. That goes on now. The record says how far the clock was off. |
| `CP-2090` | Control Plane removed (`control_plane.removed`) | Medium | It gets no answers any more. Its work is done by the others. |
| `CP-2101` | Joined value put back (`conflicts.put_back`) | Medium | The value that counted before counts again. The record names the field, never the values. |
| `CP-2102` | Two buildings are joined without waiting (`building.join_now`) | Medium | A person ordered it. Else it waits until the line between them has been quiet for a while. |
| `CP-2103` | Building trusted again (`building.trusted`) | Medium | What was changed there is joined as usual. |
| `CP-2104` | Building not trusted any more (`building.not_trusted`) | High | A stranger may have worked there. Nothing that was changed there counts until a person has looked at it. |
| `CP-2105` | First administrator says that a building will not come back (`building.give_up_proposed`) | High | It counts when a second one says the same. |
| `CP-2106` | Building will not come back (`building.given_up`) | High | Nobody waits for what was changed there. For 7 days this can be taken back. |
| `CP-2107` | Building is waited for again (`building.taken_back`) | Medium | Somebody had said that it will not come back. |
| `CP-2108` | Choice which building leads after the joining (`building.leads_afterwards`) | Medium | A person chose it, or took the choice back. |

## Data

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `CP-3019` | Data of a tenant exported (`realm.export`) | Medium | Everything the platform knows about the tenant was packed into one file. |
| `CP-3020` | Tenant removed (`realm.offboarded`) | High | Nobody of the tenant can sign in. It lies in the bin for 30 days and is then deleted for good. |
| `CP-3021` | Data of a tenant deleted (`realm.purged`) | High | Every record of the tenant is gone for good. |
| `CP-3022` | Data of a tenant waits for deletion (`realm.purge_outstanding`) | Medium | Some parts are still there. The deletion goes on by itself. |
| `CP-3023` | Data of a tenant could not be deleted completely (`realm.purge_incomplete`) | High | The record names what is left. It needs somebody to look at it. |
| `CP-3024` | Deleting the data of a tenant refused (`realm.purge_refused`) | Medium | A rule or a legal hold forbids the deletion. Nothing was deleted. |
| `CP-3025` | Erased data on hosts confirmed (`realm.host_erasure_attested`) | Medium | A person confirmed that the files of the tenant on its hosts are deleted. |
| `CP-3026` | Old picture of a notification deleted (`notification.asset.retention_delete`) | Info | No message uses it any more. |
| `CP-3027` | Use numbers exported (`license.usage_report_exported`) | Info | The numbers for the license were saved to a file. |
| `CP-3028` | Version for Nodes published (`node_release.published`) | Low | Nodes can be updated to it. |
| `CP-3029` | Change of records requested (`index.document.mutation.submit`) | Low | Records in an Index are being changed or deleted. The record names the search that finds them. |
| `CP-3030` | Change of records cancelled (`index.document.mutation.cancel`) | Low | Records that were already changed stay changed. |
| `CP-3037` | Tenant brought back (`realm.brought_back`) | High | It has everything it had, and its people can sign in again. |

## Settings and policies

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `CP-5029` | Added in the Console (`console.added`) | Info | Somebody added something in the Console. The record names it and the page it was done on. |
| `CP-5030` | Changed in the Console (`console.changed`) | Info | Somebody changed something in the Console. The record names it and the page it was done on. |
| `CP-5031` | Removed in the Console (`console.removed`) | Low | Somebody removed something in the Console. The record names it and the page it was done on. |
| `CP-5032` | Own preferences changed (`account.preferences.update`) | Info | The person changed how the Console looks or works for them. |
| `CP-5033` | Own profile changed (`account.profile.update`) | Info | The person changed their name or another detail of their own account. |
| `CP-5034` | Own initials changed (`account.avatar.initials`) | Info | The person is shown with other initials or another colour. |
| `CP-5035` | Saved view added (`saved_view.created`) | Info | A search or a table can be opened again with these settings. |
| `CP-5036` | Saved view changed (`saved_view.updated`) | Info | Everybody who opens it sees the new settings. |
| `CP-5037` | Saved view removed (`saved_view.deleted`) | Info | It cannot be opened any more. |
| `CP-5038` | Sharing of a saved view changed (`saved_view.sharing_updated`) | Info | Other people can or cannot open it. |
| `CP-5039` | Saved view set as default (`saved_view.default_set`) | Info | The page opens with it. |
| `CP-5040` | Saved view no longer default (`saved_view.default_cleared`) | Info | The page opens with its own settings. |
| `CP-5041` | Saved view marked or unmarked (`saved_view.favorite_changed`) | Info | It is shown at the top, or not any more. |
| `CP-5043` | Settings of the Control Plane changed (`control_plane.configuration_updated`) | Medium | The record names every setting and its old and new value. |
| `CP-5044` | Change of the Control Plane settings cancelled (`control_plane.configuration_cancellation`) | Low | The old settings stay. |
| `CP-5045` | Addresses of the Control Plane changed (`control_plane.listeners.update`) | Medium | It can be reached at the addresses named in the record. |
| `CP-5047` | Rules for signing in changed (`admin_security_policy.update`) | Medium | Passwords, sessions and second factors follow the new rules. |
| `CP-5051` | Mail account changed (`email_sender.profile.update`) | Low | The next mail uses the new settings. |
| `CP-5052` | Mail account checked (`email_sender.profile.test`) | Info | A mail was sent to check the settings. |
| `CP-5053` | Check of a mail account outdated (`email_sender.profile.test.superseded`) | Info | The settings were changed while the check was running. Check again. |
| `CP-5054` | Mail account added (`email_sender.profile.create`) | Low | The platform can send mail through it as soon as a test succeeded. |
| `CP-5056` | Mail account removed (`email_sender.profile.delete`) | Low | The platform sends no mail through it any more. |
| `CP-5058` | Syslog server added (`telemetry.server.create`) | Medium | The named server gets copies of the chosen records from now on. |
| `CP-5059` | Syslog server changed (`telemetry.server.update`) | Medium | Records go to another address, in another form, or other records go there. |
| `CP-5060` | Syslog server removed (`telemetry.server.delete`) | Medium | The named server gets no more records. |
| `CP-5061` | Setting changed (`setting.scoped.set`) | Low | It applies to the area named in the record. |
| `CP-5062` | Setting put back (`setting.scoped.reset`) | Low | The area follows the general setting again. |
| `CP-5063` | Change of a setting given up (`setting.scoped.abandon`) | Low | The old value stays. |
| `CP-5064` | License installed (`license.imported`) | Low | The platform follows the limits of this license. |
| `CP-5065` | Earlier license in use again (`license.document_restored`) | Low | The platform follows the limits of the earlier license. |
| `CP-5066` | License revoked (`license.revoked`) | Medium | It is not valid any more. The record names what is in use instead. |
| `CP-5067` | List of revoked licenses installed (`license.revocation_list_imported`) | Low | Licenses on the list are not accepted. |
| `CP-5068` | Keys for licenses installed (`license.key_manifest_imported`) | Low | Licenses signed with these keys are accepted. |
| `CP-5069` | License request file made (`license.offline_request_created`) | Info | It is taken to the Cloud portal by hand. |
| `CP-5070` | License response file installed (`license.offline_response_imported`) | Low | The answer of the Cloud portal is in use. |
| `CP-5071` | State of the license changed (`license.state_changed`) | Medium | The record names the old and the new state. |
| `CP-5072` | License ends soon (`license.expiry_warning`) | Medium | The record names the day. Renew it before, so nothing stops. |
| `CP-5073` | Use is above the license (`license.meter_violation_observed`) | Medium | The record names what is used more than agreed. Everything goes on working. |
| `CP-5074` | Sending of use numbers changed (`license.cloud_usage_settings_updated`) | Low | The numbers for the license are sent by themselves, or not any more. |
| `CP-5075` | Key for use numbers set (`license.cloud_usage_report_key_set`) | Low | The numbers can be sent to the Cloud portal. |
| `CP-5076` | Key for use numbers removed (`license.cloud_usage_report_key_cleared`) | Low | The numbers are not sent any more. |
| `CP-5077` | Use numbers sent (`license.cloud_usage_sent`) | Info | The Cloud portal knows how much is used. Only the numbers for the license were sent. |
| `CP-5081` | LLM host added (`llm_host.create`) | Medium | Its models can be used once they are added. |
| `CP-5082` | LLM host changed (`llm_host.update`) | Low | Questions to its models use the new settings. |
| `CP-5083` | LLM host switched on or off (`llm_host.set_enabled`) | Low | Its models can be used, or not. |
| `CP-5084` | LLM host removed (`llm_host.archive`) | Low | Nobody can use its models any more. |
| `CP-5085` | LLM model added (`llm_model.create`) | Low | It can be added to a pool. |
| `CP-5086` | Models of an LLM host read (`llm_model.discover`) | Info | The record names the models the host offers. |
| `CP-5087` | LLM model changed (`llm_model.update`) | Low | Its limits or abilities are different. |
| `CP-5088` | LLM model switched on or off (`llm_model.set_enabled`) | Low | Pools can use it, or not. |
| `CP-5089` | LLM model checked (`llm_model.evaluate`) | Info | The record names what the model can do. |
| `CP-5090` | LLM pool added (`llm_pool.create`) | Low | Models can be put together in it. |
| `CP-5091` | LLM pool changed (`llm_pool.update`) | Low | The order or the limits of its models are different. |
| `CP-5092` | LLM pool copied (`llm_pool.clone`) | Low | The copy can be changed without touching the first one. |
| `CP-5093` | LLM pool published (`llm_pool.publish`) | Medium | Everything that uses the pool works with this version. |
| `CP-5094` | LLM pool removed (`llm_pool.archive`) | Low | Nothing can use it any more. |
| `CP-5095` | Model added to an LLM pool (`llm_pool.member.add`) | Low | The pool can use it. |
| `CP-5096` | Model of an LLM pool changed (`llm_pool.member.update`) | Low | Its order or its share is different. |
| `CP-5097` | Model removed from an LLM pool (`llm_pool.member.remove`) | Low | The pool does not use it any more. |
| `CP-5098` | LLM pool given to a technology (`llm_consumer.assign`) | Medium | The technology asks the models of this pool. |
| `CP-5099` | LLM pool taken from a technology (`llm_consumer.unassign`) | Medium | The technology has no model until it gets another pool. |
| `CP-5100` | Settings of a Node changed (`node.configuration.updated`) | Low | The Node takes them at its next contact. |
| `CP-5101` | Settings of a Node sent again (`node.configuration.inputs_refreshed`) | Info | Something its settings are made from has changed, for example a rule or a certificate. |
| `CP-5103` | Place of the settings of a Node changed (`node.config.placement`) | Low | The Node gets its settings from another policy or area. |
| `CP-5104` | Node Policy given to a Node (`node.policy.assigned`) | Low | The Node works with this policy from its next contact. |
| `CP-5105` | Node follows the general Node Policy (`node.policy.inherited`) | Low | It has no policy of its own any more. |
| `CP-5106` | Roles of a Node changed (`node.roles.updated`) | Low | The Node does other work than before. |
| `CP-5107` | Node switched on (`node.enabled`) | Low | It works again. |
| `CP-5108` | Node switched off (`node.disabled`) | Medium | It does no work until it is switched on again. |
| `CP-5109` | Rollout of settings started (`configuration.rollout.started`) | Low | The new settings reach the Nodes step by step. |
| `CP-5110` | Publishing of settings cancelled (`configuration.publication.cancelled`) | Low | The Nodes keep their settings. |
| `CP-5111` | Draft of a policy restored (`configuration.policy_draft.restored`) | Info | An earlier version is open for changes. Nothing is published yet. |
| `CP-5112` | Source of a Node Policy changed (`collector_source.configuration.committed`) | Low | The Nodes of the policy collect with the new settings. |
| `CP-5113` | Change of a source given up (`collector_source.configuration.abandoned`) | Low | The Nodes keep collecting with the old settings. |
| `CP-5114` | Command of a rollout given up (`configuration.rollout.command_abandoned`) | Low | The Nodes keep their settings. |
| `CP-5115` | Node Policy added (`node_policy.create`) | Low | Nodes can be given this policy. |
| `CP-5116` | Node Policy changed (`node_policy.update`) | Low | Its Nodes follow the new version once it is published. |
| `CP-5117` | Node Policy removed (`node_policy.delete`) | Medium | Its Nodes follow the general policy. |
| `CP-5118` | Node Policy published (`node_policy.activate`) | Medium | Every Node of the policy takes the new settings at its next contact. |
| `CP-5119` | Node Policy switched off (`node_policy.deactivate`) | Medium | Its Nodes follow the general policy. |
| `CP-5121` | Earlier Node Policy restored (`node_policy.restore`) | Low | The earlier settings are the newest version again. |
| `CP-5122` | Rollout of a Node Policy started (`node_policy_rollout.create`) | Low | The new settings reach the Nodes step by step. |
| `CP-5123` | Node changed (`node.update`) | Low | Its name or another detail is different. |
| `CP-5124` | Node group added (`node_group.create`) | Low | Nodes can be put together in it. |
| `CP-5125` | Node group changed (`node_group.update`) | Low | Its name or settings are different. |
| `CP-5126` | Node group removed (`node_group.delete`) | Low | Its Nodes stay and belong to no group. |
| `CP-5127` | Node added to a group (`node_group_member.create`) | Low | It follows the settings of the group. |
| `CP-5128` | Node removed from a group (`node_group_member.delete`) | Low | It does not follow the settings of the group any more. |
| `CP-5130` | App added (`app.create`) | Low | Its traffic can be protected. |
| `CP-5131` | App changed (`app.update`) | Low | Its traffic follows the new settings. |
| `CP-5132` | App removed (`app.delete`) | Low | Its traffic is not protected as this app any more. |
| `CP-5133` | Change of settings in steps paused, continued or stopped (`configuration.rollout.controlled`) | Low | The record says which. Components that have the new settings keep them while it is paused. |
| `CP-5134` | Document of a knowledge base tried again (`knowledge_document.retry`) | Low | It is found in searches once the Index took it. |
| `CP-5135` | Document of a knowledge base discarded (`knowledge_document.discard`) | Low | It is not found in searches. It can be added again. |
| `CP-5136` | Own picture changed (`account.avatar.update`) | Info | The person chose another picture. |
| `CP-5137` | Own picture deleted (`account.avatar.remove`) | Info | The person is shown without a picture. |
| `CP-5138` | Mails about the account changed (`account.email.alerts`) | Info | The address gets warnings about the account, or not any more. |

## Access and security

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `CP-6039` | Signed in (`auth.login`) | Info | A person opened a session. A failed one names the reason, and many of them for one person or one address are an attack or a forgotten password. |
| `CP-6040` | Signed out (`auth.logout`) | Info | The session was ended by its owner. |
| `CP-6041` | Second factor given (`auth.mfa`) | Info | The person gave the code of their second factor. A failed one right after a correct password means somebody else may know the password. |
| `CP-6042` | Signed in with a passkey (`auth.passkey.login`) | Info | A person opened a session with a passkey, without a password. |
| `CP-6043` | Identity confirmed again (`auth.step_up`) | Info | The person proved who they are before a protected action. |
| `CP-6044` | Own password changed (`auth.password.change`) | Low | The person chose a new password. Their other sessions were ended. |
| `CP-6045` | Password reset by mail (`auth.password.reset`) | Low | The person set a new password through the link or code they were sent. |
| `CP-6046` | Action refused (`access.refused`) | Low | Somebody asked for something their roles do not allow. Nothing was changed. The record names the missing permission. |
| `CP-6047` | Own address added (`account.email.add`) | Low | A further mail address can be used to reach this person, also for a new password. |
| `CP-6048` | Own address removed (`account.email.delete`) | Low | The address can no longer be used to reach this person. |
| `CP-6049` | Own session ended (`account.session.revoke`) | Info | The person ended one of their own sessions on another device. |
| `CP-6050` | Own sessions ended (`account.session.revoke_bulk`) | Info | The person ended their other sessions. |
| `CP-6051` | Second factor set up (`account.mfa.totp.setup`) | Info | A code app was prepared. It protects the account once the first code was accepted. |
| `CP-6052` | Second factor switched on (`account.mfa.totp.verify`) | Info | From now on the person needs a code to sign in. |
| `CP-6053` | Second factor switched off (`account.mfa.totp.disable`) | Medium | The account is protected by its password alone. |
| `CP-6054` | Recovery codes made again (`account.mfa.recovery_codes.regenerate`) | Low | The old recovery codes are worthless. |
| `CP-6055` | Passkey added (`account.passkey.register`) | Low | The person can sign in with this device or key. |
| `CP-6056` | Passkey renamed (`account.passkey.rename`) | Info | Only its name is different. |
| `CP-6057` | Passkey removed (`account.passkey.remove`) | Low | The person can no longer sign in with this device or key. |
| `CP-6058` | Passkey suspended (`account.passkey.suspend`) | High | The passkey answered in a way that points to a copy. It is not accepted any more. Ask its owner. |
| `CP-6059` | User added (`user.create`) | Low | A new person can sign in, with the roles named in the record. |
| `CP-6060` | User changed (`user.update`) | Info | A detail of the account was changed. |
| `CP-6061` | User removed (`user.delete`) | Low | The person can no longer sign in. What they did stays in the audit trail. |
| `CP-6062` | User switched on (`user.enable`) | Low | The person can sign in again. |
| `CP-6063` | User switched off (`user.disable`) | Low | The person can no longer sign in and their sessions were ended. |
| `CP-6064` | User unlocked (`user.unlock`) | Info | The account was locked after too many wrong passwords and can be used again. |
| `CP-6065` | Password reset by an administrator (`user.password.reset`) | Medium | An administrator set a new password for this person. |
| `CP-6066` | New password demanded (`user.password.force_change`) | Info | The person must choose a new password the next time they sign in. |
| `CP-6067` | Second factor reset by an administrator (`user.mfa.reset`) | Medium | The account has no second factor until the person sets one up again. |
| `CP-6068` | Sessions of a user ended (`user.sessions.revoke`) | Low | An administrator ended every session of this person. |
| `CP-6069` | Session of a user ended (`user.session.revoke`) | Low | An administrator ended one session of this person. |
| `CP-6070` | Groups of a user changed (`user.groups.update`) | Low | The person now has the roles of these groups. |
| `CP-6071` | Roles of a user changed (`user.roles.update`) | Medium | The person can do more or less than before. The record names the roles. |
| `CP-6072` | User added at sign-in (`user.provision`) | Low | An identity provider brought a new person, who got an account here. |
| `CP-6073` | User updated from the directory (`user.directory_profile.refresh`) | Info | Name, address or other details were taken from the identity provider. |
| `CP-6074` | Roles of a user taken from the provider (`user.provider_roles.reconcile`) | Low | The groups of the identity provider decide these roles. |
| `CP-6075` | Group added (`group.create`) | Low | Its members share the roles given to it. |
| `CP-6076` | Group changed (`group.update`) | Info | The name or description is different. |
| `CP-6077` | Group removed (`group.delete`) | Low | Its members lost the roles they had through it. |
| `CP-6078` | Members of a group changed (`group.members.update`) | Low | The people named in the record gained or lost the roles of the group. |
| `CP-6079` | Roles of a group changed (`group.roles.update`) | Medium | Every member can do more or less than before. |
| `CP-6080` | Role added (`role.create`) | Low | A new set of permissions can be given to people. |
| `CP-6081` | Role changed (`role.update`) | Medium | Everybody who has this role can do more or less than before. |
| `CP-6082` | Role removed (`role.delete`) | Low | Nobody has the permissions of this role through it any more. |
| `CP-6083` | Role given (`role_binding.create`) | Medium | The holder has the permissions of the role in the named area. |
| `CP-6084` | Role taken away (`role_binding.delete`) | Low | The holder lost the permissions of the role in the named area. |
| `CP-6085` | Service account added (`service_account.create`) | Low | A program can now act here with the roles of this account. |
| `CP-6086` | Service account changed (`service_account.update`) | Low | A detail or a role of the account is different. |
| `CP-6087` | Service account switched on (`service_account.enable`) | Low | Its keys work again. |
| `CP-6088` | Service account switched off (`service_account.disable`) | Low | Its keys do not work until it is switched on again. |
| `CP-6089` | Service account removed (`service_account.delete`) | Low | Every program that used it is refused. |
| `CP-6090` | API key added (`api_key.create`) | Low | Whoever holds the key can act with its permissions until it expires. |
| `CP-6091` | API key removed (`api_key.delete`) | Low | Every program that used the key is refused. |
| `CP-6092` | API key replaced (`api_key.rotate`) | Low | The old key stops working. Programs need the new one. |
| `CP-6093` | API key turned into a trap (`api_key.honeytoken.promote`) | High | The key opens nothing any more. Whoever uses it is reported. |
| `CP-6094` | Access review started (`access_review.run_started`) | Info | The roles of people are being checked, one by one. |
| `CP-6095` | Access reviewed (`access_review.decision`) | Low | A reviewer kept or took away a role. |
| `CP-6096` | SAML provider added (`saml.provider.create`) | Low | People can sign in through this provider. |
| `CP-6097` | SAML provider changed (`saml.provider.update`) | Low | Signing in through this provider follows the new settings. |
| `CP-6098` | SAML provider removed (`saml.provider.delete`) | Low | Nobody can sign in through this provider any more. |
| `CP-6099` | SCIM client added (`scim.client.create`) | Low | A directory can manage users and groups here. |
| `CP-6100` | SCIM client changed (`scim.client.update`) | Low | The directory works with the new settings. |
| `CP-6101` | SCIM token added (`scim.token.create`) | Low | The directory can use this token until it expires. |
| `CP-6102` | SCIM token removed (`scim.token.delete`) | Low | The directory is refused with this token. |
| `CP-6103` | SCIM client tied to a sign-in provider (`scim.sso_binding.create`) | Low | People of this directory sign in through the named provider. |
| `CP-6104` | SCIM client untied from a sign-in provider (`scim.sso_binding.revoke`) | Low | People of this directory no longer sign in through the named provider. |
| `CP-6105` | User added by the directory (`scim.user.create`) | Low | The directory brought a new person. |
| `CP-6106` | User replaced by the directory (`scim.user.replace`) | Info | The directory sent all details of the person again. |
| `CP-6107` | User changed by the directory (`scim.user.patch`) | Info | The directory changed a detail of the person, or switched the account on or off. |
| `CP-6108` | User removed by the directory (`scim.user.delete`) | Low | The person left the directory and can no longer sign in. |
| `CP-6109` | Group added by the directory (`scim.group.create`) | Low | The directory brought a new group. |
| `CP-6110` | Group replaced by the directory (`scim.group.replace`) | Low | The directory sent all members of the group again. |
| `CP-6111` | Group changed by the directory (`scim.group.patch`) | Low | The directory added or removed members. |
| `CP-6112` | Group removed by the directory (`scim.group.delete`) | Low | Its members lost the roles they had through it. |
| `CP-6113` | Trap key used (`api_key.honeytoken.triggered`) | Critical | Somebody used a key that only an intruder can have found. They were refused. Find out where the key was kept and who could read it. |
| `CP-6114` | Password reset on the host (`auth.break_glass_reset`) | High | Somebody with access to the host of the Control Plane set a new password for this account. Make sure it was an administrator. |
| `CP-6115` | Tenant added (`realm.create`) | Low | It has its own users, data and settings. |
| `CP-6116` | Tenant changed (`realm.update`) | Low | A detail of the tenant is different. |
| `CP-6117` | Tenant suspended (`realm.suspend`) | High | Nobody of the tenant can sign in until it is opened again. |
| `CP-6118` | Tenant removed from the list (`realm.delete`) | Medium | Its data is deleted under the rules for tenants. |
| `CP-6119` | Platform administrator added (`platform_administrator.create`) | Medium | The person can manage every tenant and the whole deployment. |
| `CP-6120` | Platform administrator removed (`platform_administrator.delete`) | Medium | The person can no longer manage the deployment. |
| `CP-6122` | Sign-in provider added (`oidc.provider.create`) | Low | People can sign in through this provider once it is switched on. |
| `CP-6123` | Sign-in provider changed (`oidc.provider.update`) | Low | Signing in through this provider follows the new settings. |
| `CP-6124` | Sign-in provider switched on (`oidc.provider.enable`) | Medium | People of this provider can sign in. |
| `CP-6125` | Sign-in provider switched off (`oidc.provider.disable`) | Low | People of this provider cannot sign in. |
| `CP-6126` | Sign-in provider removed (`oidc.provider.archive`) | Low | Nobody can sign in through it any more. |
| `CP-6127` | Sign-in provider set as default (`oidc.provider.set_default`) | Low | The sign-in page offers it first. |
| `CP-6129` | Sign-in provider checked (`oidc.provider.test_discovery`) | Info | The addresses the provider publishes were read. Nothing was changed. |
| `CP-6130` | Keys of a sign-in provider checked (`oidc.provider.test_jwks`) | Info | The public keys the provider publishes were read. Nothing was changed. |
| `CP-6131` | LDAP directory added (`ldap.provider.create`) | Low | People can sign in with their directory password once it is switched on. |
| `CP-6132` | LDAP directory changed (`ldap.provider.update`) | Low | Signing in and synchronizing follow the new settings. |
| `CP-6133` | LDAP directory switched on (`ldap.provider.enable`) | Medium | People of this directory can sign in. |
| `CP-6134` | LDAP directory switched off (`ldap.provider.disable`) | Low | People of this directory cannot sign in. |
| `CP-6135` | LDAP directory removed (`ldap.provider.archive`) | Low | Nobody can sign in through it any more. |
| `CP-6137` | Connection to an LDAP directory checked (`ldap.provider.test_connection`) | Info | The directory was reached, or the record names why not. Nothing was changed. |
| `CP-6138` | Account for an LDAP directory checked (`ldap.provider.test_bind`) | Info | The account of the platform was tried at the directory. Nothing was changed. |
| `CP-6139` | Users of an LDAP directory listed (`ldap.provider.preview_users`) | Info | The users were read to check the settings. Nothing was changed. |
| `CP-6140` | Groups of an LDAP directory listed (`ldap.provider.preview_groups`) | Info | The groups were read to check the settings. Nothing was changed. |
| `CP-6143` | First administrator added (`onboarding.create_first_admin`) | Medium | The person can manage the whole deployment. |
| `CP-6144` | Secret added (`secret.created`) | Low | A password or key is kept encrypted and can be used by its name. |
| `CP-6145` | Secret replaced (`secret.rotated`) | Low | Everything that uses it gets the new value. |
| `CP-6146` | Secret revoked (`secret.revoked`) | Medium | Whatever used it is refused. |
| `CP-6147` | Certificate issued (`pki.certificate.issued`) | Info | The holder can prove who it is until the date in the record. |
| `CP-6148` | Certificate revoked (`pki.certificate.revoked`) | Medium | The holder is refused from now on. |
| `CP-6149` | Certificate for a service issued (`service_certificate.issued`) | Info | The service can prove who it is. |
| `CP-6150` | Certificate of a service renewed (`service_certificate.renewed`) | Info | The service goes on with a new certificate. |
| `CP-6151` | Certificate request answered (`service_certificate.request_completed`) | Info | The service can fetch its certificate. |
| `CP-6152` | Certificate of a service revoked (`service_certificate.revoked`) | Medium | The service is refused from now on. |
| `CP-6153` | Identity of a service revoked (`service_identity.revoked`) | Medium | The service and all its certificates are refused from now on. |
| `CP-6154` | Certificate of a client revoked (`deployment_client_certificate.revoked`) | Medium | The client is refused from now on. |
| `CP-6155` | Signing key prepared (`purpose_signing_key.stage`) | Low | It is known everywhere and not used yet. |
| `CP-6156` | Signing key in use (`purpose_signing_key.activate`) | Medium | New signatures are made with it. |
| `CP-6157` | Signing key retired (`purpose_signing_key.retire`) | Low | It signs nothing new. Older signatures stay valid. |
| `CP-6158` | Signing key revoked (`purpose_signing_key.revoke`) | High | Nothing it signed is trusted any more. |
| `CP-6159` | Permission to sign given (`purpose_signing_grant.create`) | Medium | The holder can have things signed with this key. |
| `CP-6160` | Permission to sign taken away (`purpose_signing_grant.revoke`) | Low | The holder can have nothing signed with this key any more. |
| `CP-6161` | Signature made (`purpose_signature.create`) | Info | Something was signed with a key of the platform. |
| `CP-6162` | Clock went backwards (`license.clock_rollback_detected`) | High | The clock of the host shows an earlier time than before, so the license cannot be checked. Set the clock right. |
| `CP-6163` | Clock seen going backwards (`license.clock_rollback_observed`) | High | The clock of the host shows an earlier time than before, so the license cannot be checked. Set the clock right. |
| `CP-6164` | Clock is right again (`license.clock_rollback_cleared`) | Info | The license can be checked again. |
| `CP-6165` | Blocked conversation released (`node.session.quarantine_released`) | Medium | The conversation can go on. The record names who decided it. |
| `CP-6166` | New identity for a Node requested (`node.rotate_identity`) | Low | The Node gets a new key and certificate. |
| `CP-6167` | Check of an own address requested (`account.email.verify_request`) | Info | A code was sent to the address. |
| `CP-6168` | Own address confirmed (`account.email.verify_confirm`) | Low | The person showed that the address is theirs. |
| `CP-6169` | Other main address requested (`account.email.promote_request`) | Low | A code was sent. The main address is still the old one. |
| `CP-6170` | Own main address changed (`account.email.promote_confirm`) | Medium | Mails about the account go to the new address. If the person did not do this, somebody else has their account. |
| `CP-6171` | Codes by mail requested (`account.email.mfa_request`) | Low | A code was sent to the address. |
| `CP-6172` | Codes by mail switched on (`account.email.mfa_confirm`) | Low | The person can use a code sent by mail as second factor. |
| `CP-6173` | Rules for signing in changed (`security_policy.update`) | Medium | Passwords, sessions and second factors follow the new rules. |
| `CP-6174` | Role for the whole platform given (`platform_role_binding.create`) | High | The holder has the permissions of the role in every tenant. |
| `CP-6175` | Role for the whole platform taken away (`platform_role_binding.delete`) | Medium | The holder lost the permissions of the role in every tenant. |
| `CP-6176` | Use of a secret allowed (`secret.granted`) | Medium | The holder can use the secret. They cannot read it. |
| `CP-6177` | Use of a secret withdrawn (`secret.grant_withdrawn`) | Low | The holder cannot use the secret any more. |
| `CP-6184` | Secret used by a technology (`secret.opened`) | Info | It works with this secret. The record comes once a day for each technology. |
| `CP-6185` | Key for a technology made (`realm_key.data_key_made`) | Info | It seals and opens its own texts of this tenant with it. The record comes once a day for each purpose. |
| `CP-6211` | User moves to single sign-on (`user.single_sign_on.mark`) | Medium | The next sign-in through the named provider takes the account over. The password works until then. |
| `CP-6212` | Move to single sign-on taken back (`user.single_sign_on.unmark`) | Info | The account keeps its password, and no provider takes it over. |
| `CP-6213` | User moved to single sign-on (`user.single_sign_on.move`) | Medium | The person signed in through the provider that an administrator chose. The password and the other sessions ended, and the roles stayed. |
| `CP-6214` | Single sign-on account got a password (`user.single_sign_on.leave`) | Medium | An administrator took the account back from its provider. The person signs in with the new password and keeps the roles, those that the provider gave too. |
| `CP-6220` | Secret changed (`secret.changed`) | Low | It has another name, another end or another reminder. Its value is the same. |
| `CP-6221` | This host runs on the data of the old host (`license.data_transfer_applied`) | Medium | The license was moved here with its data. The other Control Planes of the old host do not belong to the platform any more, and everybody signs in again. |
| `CP-6222` | Secret sent to a new place (`secret.sent`) | Low | A record names the secret and where it is sent. The record of the audit log says both. |
| `CP-6230` | Technologies of a tenant changed (`realm.technologies`) | Medium | The people of the tenant can use other technologies than before. The record names all of them. |
| `CP-6231` | Tenant put in another place (`realm.move`) | Medium | People of the tenants above it can reach it, and those of its former place cannot any more. |
| `CP-6232` | Another account has the name of a user (`user.name_taken`) | Medium | Two buildings were joined, and an account of the other one signs in with the same username or email address. This user cannot sign in with it. Give the user another one. |
| `CP-6233` | Temporary password of the first administrator changed (`onboarding.change_temporary_password`) | Low | The person chose an own password. The first setup is finished. |

## Work

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `CP-7052` | Done in the Console (`console.ran`) | Info | Somebody started an action in the Console. The record names it and the page it was done on. |
| `CP-7053` | LDAP directory synchronized (`ldap.provider.sync`) | Info | Users and groups here are the same as in the directory. |
| `CP-7054` | Synchronizing an LDAP directory requested (`ldap.sync.enqueue`) | Info | It runs as soon as a worker is free. |
| `CP-7055` | Synchronizing an LDAP directory cancelled (`ldap.sync.cancel`) | Low | What was already taken over stays. |
| `CP-7056` | Synchronizing an LDAP directory given up (`ldap.sync.abandon`) | Low | It did not finish. The next one starts from the beginning. |
| `CP-7057` | Notification handled (`notification.action.command`) | Info | The person did what the notification offered. |
| `CP-7058` | Notification acknowledged (`notification.action.acknowledge`) | Info | The person took note of it. |
| `CP-7059` | Notification dismissed (`notification.action.dismiss`) | Info | It is not shown to this person any more. |
| `CP-7060` | Notification put off (`notification.action.snooze`) | Info | It comes back at the chosen time. |
| `CP-7061` | Picture for a notification uploaded (`notification.asset.upload`) | Info | It can be used in messages to everybody. |
| `CP-7062` | Message to everybody sent (`notification.broadcast.create`) | Low | Every person named in the record sees it. |
| `CP-7063` | Message to everybody taken back (`notification.broadcast.retract`) | Low | It is not shown any more. |
| `CP-7064` | Background job started by hand (`job.enqueue`) | Info | It runs as soon as a worker is free. |
| `CP-7065` | Command for a Node queued (`node.command.queued`) | Info | The Node runs it at its next contact. |
| `CP-7066` | Command for a Node cancelled (`node.command.cancelled_before_dispatch`) | Info | The Node never got it. |
| `CP-7081` | Work that was set aside may run again (`job.run_again`) | Medium | The Control Plane ended twice while this work ran. It runs once more, apart from other work. |

## Findings and decisions

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `CP-8001` | Approval requested (`approval.requested`) | Info | An action waits until somebody else agrees. |
| `CP-8002` | Request approved (`approval.approved`) | Low | The action may run now. |
| `CP-8003` | Request rejected (`approval.rejected`) | Low | The action does not run. |
| `CP-8004` | Request withdrawn (`approval.withdrawn`) | Info | The person who asked took the request back. |
| `CP-8005` | Request expired (`approval.expired`) | Low | Nobody decided in time. The action does not run. |
| `CP-8006` | Approved action done (`approval.applied`) | Info | What was approved has been carried out. |
| `CP-8007` | Approved action failed (`approval.apply_failed`) | Medium | It was approved and could not be carried out. The record names the reason. |

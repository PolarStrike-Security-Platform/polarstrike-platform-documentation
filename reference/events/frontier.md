---
description: "Look up a code of Frontier: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
---

# Frontier events

Every record of Frontier about what happened, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

## Start, stop and update

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FRONTIER-1001` | A message could not be checked and was stopped (`engine.failed`) | Critical | The person got an answer that says so. The part that checks messages broke or is overloaded. | Check the load of this computer. Restart the program when it repeats. |

## Connection

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FRONTIER-2001` | A live view of a conversation ended (`inspection.live_ended`) | Low | The person can open it again. The connection broke, or the person may not see it any more. | Nothing. |
| `FRONTIER-2002` | A model could not be fetched (`model.download_failed`) | Medium | The Node uses the old one. It tries again. The Control Plane does not answer, or the disk is full. | Check the connection and the free room. |
| `FRONTIER-2003` | No engine checks the messages of this gateway (`engine.unreachable`) | High | What happens with messages is set in the policy: stopped or let through. The engines are stopped or not reachable. | Check the engines that this gateway asks. |
| `FRONTIER-2004` | An engine was not used (`engine.skipped`) | Medium | The next one is asked. It did not answer, or its entry is not valid. | Check the engine when it repeats. |
| `FRONTIER-2005` | Changes of the policies could not be fetched (`policy.fetch_failed`) | Medium | The Node works with the ones it has. It asks again. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `FRONTIER-2006` | The gateway stopped answering and starts again (`gateway.stopped`) | High | Applications get no answer from models until then. A fault in the program, or the port was taken. | Check that it answers again. Send the code to support when it repeats. |
| `FRONTIER-2007` | The gateway answers on an address (`gateway.opened`) | Info | Applications can use it. The gateway started or its address was changed. | Nothing. |
| `FRONTIER-2008` | The gateway could not open its address (`gateway.address_failed`) | High | Applications cannot reach it there. Another program uses the port, or the address is not on this host. | Free the port or choose another address. |
| `FRONTIER-2009` | A model sends its answers packed (`gateway.answer_unreadable`) | Low | They cannot be checked while they are written. The model server does not respect the request. | Switch off compression on the model server. |
| `FRONTIER-2010` | The answer of a model broke off (`gateway.answer_cut`) | Medium | The person got only the first part. The model server stopped or the network broke. | Nothing. If it repeats, check the model server. |
| `FRONTIER-2011` | A model server does not take requests (`upstream.unavailable`) | Medium | The next one is used when there is one. It is stopped, busy or not reachable. | Check the model server. |
| `FRONTIER-2012` | The list of model servers could not be renewed (`gateway.routes_outdated`) | Low | The last list is used. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `FRONTIER-2013` | A model server or engine is not asked for a while (`upstream.paused`) | Medium | Others are used when there are some. It is tried again soon. It failed several times in a row. | Check the server the record names. |
| `FRONTIER-2014` | A model server or engine is asked again (`upstream.resumed`) | Info | It answers as before. It recovered. | Nothing. |
| `FRONTIER-2015` | The engine answers gateways on an address (`engine.opened`) | Info | Gateways on other computers can use it. The engine started or its address was changed. | Nothing. |
| `FRONTIER-2016` | The engine could not open its address for gateways (`engine.address_failed`) | High | Gateways on other computers cannot reach it there. Another program uses the port, the address is not on this host, or a certificate could not be read. | Free the port, choose another address, or correct the files that the record names. |
| `FRONTIER-2017` | The engine stopped answering gateways and starts again (`engine.stopped`) | High | Gateways on other computers ask another engine until then, or stop their messages. A fault in the program. | Check that it answers again. Send the code to support when it repeats. |
| `FRONTIER-2018` | New certificate files could not be read (`engine.certificates_unreadable`) | Medium | Gateways and engines know each other by the certificate that was read before, until it ends. The files are damaged, or they are being replaced at this moment. | Check the files that the record names when it repeats. |

## Data

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FRONTIER-3001` | The model state of a Node was not stored (`model.report_failed`) | Low | Its page shows the last state. The database did not answer. | Nothing. |
| `FRONTIER-3002` | A model is loaded (`model.loaded`) | Info | The engine can use it. The record names the model and its version. The engine started or a new model arrived. | Nothing. |
| `FRONTIER-3003` | A model could not read a part of a message (`model.run_failed`) | Medium | The rules still checked it. The model did not. The part has an unusual form, or the memory is full. | Nothing. If it repeats, check the memory of this computer. |
| `FRONTIER-3004` | Messages are checked without the model for them (`model.missing`) | High | The fixed rules still work. Attacks in new words can be missed. No model is installed, or it could not be loaded. | Install the model. In the Console this is done on the page Detection Models. |
| `FRONTIER-3005` | A model could not be loaded (`model.load_failed`) | High | The engine keeps the one it uses. The file is damaged, or the memory is too small. | Check the memory of this computer, then install the model again. |
| `FRONTIER-3006` | A list for the model could not be stored (`model.cache_failed`) | Low | The next start takes longer. The disk is full. | Nothing. |
| `FRONTIER-3007` | New examples for the model were not used (`model.examples_failed`) | Medium | The model works with the ones it has. The examples do not fit to the model. | Nothing. If it repeats, send the code to support. |
| `FRONTIER-3008` | The state of a conversation could not be read or stored (`conversation.state_unavailable`) | Medium | What happens with its messages is set in the policy: stopped or judged alone. The place that keeps the conversations of several gateways does not answer. | Check the connection of this computer to the platform. |
| `FRONTIER-3009` | Names in inspected conversations are not hidden (`inspection.names_not_found`) | Medium | Whoever reads along in such a conversation can read the names of people in it. Each message says so. The engine has no detection model that finds names, or it is too busy to use it. | Install a model for names, in the Console on the page Detection Models, or give the engine more processors. |
| `FRONTIER-3010` | A message is missing in the inspection (`inspection.lost`) | Medium | It was checked, but the person who reads along does not see it. The place that shows it did not answer. | Check the connection of this computer to the platform. |
| `FRONTIER-3011` | Images, recordings and documents cannot be opened (`file_reader.failed`) | High | Each of them is marked as not read. The Security Policy decides whether it goes on. The engine could not start the process that opens files. The memory is full, or a protection of the host stops it. | Check the memory of this computer and what it allows the program to start. |

## Room and load

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FRONTIER-4004` | No copy of the policies could be stored or read (`policy.copy_failed`) | Medium | After a restart the Control Plane must answer before messages are checked. The disk is full or the file is damaged. | Check the disk. |
| `FRONTIER-4005` | The oldest locked conversation was unlocked on this gateway (`conversation.lock_dropped`) | High | There was no room for more locked conversations. Very many conversations are locked. | Release old locks. Look at why so many are locked. |
| `FRONTIER-4007` | The gateway has too many requests at once (`gateway.busy`) | High | New ones are refused and have to come again. More applications use it than it was set up for, or the models answer slowly. | Add another gateway, or raise the limit in the settings. |
| `FRONTIER-4008` | The traffic counted for the license is not safe over a restart (`license.traffic_not_saved`) | Medium | The Node goes on counting. What the Control Plane was not told yet is lost when the Node stops. The disk is full or the folder cannot be written. | Free some room and check the rights of the folder. |
| `FRONTIER-4009` | This Node has too little memory for all threat indicators (`indicators.left_out`) | Medium | It looks for the most severe ones only. The list has grown, or the Node runs beside other programs. | Give the Node more memory, or let old indicators expire sooner. |

## Settings and policies

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FRONTIER-5001` | A Security Policy could not be read or handed out (`policy.unreadable`) | High | Nodes keep the one they have. A newer version saved it, or the database was changed. | Update every Control Plane to the same version. |
| `FRONTIER-5002` | A detection rule was left out (`engine.rule_invalid`) | Medium | All others work. Its pattern is written wrongly. | Correct the rule. |
| `FRONTIER-5004` | New indicators were refused (`indicators.refused`) | Medium | The Node uses the ones it has. One of them does not have a valid form. | Check the newest indicators. |
| `FRONTIER-5005` | The policy in the file on the host is not used (`policy.local_ignored`) | Medium | The policy of the Control Plane applies. Both exist. | Remove the `[policy]` table from the file. |
| `FRONTIER-5006` | The policy in the file on the host could not be read (`policy.local_unreadable`) | High | None of its settings apply. The file has a fault. | Correct the file and restart the Node. |
| `FRONTIER-5007` | A policy could not be used (`policy.refused`) | High | The Node keeps the last good one. A value in it is wrong for this version. | Open the policy, check it and save it again. |
| `FRONTIER-5008` | The Node works with the last policies it had (`policy.copy_used`) | Low | The Control Plane did not answer yet. The Node started without the Control Plane. | Nothing. Check the connection when it lasts. |
| `FRONTIER-5010` | Security Policy added (`security_policy.created`) | Low | It protects nothing until it is published and given to a Node Policy. | Nothing. |
| `FRONTIER-5011` | Security Policy changed (`security_policy.updated`) | Low | Its name or description is different. | Nothing. |
| `FRONTIER-5012` | Draft of a Security Policy saved (`security_policy.draft_saved`) | Info | The rules in use are still the published ones. | Nothing. |
| `FRONTIER-5013` | Draft of a Security Policy discarded (`security_policy.draft_discarded`) | Info | The published rules stay. | Nothing. |
| `FRONTIER-5014` | Security Policy published (`security_policy.published`) | Medium | Every Node it runs on decides by the new rules within seconds. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-5015` | Security Policy switched on (`security_policy.enabled`) | Medium | Its rules decide again. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-5016` | Security Policy switched off (`security_policy.disabled`) | High | Conversations it protected are not checked by it any more. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-5017` | Order of the Security Policies changed (`security_policy.reordered`) | Medium | The first policy that fits a conversation decides. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-5018` | Security Policy removed (`security_policy.deleted`) | Medium | Conversations it protected are checked by the next policy that fits. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-5019` | Earlier version of a Security Policy put into its draft (`security_policy.restored`) | Low | The rules in use are still the published ones, until somebody publishes the draft. | Nothing. |
| `FRONTIER-5020` | Place of a Security Policy changed (`security_policy.runs_on_changed`) | Medium | It protects the apps on the Node Policies named in the record. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-5021` | Data type added (`data_type.created`) | Low | Policies can look for this kind of value. | Nothing. |
| `FRONTIER-5022` | Data type changed (`data_type.updated`) | Low | Policies find other values than before. | Nothing. |
| `FRONTIER-5023` | Data type removed (`data_type.deleted`) | Medium | Policies do not look for this kind of value any more. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-5024` | Allowed values changed (`data_exceptions.updated`) | Medium | The values named in the record are not protected. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-5025` | Detection list added (`detection_library.created`) | Low | Policies can use the patterns on it. | Nothing. |
| `FRONTIER-5026` | Detection list changed (`detection_library.updated`) | Low | When it is in use, Nodes look for the new patterns within seconds. | Nothing. |
| `FRONTIER-5027` | Detection list in use (`detection_library.activated`) | Medium | Nodes look for the patterns of this version. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-5028` | Detection list out of use (`detection_library.deactivated`) | Medium | Nodes do not look for its patterns any more. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-5029` | Detection list removed (`detection_library.deleted`) | Low | Its patterns are gone. | Nothing. |
| `FRONTIER-5030` | Detection model added (`detection_model.published`) | Low | Nodes can use it once it is activated. | Nothing. |
| `FRONTIER-5031` | Detection model in use (`detection_model.activated`) | Medium | Nodes fetch it and decide with it. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-5032` | Detection model removed (`detection_model.removed`) | Low | Nodes do not use it any more. | Nothing. |
| `FRONTIER-5033` | Earlier version of a detection list restored (`detection_library.reverted`) | Low | When it is in use, Nodes look for the earlier patterns within seconds. | Nothing. |

## Access and security

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FRONTIER-6002` | A message that needs an approval was stopped (`approval.not_created`) | Medium | The question could not reach the people who decide. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `FRONTIER-6003` | Conversation read (`inspection.conversation_read`) | Medium | The record names the exchanges a person read. Cards, patient data and names are never shown. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-6004` | Conversation watched live (`inspection.conversation_watched`) | Medium | A person followed a conversation while it was going on. Cards, patient data and names are never shown. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-6005` | Stored conversation deleted (`inspection_session.delete`) | Medium | It cannot be read any more. The decisions made in it stay. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `FRONTIER-6007` | Messages are not checked by this gateway (`gateway.inspection_off`) | Critical | They go to the model and back unread. Inspection is switched off in the settings. | Switch it on when it was not on purpose. |
| `FRONTIER-6008` | Stored conversation kept (`inspection_session.preserve`) | Low | It is not deleted when its time is over. | Nothing. |
| `FRONTIER-6009` | The text a policy was tried on was not deleted at once (`security_policy.sample_kept`) | Medium | It is deleted with the finished commands of the Node. The database did not answer. | Nothing. If it repeats, check the database. |
| `FRONTIER-6010` | The gateway decided about a message or found something (`security.event`) | Medium | The record says what it was. It stands in the log because this program has no other place for it. A program without a platform runs the engine. | Read the code and the sentence in the record. |
| `FRONTIER-6101` | A request was let through (`gateway.request.allowed`) | Info | Nothing in it stood out. The model got it as it was. | Nothing. |
| `FRONTIER-6102` | A request stood out and was let through (`gateway.request.recorded`) | Low | The policy only records such requests. The model got it as it was. | Nothing. |
| `FRONTIER-6103` | A request was slowed down (`gateway.request.slowed`) | Low | The model got it after a pause. | Nothing. |
| `FRONTIER-6104` | Values were hidden from a model (`gateway.request.redacted`) | Low | The request held sensitive values. The model got stand-ins for them. | Nothing. |
| `FRONTIER-6105` | A request went on without tools (`gateway.request.limited`) | Medium | It looked risky. The model could not use tools and had to answer briefly. | Nothing when it is rare. When it repeats for one person or application, look at the conversations. |
| `FRONTIER-6106` | A request got a decoy as its answer (`gateway.request.deceived`) | Medium | The model never saw it. Whoever uses the decoy later can be recognized. | Nothing now. A later use of the decoy shows who it was. |
| `FRONTIER-6107` | A request got the message of the policy as its answer (`gateway.request.answered`) | Medium | The model never saw it. | Nothing when it is rare. When it repeats for one person or application, look at the conversations. |
| `FRONTIER-6108` | A request was not approved (`gateway.request.held`) | Medium | It waited for a person. Nobody approved it in time, or a person refused it. | When the request was wanted, send it again and approve it in time. |
| `FRONTIER-6109` | A request was refused and kept for review (`gateway.request.quarantined`) | High | The model never saw it. | Look at the conversation and decide whether it was an attack. |
| `FRONTIER-6110` | A request was blocked (`gateway.request.blocked`) | High | It broke a rule of the policy. The model never saw it. | When it repeats for one person or address, look at the conversations. |
| `FRONTIER-6201` | An answer was let through (`gateway.answer.allowed`) | Info | Nothing in it stood out. | Nothing. |
| `FRONTIER-6202` | An answer stood out and was let through (`gateway.answer.recorded`) | Low | The policy only records such answers. | Nothing. |
| `FRONTIER-6203` | An answer was slowed down (`gateway.answer.slowed`) | Low | The person got it after a pause. | Nothing. |
| `FRONTIER-6204` | Values were hidden in an answer (`gateway.answer.redacted`) | Low | The answer of the model held sensitive values. The person did not get to see them. | Nothing. |
| `FRONTIER-6205` | An answer was shortened (`gateway.answer.limited`) | Medium | It looked risky. The person got only a part of it. | Nothing when it is rare. When it repeats, look at the conversations and the policy. |
| `FRONTIER-6206` | An answer was replaced by a decoy (`gateway.answer.deceived`) | Medium | The person did not see what the model wrote. | Look at the conversation. The question asked for something the policy guards. |
| `FRONTIER-6207` | An answer was replaced by the message of the policy (`gateway.answer.replaced`) | Medium | The person did not see what the model wrote. | Nothing when it is rare. When it repeats, look at the conversations. |
| `FRONTIER-6208` | An answer was not approved (`gateway.answer.held`) | Medium | It waited for a person. Nobody approved it in time, or a person refused it. | When the answer was wanted, ask again and approve it in time. |
| `FRONTIER-6209` | An answer was held back and kept for review (`gateway.answer.quarantined`) | High | The person did not see it. | Look at the conversation and decide whether the answer may be shown. |
| `FRONTIER-6210` | An answer was blocked (`gateway.answer.blocked`) | High | What the model wrote broke a rule of the policy. The person did not see it. | Look at the conversation and at the rule that blocked it. |
| `FRONTIER-6301` | A conversation was stopped (`gateway.session.tripped`) | High | It became too risky. Its next messages are refused until it is released or the time in the policy is over. | Look at the conversation. Release it when stopping it was a mistake. |
| `FRONTIER-6302` | A message of a stopped conversation was refused (`gateway.session.refused`) | Medium | The conversation was stopped earlier. | Release the conversation when stopping it was a mistake. |
| `FRONTIER-6303` | A conversation turned towards something harmful (`gateway.session.goal_drift`) | High | Its messages lead away from how it began, step by step. | Read the conversation and decide whether it is an attack. |
| `FRONTIER-6401` | A known indicator was seen in AI traffic (`gateway.ioc.match`) | High | A message holds an address, a domain or a file that is known to be harmful. | Find who sent the message and check that host for the indicator. |
| `FRONTIER-6402` | An attack on a model was seen (`gateway.ai_ioc.observed`) | High | A message tries to make the model do what it must not do. The record holds its fingerprint, not its text. | Look at who sent it. When it repeats, block the address or the key. |
| `FRONTIER-6403` | A message was refused because it could not be checked (`gateway.inspection.unavailable`) | High | The part that checks messages did not answer. | Look at the health of the engine that reads the texts, and at its log. |
| `FRONTIER-6404` | A budget of a policy is used up (`gateway.limit.reached`) | Medium | More requests are refused until the time of the budget is over. | Wait for the next time of the budget, or raise the budget in the policy. |
| `FRONTIER-6405` | A decoy was given out (`gateway.honeytoken.issued`) | High | Somebody asked for a secret and got a false one. | Look at who asked. Any later use of the false secret shows who it was. |
| `FRONTIER-6406` | A request without a valid key was refused (`gateway.key.refused`) | Medium | The key is missing, wrong or not for this path. One record a minute stands for all tries of an address. | When it lasts, find the application at that address and give it a valid key. |
| `FRONTIER-6502` | A person chose how a conversation is treated (`node.conversation.directive_set`) | Low | It is stopped or watched from now on, whatever the policy says. The record names the choice. | Nothing. |
| `FRONTIER-6503` | A conversation is treated as usual again (`node.conversation.directive_cleared`) | Info | A person took back the special treatment. The policy decides again. | Nothing. |
| `FRONTIER-6504` | The risk of a conversation was set to zero (`node.session.reset`) | Info | A person released it. It starts again without its history. | Nothing. |
| `FRONTIER-6505` | A stopped conversation goes on (`gateway.session.released`) | Info | It was released in the Console, and this Node took the release over. | Nothing. |
| `FRONTIER-6506` | A person decided about a waiting message (`node.approval.resolved`) | Info | It went on or was refused. The record says which. | Nothing. |
| `FRONTIER-6507` | A person corrected the detection (`node.adaptive.feedback`) | Info | The Node finds texts like this one from now on, or lets them through again. The record says which. | Nothing. |

## Work

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FRONTIER-7002` | The Node fetches a new model (`model.download_started`) | Info | It uses the old one until then. A new model was chosen. | Nothing. |
| `FRONTIER-7003` | A new model is installed (`model.installed`) | Info | The Node uses it now. A new model was chosen. | Nothing. |
| `FRONTIER-7004` | A message waits for a person (`approval.waiting`) | Info | It goes on or is stopped after the decision. A rule asks for an approval. | Open the approvals and decide. |
| `FRONTIER-7005` | A waiting message was decided (`approval.decided`) | Info | The record says how. A person decided, or the time was over. | Nothing. |

## Findings and decisions

| Code | Event | Severity | What it means |
| --- | --- | --- | --- |
| `FRONTIER-8001` | Request of an AI app denied (`approval.denied`) | Medium | A person decided that the app may not do what it asked for. |

## Program fault

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `FRONTIER-9010` | A part of Frontier registered itself wrongly (`program.registration_refused`) | High | The wrong entry was left out. A fault in the program. | Send the code and the part to support. |

---
description: "Look up a code of the Control Plane: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
---

# Control Plane events

Every record of the Control Plane about what happened, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

What people did is on [its own page](control-plane-audit.md).

## Start, stop and update

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CP-1001` | The technologies of this Control Plane are known (`products.registered`) | Info | The Control Plane lists the technologies it contains while it starts. The Control Plane starts. | Nothing. |
| `CP-1002` | The program cannot be stopped in the normal way (`service.signal_failed`) | High | The handler for the stop signal could not be installed. Stopping will cut off running work. The operating system refused the handler. | Restart the service. If it fails again, tell support. |
| `CP-1003` | The service was asked to stop (`service.stop_requested`) | Info | Running work is finished, then the program ends. A person, the service manager or an update stopped it. | Nothing. |
| `CP-1004` | The service was stopped before all work was finished (`service.stop_forced`) | Low | Some requests did not end in the time given and were cut off. A long search, download or upload was still running. | Nothing. Repeat what was cut off. |
| `CP-1005` | A Control Plane instance took the lead (`leader.changed`) | Info | With several instances one of them does the background work. An instance started or stopped, or lost the database. | Nothing. If it changes often, check the connection of the instances to the database. |
| `CP-1006` | The web Console stopped (`console.stopped`) | Info | Nobody can open the Console. The API still works. The Control Plane stops or the Console was switched off. | Nothing. |
| `CP-1007` | The web Console started (`console.started`) | Info | People can open the Console. The Control Plane started. | Nothing. |
| `CP-1008` | The web Console could not start (`console.start_failed`) | High | Nobody can open the Console. The API still works. A file of the Console is missing, its port is in use, or its setting is wrong. | Read the reason in the record. Install the Control Plane again when a file is missing. |
| `CP-1009` | The Control Plane starts (`service.started`) | Info | The program begins to load its parts. The service was started. | Nothing. |
| `CP-1010` | The Control Plane stopped (`service.stopped`) | Info | All work was finished before it ended. The service was stopped. | Nothing. |
| `CP-1011` | The bundled database was not shut down cleanly (`database.cleanup_failed`) | Medium | It repairs itself at the next start. The database was stopped from outside or did not answer. | Nothing. The next start can take longer. |
| `CP-1012` | A task of the start did not finish (`startup.task_failed`) | Medium | The Control Plane runs. The task is repeated at the next start. See the reason in the record. | Restart the Control Plane when the task is needed. Send the code to support if it repeats. |
| `CP-1013` | The database is being brought to this version (`database.updating`) | Info | Tables and columns are added or changed. The Control Plane waits for it. The Control Plane was updated. | Nothing. Do not stop it now. |
| `CP-1014` | The database fits this version (`database.updated`) | Info | All changes are done. The Control Plane starts. | Nothing. |
| `CP-1015` | The bundled database runs (`database.started`) | Info | The Control Plane uses the database it brings with it. The Control Plane starts. | Nothing. |
| `CP-1016` | The bundled database stopped (`database.stopped`) | Info | All data is written. The Control Plane stops. | Nothing. |
| `CP-1059` | The web Console did not stop in the normal way (`console.stop_failed`) | Low | It ends with the Control Plane. The operating system refused to stop it. | Nothing. |
| `CP-1060` | The web Console ended and is started again (`console.restarting`) | Medium | Open pages wait a few seconds. New files of the Console were installed, or it broke. | Nothing. If it repeats, install the Control Plane again. |

## Connection

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CP-2001` | A request to an Indexer failed (`indexer.request_failed`) | Medium | The Control Plane asked an Indexer and got no usable answer. The Indexer is stopped, unreachable or busy, or its certificate is not trusted. | Open the Indexer and check its status. The Control Plane tries again by itself. |
| `CP-2002` | An answer of an Indexer could not be used (`indexer.answer_rejected`) | Medium | The Indexer answered, but the answer was refused, too large, cut off or not readable. Different versions of Control Plane and Indexer, or a connection that broke while the answer arrived. | Check that both have the same version. Repeat the search. |
| `CP-2003` | An address accepts connections (`listener.opened`) | Info | The Control Plane listens on this address. The service started or the address was chosen in the settings. | Nothing. |
| `CP-2004` | A model server does not answer (`model.host_unreachable`) | Low | Vela and other users of the shared models use another server if there is one. The server is stopped, unreachable or its address is wrong. | Check the server on the page Shared models. |
| `CP-2005` | The Control Plane does not reach its database (`database.unreachable`) | Critical | It answers that it is not ready, and a load balancer sends nobody to it. The database is stopped, or the network between them is down. | Start the database and check the connection. |
| `CP-2006` | A Node did not answer a question to its model (`model.node_failed`) | Low | The next Node is asked. The Node is busy, stopped or has no model loaded. | Check the Node if it repeats. |
| `CP-2007` | An address no longer accepts connections (`listener.closed`) | Info | Open requests were finished first. The address was removed in the settings, or the service stops. | Nothing. |
| `CP-2008` | An address cannot be used (`listener.failed`) | Medium | Nobody reaches the Control Plane over this address. The others work. It is tried again. Another program uses the port, the address is not on this host, or it is written wrongly. | Free the port or correct the address on the Network page. |
| `CP-2009` | A Node was not told at once that work waits (`node.notice_failed`) | Low | The Node finds the work when it asks the next time. The database did not pass the notice on. | Nothing. |
| `CP-2010` | Changes are noticed later for a short time (`database.listener_lost`) | Low | The connection that reports changes broke. A new one is opened, and the regular check finds the changes until then. The database was restarted or the network broke. | Nothing. If it repeats, check the connection to the database. |
| `CP-2011` | A Node or Indexer changed its status (`component.status_changed`) | Info | The record names the old and the new status. It started, stopped, lost its connection or came back. | Nothing when it was planned. Otherwise open it and look at its health. |
| `CP-2012` | It is not known if a downloaded version was withdrawn (`update.withdrawals_unknown`) | Low | The versions stay available. PolarStrike Cloud does not answer this question for this kind of key. | Nothing. Withdrawn versions are announced on the release page. |
| `CP-2013` | This Control Plane joined the main one (`federation.joined`) | Info | It reports its state and gets its license from there. It was set up as a member. | Nothing. |
| `CP-2014` | The main Control Plane does not answer (`federation.unreachable`) | Medium | This one works on with the last license it got. The main Control Plane is stopped or the network is down. | Check the connection to the main Control Plane. |
| `CP-2015` | The model of Vela did not answer (`vela.model_failed`) | Medium | The person saw that no answer is possible now. The model server is stopped, busy or refused the key. | Check the server on the page Shared models. |
| `CP-2016` | The usage was not sent to PolarStrike Cloud (`usage.report_failed`) | Low | It is sent again later. No connection to the internet. | Nothing. Check the connection when it lasts. |
| `CP-2017` | A mailbox could not be read (`mail.inbox_failed`) | Medium | New mails are read later. The mail server does not answer or refused the sign-in. | Check the mailbox in the mail settings. |
| `CP-2018` | The test of a mail sender failed (`mail.test_failed`) | Low | No mail was sent. The address, the sign-in or the port is wrong. | Correct the settings of the sender and test again. |
| `CP-2019` | A mail could not be sent (`mail.send_failed`) | Medium | It is tried again. The mail server does not answer or refused the mail. | Check the mail senders. |
| `CP-2021` | A notification could not be delivered (`notification.delivery_failed`) | Medium | It is tried again. It is already in the inbox. The mail server or the integration does not answer. | Check the mail senders and the integrations. |
| `CP-2022` | A secure connection broke (`tls.connection_failed`) | Low | The Node or Indexer connects again. The network broke, or too many connections are open. | Nothing. If it repeats, check the network. |
| `CP-2040` | A page of the Console could not be loaded (`console.request_failed`) | Medium | The person sees an error page. The Console does not answer, or the browser ended the request. | Nothing. If it repeats, restart the Control Plane. |

## Data

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CP-3001` | A stored file cannot be read (`artifact.unavailable`) | Medium | A report, an export or an update file is not on this Control Plane. It was made on another Control Plane instance, removed by hand, or the disk failed. | Create the file again. With several instances use shared storage. |
| `CP-3002` | A file could not be stored (`artifact.write_failed`) | High | A report, an export or an update file was not saved. The disk is full or the folder cannot be written. | Free some room and check the rights of the folder, then repeat the action. |
| `CP-3003` | A request to the database failed (`database.request_failed`) | High | An action of the Control Plane could not be finished. The person saw an error. The database is stopped, overloaded or refused the statement. | Check that the database runs and has room. The reason is in the record. |
| `CP-3004` | An event could not be stored on the Control Plane (`eventstore.write_failed`) | High | The local event store did not take an event. The disk is full or the folder cannot be written. | Free some room and check the rights of the data folder. |
| `CP-3005` | Audit records wait for an Indexer (`audit.delivery_waits`) | Low | The records are safe in the database. They are sent again later. No Indexer takes them right now. | Check the Indexers page. |
| `CP-3006` | The Control Plane could not record its own state (`metrics.record_failed`) | Medium | Its page shows older numbers. The database did not take the record. | Check the database. |
| `CP-3007` | A security event did not reach the open pages (`security.notice_lost`) | Low | The event itself is stored. Open pages show it after a reload. The event is too large for a live notice, or the database did not pass it on. | Nothing. |
| `CP-3008` | An update package was not accepted (`release.package_refused`) | Medium | It is not offered to Nodes and Indexers. Its signature or checksum does not fit, or a file is missing. | Download the package again from PolarStrike. |
| `CP-3009` | Update packages were added (`release.packages_added`) | Info | Nodes and Indexers can be updated with them. The Control Plane brought new packages. | Nothing. |
| `CP-3010` | An update package is not on this instance (`release.package_missing`) | Low | It is fetched from another instance when there is one. It was added on another Control Plane instance. | Nothing. If it stays missing, add the package again. |
| `CP-3011` | The numbers of a Node could not be read (`node.metrics_unavailable`) | Low | The page shows the Node without its newest numbers. The Indexer does not answer or is slow. | Check the Indexer. |
| `CP-3012` | A delivered model could not be added (`model.bundle_refused`) | Medium | Nodes keep the model they have. A file is missing or its checksum does not fit. | Install the models again. |
| `CP-3013` | A new model is ready for the Nodes (`model.bundle_activated`) | Info | Nodes fetch it with their next check. The Control Plane brought a new model. | Nothing. |
| `CP-3014` | A notification is shown as plain text (`notification.content_unreadable`) | Low | Its form is not known to this version. It was made by a newer version. | Nothing. |
| `CP-3015` | Telemetry is stored a little later (`telemetry.delivery_delayed`) | Low | The batch is kept and sent again. The Indexer is slow or busy. | Nothing. If it repeats, check the Indexer. |
| `CP-3016` | Telemetry waits on this Control Plane (`telemetry.delivery_waits`) | Medium | It is safe on the disk and sent when a target takes it. No target answers. | Check the Indexers and the targets on the Telemetry page. |
| `CP-3017` | Telemetry was set aside because it cannot be sent (`telemetry.batch_set_aside`) | High | It stays on the disk and is not sent again by itself. The target refused it for good, or the file is damaged. | Open the Telemetry page, solve the reason and send it again. |
| `CP-3018` | A waiting record could not be read (`telemetry.line_unreadable`) | Medium | It was left out. The others were sent. The program or the host stopped while it was written. | Nothing. |
| `CP-3031` | Waiting telemetry was delivered (`telemetry.delivery_caught_up`) | Info | The Indexes are complete again. The target answers again. | Nothing. |
| `CP-3032` | Audit records wait for the syslog servers (`audit.forwarding_waits`) | Low | The records are safe in the database. They are handed over again in a few seconds. The database did not answer. | Check the database. |

## Room and load

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CP-4001` | Temporary space of a search was not freed (`search.cleanup_failed`) | Low | A finished search still holds space on the disk. It is freed at the next start. The file is in use or the disk does not answer. | Nothing. If it repeats, check the disk. |
| `CP-4002` | A temporary file was left behind (`artifact.cleanup_failed`) | Low | It only takes room on the disk. The file is in use. | Nothing. It is removed later. |
| `CP-4003` | Old events were not removed from the Control Plane (`eventstore.cleanup_failed`) | Low | They take room on the disk until the next try. The file is in use or the disk does not answer. | Nothing. If it repeats, check the disk. |
| `CP-4004` | The rest of a copied update package was left behind (`release.cleanup_failed`) | Low | The package itself is complete. The file is in use or the database did not answer. | Nothing. It is removed later. |
| `CP-4005` | A place for a question to Vela stays taken (`vela.slot_not_freed`) | Low | It is free again after a short time by itself. The database did not answer. | Nothing. |
| `CP-4006` | The old data of this host still takes room (`transfer.cleanup_failed`) | Low | It is removed later. The database or a file is in use. | Nothing. |
| `CP-4007` | The waiting telemetry could not be counted (`telemetry.spool_unreadable`) | Medium | The page shows no number for it. The telemetry itself is safe. The disk does not answer. | Check the disk. |
| `CP-4008` | Sent telemetry was left on the disk (`telemetry.cleanup_failed`) | Low | It is sent once more. The Indexer stores it only once. The file is in use. | Nothing. |
| `CP-4009` | Telemetry could not be kept on the disk (`telemetry.spool_failed`) | Critical | New telemetry can be lost. The disk is full or the folder cannot be written. | Free some room and check the rights of the data folder. |

## Settings and policies

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CP-5001` | A request for approval was refused (`approval.refused`) | Medium | The request does not have the form its kind describes. Nothing was changed. A fault in the program. | Send the code to support. |
| `CP-5002` | A saved setting does not apply yet (`settings.refresh_failed`) | Medium | The setting is stored, but this Control Plane still works with the old one. The part that applies it is missing or refused the value. | Check the value. If it is right, restart the Control Plane. |
| `CP-5003` | A setting waits to be applied everywhere (`settings.rollout_delayed`) | Low | One step of handing out a setting did not work and is repeated. A Node, an Indexer or the database did not answer. | Nothing. If it lasts, check the status of the Nodes and Indexers. |
| `CP-5004` | The saved configuration is in use (`settings.applied`) | Info | The running Control Plane took over the saved settings. Someone saved a setting. | Nothing. |
| `CP-5005` | The chosen addresses could not be read or reported (`listener.addresses_failed`) | Medium | The addresses of the configuration file stay in use. The database did not answer. | Check the database, then save the addresses again. |
| `CP-5006` | Work across tenants is limited (`database.trusted_role_missing`) | Low | No database role for work across tenants is set, so such work fails. `database.trusted_url` is empty. | Set it in the configuration file and restart the Control Plane. |
| `CP-5007` | A kind of approval is missing in the inbox (`approval.kind_unavailable`) | Medium | People do not see requests of this kind. The part that owns it did not answer. | Open the page of the technology directly. If it lasts, tell support. |
| `CP-5008` | The web Console uses the saved settings (`console.settings_applied`) | Info | The change applies without a restart. Someone saved a setting of the Console. | Nothing. |
| `CP-5009` | Signed licenses cannot be imported (`license.key_missing`) | Medium | This build contains no key to check them with. It is not a release build. | Install a released version. |
| `CP-5010` | The state of the license is not known (`license.state_unavailable`) | High | Technologies stay closed until it is known. Sign-in and recovery work. The database did not answer or the stored license is damaged. | Check the database, then import the license again on the Licensing page. |
| `CP-5011` | The built-in roles were brought up to date (`roles.updated`) | Info | Old built-in roles were replaced by the ones of this version. The Control Plane was updated. | Nothing. |
| `CP-5012` | The database has something this version does not know (`database.unknown_object`) | Low | It was left as it is. It was added by hand or by a newer version. | Nothing when you added it. Otherwise check who changed the database. |
| `CP-5013` | A Node was not told at once about its new policy (`policy.notice_failed`) | Low | The Node finds the new policy with its next check. The command could not be stored. | Nothing. |
| `CP-5014` | This Control Plane cannot join the main one (`federation.settings_missing`) | Medium | Its name or its address is not set. `deployment.name` or `primary_base_url` is empty. | Set both and restart the Control Plane. |
| `CP-5015` | The members get no new license state (`federation.license_unavailable`) | High | They work on with the last one they got. The license of the main Control Plane could not be read. | Check the Licensing page of the main Control Plane. |
| `CP-5016` | The folder with the delivered models was not found (`model.folder_missing`) | Medium | Nodes get no models from this Control Plane. The path in the settings is wrong or the folder was removed. | Correct the path or install the models again. |
| `CP-5017` | A setting in the configuration file has no effect any more (`settings.unused`) | Low | It is ignored. The setting belongs to an older version. | Remove it from the file. |
| `CP-5018` | An Index belongs to no technology (`usage.index_unassigned`) | Low | Its data is stored but not shown in the usage of a technology. It was created outside the technologies. | Nothing. |
| `CP-5019` | An imported license applies a little later (`license.apply_delayed`) | Low | It is stored and is applied with the next check. The database was slow. | Nothing. |
| `CP-5020` | The license counts something this version does not know (`license.unknown_meter`) | Low | It is stored and ignored. The license is newer than the Control Plane. | Update the Control Plane. |
| `CP-5021` | The license of the main Control Plane applies here (`license.received`) | Info | This member uses the license it got. The main Control Plane sent it. | Nothing. |
| `CP-5022` | The identity of this host could not be read (`license.machine_unknown`) | High | Licenses that are bound to the host do not apply. The program has no right to read it, or the host was copied. | Check the rights of the service account. |
| `CP-5023` | The license state of a technology changed (`license.product_changed`) | Info | The record names the old and the new state. A license was imported, started, ended or was extended. | Nothing when it was planned. |
| `CP-5024` | The trial could not be checked (`license.trial_unavailable`) | Medium | Technologies of the trial stay closed until it is known. The database did not answer, or the stored start of the trial is missing. | Check the database and restart the Control Plane. |
| `CP-5025` | The license belongs to another host now (`license.moved_away`) | Medium | Technologies are closed here. The license was moved and the time to finish it is over. | Use the new host. Import a license here to use this one again. |
| `CP-5026` | A webhook has no key (`webhook.secret_missing`) | Medium | Nothing was sent to it. Its secret was removed or cannot be read. | Set the secret of the webhook again. |
| `CP-5027` | An integration has no key (`integration.secret_missing`) | Medium | Nothing was sent to it. Its secret was removed or cannot be read. | Set the secret of the integration again. |
| `CP-5028` | Policies get no quantum-safe signature (`signing.quantum_unavailable`) | Low | They keep their normal signature. This build contains only certified cryptography. | Nothing. Remove the key from the settings. |
| `CP-5142` | The public address of the Console is wrong (`console.address_invalid`) | High | Nobody can open the Console. The setting server.public_base_url is no valid web address. | Correct the address in the configuration of the Control Plane. |

## Access and security

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CP-6001` | The secure connection to the Indexers could not be prepared (`indexer.client_failed`) | High | Without it the Control Plane reaches no Indexer. A certificate or key of the Control Plane is missing, expired or damaged. | Check the certificates of the Control Plane on the Certificates page. |
| `CP-6002` | An approval no longer matches what was asked (`approval.altered`) | Critical | The stored request was changed after it was made. It was refused. Someone or something changed the database directly. | Look in the Audit trail for the request and check who can write to the database. |
| `CP-6003` | An audit record could not be written (`audit.write_failed`) | High | The action named in the record is missing in the Audit trail. Most actions are refused without their record. The record does not have the described form, or the database did not take it. | Check the database. If it runs, send the code to support. |
| `CP-6004` | The audit trail was changed (`audit.chain_broken`) | Critical | A record does not fit to the one before it. The export was refused. A record was changed or removed in the database. | Treat it as a security incident. The record names the first place that does not fit. |
| `CP-6005` | Stored secrets were encrypted with the new key (`secrets.rewrapped`) | Info | All secrets use the active key now. The wrapping key was changed. | Nothing. |
| `CP-6006` | The list of trusted certificates was renewed (`trust.bundle_published`) | Info | Nodes and Indexers that join from now on get the new list. The others keep the old one. The certificate authority changed. | If you replaced the certificate authority, let every Node and Indexer join again. |
| `CP-6007` | Nodes can connect without encryption (`listener.unprotected`) | High | The address for Nodes and Indexers also answers without TLS. `security.allow_plaintext_mesh_endpoints` is on. | Switch it off as soon as all Nodes use TLS. |
| `CP-6008` | A request was refused because this instance does not do this work (`route.refused`) | Low | The request came to an instance that was set up for something else. A load balancer sends requests to the wrong instance. | Check the addresses in the load balancer. |
| `CP-6009` | The operating system gave no random numbers (`crypto.random_failed`) | High | Without them no key, token or code can be made. The action was refused. The random source of the host does not work. | Restart the host. If it comes back, check the operating system. |
| `CP-6010` | A certificate was used for something it is not made for (`certificate.misused`) | High | The caller has a valid certificate, but of another kind. The request was refused. A wrong certificate was installed, or someone uses a stolen one. | Find the Node or Indexer named in the record. If nobody knows it, revoke the certificate. |
| `CP-6011` | A used session token was used again (`session.token_reused`) | High | The session was ended at once. The person has to sign in again. Two copies of a browser profile, or someone copied the token. | Ask the person. If they did not do it, reset their password and look at their activity. |
| `CP-6012` | A permission could not be checked (`permission.check_failed`) | High | The action was refused, because nothing is allowed without a check. The database did not answer. | Check the database. |
| `CP-6013` | A passkey was not accepted (`signin.passkey_refused`) | Info | The person was not signed in with it. The passkey belongs to another address, was removed, or the check was cancelled. | Nothing. Many of them for one person are worth a look. |
| `CP-6014` | A role was taken from someone who belongs to no tenant (`role.assignment_removed`) | Low | The role reached the whole platform. The holder does not exist in any tenant. The holder was deleted, or the assignment is from an old version. | Give the role again when it is still needed. |
| `CP-6015` | Some tables have no rule that keeps tenants apart (`database.protection_missing`) | High | Their rows could be read across tenants by a fault in the program. A fault in the program. | Send the code to support. |
| `CP-6016` | A policy could not be signed (`policy.signing_failed`) | High | Nodes do not take it and keep the one they have. The signing key is missing or damaged. | Check the signing keys of the Control Plane. |
| `CP-6017` | No certificate for the main Control Plane (`federation.certificate_failed`) | High | Without it the two cannot talk. The certificate authority of this Control Plane refused. | Check the Certificates page. |
| `CP-6018` | A stored address of the main Control Plane was not trusted (`federation.address_refused`) | Medium | The address given at the start is used again. The stored entry is old or was changed. | Nothing. Check the addresses when the connection fails. |
| `CP-6019` | The AI gateway stopped a question to Vela (`vela.request_blocked`) | Low | The person was told. A rule of the gateway found something that may not be sent to the model. | Look up the request in the gateway when it was harmless. |
| `CP-6020` | Data held text that gives orders to the model (`vela.instruction_found`) | Medium | Vela was told to treat it as data only. Someone wrote such text into a log, a name or a document on purpose, or it is a test. | Look at the record the tool read and find out who wrote it. |
| `CP-6021` | The keys that check licenses cannot be read (`license.keys_invalid`) | High | No license can be imported. The program files are damaged. | Install the Control Plane again. |
| `CP-6022` | The keys that check licenses were renewed (`license.keys_installed`) | Info | New licenses can be checked. A newer list of keys was installed. | Nothing. |
| `CP-6023` | The clock of the host was set back (`license.clock_moved_back`) | High | The license counts the time from the latest time it saw. Someone changed the clock, or the host has no time server. | Set the right time and use a time server. |
| `CP-6024` | A stored license could not be verified (`license.invalid`) | High | It does not count until it is valid again. The license was changed, or it was made for another host. | Import the original license file again. |
| `CP-6025` | A picture for a notification was refused (`notification.image_refused`) | Info | The file is a document that can run code, not a picture. Someone chose an SVG or HTML file. | Use a PNG or JPEG file. |
| `CP-6026` | A stored picture was changed (`notification.image_altered`) | High | It is not shown any more. Someone or something changed the file in the storage. | Find out who can write to the storage, then upload the picture again. |
| `CP-6027` | A key was made (`secrets.created`) | Info | The Control Plane made a key it needs and stored it encrypted. The Control Plane started for the first time. | Nothing. Include it in the backup of the Control Plane. |
| `CP-6028` | The key that protects all secrets cannot be read (`secrets.master_key_missing`) | Critical | Stored secrets cannot be opened. Integrations, mail and signing do not work. The key file was removed, or the service has no right to read it. | Restore the key from the backup. Do not make a new one. |
| `CP-6029` | A certificate waits for its second signature (`certificate.attestation_waits`) | Low | It is valid with the first one. It is tried again. The quantum-safe key could not be used. | Nothing. |
| `CP-6030` | It is not known if a certificate was given out (`certificate.result_unknown`) | High | The request is kept, so that the same certificate is given again. The database did not answer at the last step. | Check the database. If a Node does not connect, enroll it again. |
| `CP-6031` | A request for a certificate was refused (`certificate.request_refused`) | Medium | No certificate was given out. The request is damaged or asks for a name it may not have. | Enroll the Node or Indexer again. |
| `CP-6032` | A member Control Plane got no certificate authority (`certificate.member_failed`) | High | It cannot give certificates to its Nodes. The certificate authority of this Control Plane refused. | Check the Certificates page, then add the member again. |
| `CP-6033` | A signing key changed its state (`signing.key_changed`) | Info | The record names the key and its new state. A person or the planned change of keys did it. | Nothing. |
| `CP-6034` | A signing key was revoked (`signing.key_revoked`) | Low | Nothing signed with it is accepted any more. A person revoked it. | Check that a new key is active. |
| `CP-6035` | The right to sign for a purpose changed (`signing.purpose_changed`) | Info | The record names the service and the purpose. A person gave it or took it away. | Nothing. |
| `CP-6036` | A service asked for a signature it may not have (`signing.refused`) | Medium | Nothing was signed. The service has no right for this purpose. | Give the right when it is wanted. Otherwise look at the service. |
| `CP-6037` | A stored signing key is damaged (`signing.key_invalid`) | High | Nothing can be signed with it. The database was changed or restored only in part. | Make a new signing key. |
| `CP-6038` | An audit record could not be saved (`audit.not_written`) | High | Somebody changed something and the audit trail does not show it. The change itself was made. The database refused the record or did not answer. | Check the database, and note the change named here by hand. |
| `CP-6178` | An export of the audit trail was not recorded (`audit.export_not_recorded`) | High | The export stops, so nothing leaves without a record. The database did not answer. | Check the database, then start the export again. |
| `CP-6179` | An idle session could not be ended (`session.end_failed`) | Medium | Its requests are refused, but it is still in the list of sessions. The database did not answer. | End the session in the list by hand. |
| `CP-6180` | An API key was used from an address that is not allowed (`api_key.address_refused`) | Medium | The request was refused. The program moved to another host, or somebody else has the key. | Add the address to the key when it is yours. Replace the key when it is not. |
| `CP-6181` | Somebody used an API key that is a trap (`api_key.trap_used`) | Critical | No real data was given. Somebody looked where the key was hidden. The key was found by someone who should not be there. | Treat the place where the key was hidden as broken into. |
| `CP-6182` | Another Control Plane joined (`control_plane.joined`) | Info | It serves the same tenants and data. Somebody used a token for joining. | Nothing. If nobody did, remove it and replace the tokens. |

## Work

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CP-7001` | A part of a tenant was not deleted (`tenant.deletion_failed`) | Medium | The deletion goes on with the other parts and repeats this one. The part is in use, or its Indexer does not answer. | Open the deletion on the Tenants page and repeat it when the reason is solved. |
| `CP-7002` | A stored audit export is not readable (`audit.export_unreadable`) | Medium | The export is shown without this part, or left out. It was written by a newer version, or the database was changed. | Create the export again. |
| `CP-7003` | An audit export failed (`audit.export_failed`) | Medium | The export is tried again a few times and then marked as failed. The database or the storage for exports did not answer. | Open the export on the Audit trail page and repeat it. |
| `CP-7004` | Commands for Nodes ran out of time (`node.commands_expired`) | Info | Nodes did not fetch them in time. Some were queued again. The Nodes were offline. | Nothing. Repeat a command that is still needed. |
| `CP-7005` | A message was not sent because it is incomplete (`mail.refused`) | Medium | The part that asked for the message gave wrong values. A fault in the program. | Send the code to support. |
| `CP-7006` | The people for a notification could not be found (`notification.recipients_failed`) | Medium | The notification did not reach the members of a role. The database did not answer. | Check the database. The notification is in the inbox of the others. |
| `CP-7007` | A Node was not asked to delete the data of a tenant (`tenant.erasure_waits`) | Low | It is asked again. Until then the Node keeps its local data. The Node is offline or refused the command. | Bring the Node online, or remove it when it no longer exists. |
| `CP-7008` | A failed approval could not be undone completely (`approval.undo_failed`) | Medium | The database ends the open change by itself. The connection to the database broke. | Check the state of the request in the Approvals page. |
| `CP-7009` | The directory was not synchronized (`directory.sync_failed`) | Medium | People and groups stay as they were. The database did not confirm the change. | Repeat the synchronization on the Identity providers page. |
| `CP-7010` | An action Vela tried for a person was refused (`vela.action_refused`) | Info | Nothing was changed. Vela tells the person. The person has no permission for it, or a value was wrong. | Nothing. |
| `CP-7011` | The Control Plane works with the data of the old host (`transfer.completed`) | Low | The copy was switched on during this start. The license was moved to this host. | Check that everything is there, then remove the old host. |
| `CP-7012` | The data of the old host could not be switched on (`transfer.failed`) | High | The Control Plane starts with the data it had before. The copy was not complete or the database refused it. | Read the reason and repeat the transfer. The old host still has all data. |
| `CP-7013` | A mail about an account was not sent (`account.mail_failed`) | Medium | The person waits for a link that did not arrive. No mail sender is set up, or the mail server refused the mail. | Check the mail senders, then send the link again. |
| `CP-7014` | Old commands of a Node could not be closed yet (`node.commands_waiting`) | Low | It is tried again with the next round. The database did not answer. | Nothing. If it repeats, check the database. |
| `CP-7015` | A notification could not be created (`notification.not_created`) | Medium | Nobody was told about the event named in the record. The database did not answer. | Check the database and the page the notification is about. |
| `CP-7016` | The progress of an update is shown later (`update.progress_waits`) | Low | The update goes on. Its progress could not be stored yet. The database did not answer. | Nothing. |
| `CP-7017` | An update package could not be downloaded (`update.download_failed`) | Medium | The other packages are still downloaded. It is tried again later. The download server is not reachable, or the disk is full. | Check the connection to the internet and the free room. |
| `CP-7018` | An update package is being downloaded (`update.download_started`) | Info | It is checked before it is offered. A new version was released. | Nothing. |
| `CP-7019` | An update waits (`update.rollout_delayed`) | Medium | The next step could not be done. It is tried again. The database or a Node did not answer. | Open the update and look at its state when this lasts. |
| `CP-7020` | The update of a Control Plane failed (`update.failed`) | High | The instance keeps the version it had. See the reason in the record. | Solve the reason and start the update again. |
| `CP-7021` | The Control Plane is being updated (`update.installing`) | Info | It finishes its open work, then starts with the new version. An update was started. | Nothing. |
| `CP-7022` | The report to the main Control Plane misses a part (`federation.report_incomplete`) | Low | The main Control Plane keeps the last numbers of this part. The part took too long or did not answer. | Nothing. If it repeats, check the database of this Control Plane. |
| `CP-7023` | The main Control Plane did not take the usage numbers (`federation.report_refused`) | Low | It keeps the last ones. Its version is different, or the numbers are older than the ones it has. | Update both to the same version when it lasts. |
| `CP-7024` | A technology needs a person to choose where its data lives (`federation.recovery_needed`) | High | No member can take over by itself. The member that held the technology is gone, and no other has all its data. | Open the Control Planes page and choose the member. |
| `CP-7025` | Another member took over technologies (`federation.failover_done`) | Low | Work goes on there. A member stopped answering. | Bring the lost member back. |
| `CP-7026` | No other member could take over (`federation.failover_failed`) | High | The technologies of the lost member do not work. The database did not answer, or no member fits. | Bring the lost member back. |
| `CP-7027` | The ingest numbers of some days are still missing (`federation.usage_incomplete`) | Low | They are asked for again with the next report. The member was busy or the Indexer did not answer. | Nothing. |
| `CP-7028` | Interrupted jobs were taken up again (`job.recovered`) | Low | They run again or are marked as failed. The Control Plane was stopped while they ran. | Nothing. |
| `CP-7029` | The list of jobs could not be read (`job.queue_failed`) | Medium | Jobs start later. The database did not answer. | Check the database. |
| `CP-7030` | The result of a job could not be stored (`job.result_lost`) | High | The job is run again when its time is over. The database did not answer. | Check the database, then the job. |
| `CP-7031` | A job failed (`job.failed`) | Medium | It is tried again as often as its kind allows. See the reason in the record. | Open the job and solve the reason. |
| `CP-7032` | A use of a knowledge base was not counted (`knowledge.usage_not_recorded`) | Low | The answer was given. Only the count is missing. The database did not answer. | Nothing. |
| `CP-7033` | An answer of Vela was not recorded (`vela.run_not_recorded`) | Medium | The person got the answer. It is missing in the list of runs. The database did not answer. | Check the database. |
| `CP-7034` | Vela could not shorten a long conversation (`vela.summary_failed`) | Low | The conversation goes on with its older part left out. The model gave no answer. | Nothing. Start a new conversation when answers get worse. |
| `CP-7035` | Vela answers without looking things up (`vela.tools_unavailable`) | Medium | It could not load its list of tools. A technology did not answer. | Ask again. If it lasts, check the technologies on the status page. |
| `CP-7036` | The ingest of a day is not settled yet (`usage.day_open`) | Low | It is tried again. The numbers of that day can still change. An Indexer did not answer. | Nothing. If it lasts, check the Indexers. |
| `CP-7037` | The list of Indexes for each technology is not renewed yet (`usage.assignment_delayed`) | Low | The last list is used. The database did not answer. | Nothing. |
| `CP-7038` | The usage of the license is not complete right now (`license.usage_incomplete`) | Low | The page shows the last complete numbers. A part did not answer in time. | Nothing. |
| `CP-7039` | The move of the data is finished (`transfer.finished`) | Info | The copies were removed. The new host works with the data of the old one. | Nothing. |
| `CP-7040` | The copy from the old host stopped (`transfer.interrupted`) | Medium | It goes on where it stopped, unless the record says that it gave up. The connection broke, or the old host is stopped. | Keep the old host running and check the connection. |
| `CP-7041` | The data of the old host is copied (`transfer.copied`) | Info | It is used after the next start. The license was moved to this host. | Restart the Control Plane when it fits. |
| `CP-7042` | The moved data is used after a restart (`transfer.restart_needed`) | Medium | The Control Plane could not restart itself. It was not started as a service. | Restart the Control Plane. |
| `CP-7043` | A mail could not be put in line for sending (`mail.not_queued`) | Medium | The person does not get it. The database did not answer. | Check the database and repeat the action. |
| `CP-7044` | A received mail could not be read (`mail.set_aside`) | Medium | It was set aside and changes nothing. It is damaged, or it was encrypted with a key that is gone. | Ask the sender to write again. |
| `CP-7045` | The action of a notification did not finish (`notification.action_failed`) | Medium | The person can press the button again. The action took too long, or the database did not answer. | Open the page the notification is about and check the state. |
| `CP-7046` | A webhook could not be served (`webhook.failed`) | Medium | The receiver may miss an event. The database did not answer. | Check the database and the history of the webhook. |
| `CP-7047` | Something could not be sent to an integration (`integration.delivery_failed`) | Medium | It is tried again with the next round. The database or the integration did not answer. | Check the integration with its test. |
| `CP-7048` | A notification was not sent because its target changed (`integration.target_changed`) | Low | The notification stays in the inbox. The integration was changed or removed after the notification was made. | Nothing. |
| `CP-7049` | A ticket could not be closed (`ticket.close_failed`) | Medium | The alert is closed, the ticket in the other system is still open. The other system does not answer, or the ticket is gone. | Close the ticket there by hand or check the integration. |
| `CP-7050` | The other system was asked to close a ticket (`ticket.close_sent`) | Info | The record says if it did. The alert behind the ticket was closed. | Nothing. |
| `CP-7051` | A notice about the license is sent later (`license.notice_delayed`) | Low | It is tried again. The database did not answer. | Nothing. |
| `CP-7067` | A background task failed for one tenant (`worker.tenant_failed`) | Medium | The other tenants are served. It is tried again with the next round. See the reason in the record. | Nothing. If it repeats, solve the reason. |
| `CP-7068` | A background task failed (`worker.failed`) | Medium | It is tried again with the next round. See the reason in the record. | Nothing. If it repeats, solve the reason. |
| `CP-7069` | Vela answered (`vela.answered`) | Info | A person asked and got an answer. The record holds the tools that were used, the time and the tokens. | Nothing. |
| `CP-7070` | Vela gave no answer (`vela.not_answered`) | Low | The person saw why. The record holds the reason. | Check the model server when it repeats. |
| `CP-7071` | Question to Vela stopped (`vela.stopped`) | Info | The person stopped it or closed the page before the answer was there. | Nothing. |

## Program fault

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CP-9010` | A part of the Control Plane is not connected (`program.part_missing`) | High | A function was called before the part that provides it was connected. The call was refused. A fault in the program, not in the settings. | Restart the Control Plane. If it comes back, send the code and the time to support. |
| `CP-9011` | A part registered itself wrongly (`program.registration_refused`) | High | Two parts of the program describe the same thing differently, or one describes itself incompletely. The wrong entry was left out. A fault in the program. | Send the code and the part to support. The rest of the Control Plane works. |
| `CP-9012` | A part registered itself twice (`program.registered_twice`) | Low | The second registration was ignored, the first one stays. A fault in the program. | Nothing. Tell support when it appears after an update. |
| `CP-9013` | A request failed because of a fault in the Control Plane (`request.failed`) | High | The person saw an error. Nothing was changed. A fault in the program. | Send the code and the correlation id to support. |
| `CP-9014` | An event was refused by the local event store (`eventstore.rejected`) | Medium | The event does not have the form its part described. A fault in the program. | Send the code to support. |
| `CP-9015` | A record could not be checked and was not saved (`program.extension_failed`) | Medium | The record carries extra values of a technology, and the check of these values broke. A fault in the program. | Send the code to support. |
| `CP-9016` | A step of the first setup could not be done (`onboarding.step_failed`) | Medium | The setup stops at this step. A fault in the program. | Send the code and the step to support. |
| `CP-9017` | A policy change ended in a state nobody expected (`policy.result_unexpected`) | High | The person saw an error. The policy may have a new version that is not handed out. A fault in the program. | Open the policy and check its newest version. Send the code to support. |
| `CP-9018` | The record of a change cannot be read (`change.record_invalid`) | High | The change was not repeated, so nothing is done twice. The record was changed in the database, or a fault in the program. | Check the object that was changed. Send the code to support. |
| `CP-9019` | A job without a tenant was refused (`job.refused`) | Medium | It did not run. A fault in the program. | Send the code to support. |
| `CP-9020` | A button of a notification does nothing (`notification.action_unknown`) | Medium | Nobody serves the action behind it. The technology is not installed, or the notification is from an older version. | Open the page the notification is about. |
| `CP-9021` | A link was removed from a notification (`notification.link_removed`) | Low | The notification was sent without it. The address is not in the list of allowed addresses, or it is written wrongly. | Add the address to `notifications.external_link_hosts` when it is wanted. |
| `CP-9022` | A notification was not created (`notification.refused`) | High | Its content breaks the rules for notifications. Nobody was told. A fault in the program. | Send the code to support. |
| `CP-9023` | The settings of a mail sender do not fit together (`mail.sender_invalid`) | Medium | It is not used. The database was changed, or a fault in the program. | Save the mail sender again. |
| `CP-9024` | A background task broke and was started again (`worker.broken`) | High | Its work of this round is missing. The next round does it. A fault in the program. | Send the code and the record to support. |

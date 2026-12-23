---
description: "Look up a code of Nodes: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
---

# Node events

Every record of Nodes about what happened, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

## Start, stop and update

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-1001` | The Node starts (`service.starting`) | Info | It read its settings and begins to load its parts. The service was started. | Nothing. |
| `NODE-1002` | The Node runs (`service.started`) | Info | All its work has begun. The Node started. | Nothing. |
| `NODE-1003` | The Node was asked to stop (`service.stop_requested`) | Info | It finishes open work, then ends. A person, the service manager or an update stopped it. | Nothing. |
| `NODE-1004` | The Node cannot be stopped in the normal way (`service.signal_failed`) | High | The handler for the stop signal could not be installed. Stopping will cut off running work. The operating system refused the handler. | Restart the service. If it fails again, tell support. |
| `NODE-1006` | A task of the Node broke and was started again (`task.restarted`) | High | The Node stayed up. The work of this task paused for a moment. A fault in the program. | Send the code and the task to support when it repeats. |
| `NODE-1007` | A part of the Node ended and was started again (`capability.restarted`) | Low | Its work paused for a moment. The rest of the Node went on. The part lost something it needs, such as a port or a connection. | Nothing. If it repeats, look at the records before this one. |
| `NODE-1008` | The Node stopped (`service.stopped`) | Info | All its work is finished. It was asked to stop. | Nothing. |
| `NODE-1009` | The Node stopped because of an error (`service.stopped_by_error`) | Critical | It does no work until it runs again. The error in the record: most often wrong settings, a lost identity or a missing file. | Put right what the error names. The service manager starts the Node again. |
| `NODE-1010` | A technology of the Node stopped (`product.stopped`) | High | Its work is not done here until it is started again. The Node tries it. A fault in the program, or a port or file it needs is missing. | Look at the records before this one. Send the code to support when it repeats. |

## Connection

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-2001` | An address accepts connections (`listener.opened`) | Info | Other parts can reach the Node here. The Node started or the address was changed in the policy. | Nothing. |
| `NODE-2002` | An address no longer accepts connections (`listener.closed`) | Info | The Node answers on its new address. The address was changed in the policy. | Nothing. |
| `NODE-2003` | An address cannot be used (`listener.failed`) | High | Nobody reaches the Node over it. Another program uses the port, or the address is not on this host. | Free the port or choose another address in the policy. |
| `NODE-2004` | An old address was not closed cleanly (`listener.close_failed`) | Low | Some requests were cut off. They did not end in time. | Nothing. |
| `NODE-2005` | Telemetry goes to another address (`telemetry.route_changed`) | Info | The Node uses the saved address. The address was changed in the policy. | Nothing. |
| `NODE-2006` | An Indexer did not take telemetry (`telemetry.target_failed`) | Medium | The next one is tried. Nothing is lost. It is stopped, busy or not reachable. | Check the Indexer when it lasts. |
| `NODE-2007` | No Indexer takes telemetry (`telemetry.unreachable`) | High | It waits on this Node and is sent later. All Indexers are stopped or not reachable. | Check the Indexers and the network. |
| `NODE-2008` | The list of Indexers could not be renewed (`telemetry.routes_outdated`) | Medium | The Node uses the last list. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `NODE-2009` | Commands could not be fetched (`command.fetch_failed`) | Medium | The Node works on with its policy. Commands wait. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `NODE-2010` | The policy could not be fetched (`policy.fetch_failed`) | Medium | The Node works on with the last one. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `NODE-2011` | The addresses of the Control Plane could not be renewed (`control_plane.list_outdated`) | Low | The Node uses the ones it has. The Control Plane does not answer. | Nothing. Check the connection when it lasts. |
| `NODE-2012` | The Node cannot report that it is alive (`heartbeat.failed`) | Medium | The Control Plane shows it as offline after a while. The Node works on. The Control Plane is stopped or not reachable. | Check the connection to the Control Plane. |
| `NODE-2013` | A service the Node needs answers again (`dependency.recovered`) | Info | Requests go to it again. The service is back. | Nothing. |
| `NODE-2014` | A service the Node needs does not answer (`dependency.paused`) | Medium | Requests to it fail at once for a short time, then one is tried. The service is stopped, busy or not reachable. | Check the service named in the record. |
| `NODE-2015` | Telemetry waits until the Node knows an Indexer of its Index (`telemetry.placement_unknown`) | Low | It waits on this Node and is sent as soon as the Node knows one. The Node has just started and has not received where its Indexes are yet, or the Index has no Indexer. | Nothing after a start. If it lasts, give the Index an Indexer. |

## Data

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-3001` | The model runtime is ready (`model.runtime_ready`) | Info | Models can run on this Node. The Node starts. | Nothing. |
| `NODE-3002` | Models cannot run on this Node (`model.runtime_failed`) | High | Work that needs a model is not done here. The runtime library is missing or does not fit this version. | Install the Node again. |
| `NODE-3003` | The Node chose what its models run on (`model.device_chosen`) | Info | The record names the processor or graphics card. The Node starts. | Nothing. |
| `NODE-3004` | No graphics card for the models (`model.gpu_missing`) | Medium | They run on the processor and are slower, or not at all when a card is required. The host has no card, or its driver is missing. | Install the driver, or choose the processor in the policy. |
| `NODE-3005` | Waiting telemetry was found after the start (`spool.recovered`) | Info | It is sent now. The Node was stopped before all of it was sent. | Nothing. |
| `NODE-3006` | A waiting record could not be read or written (`spool.line_unreadable`) | Medium | It was left out. The host stopped while it was written. | Nothing. |
| `NODE-3007` | An Indexer refused telemetry for good (`telemetry.batch_refused`) | High | These records are not stored. Their form does not fit the Index, or they are too large. | Look at the reason in the Indexer. Correct the pipeline or the Index. |
| `NODE-3008` | Waiting telemetry is not sent completely yet (`telemetry.delivery_delayed`) | Low | The rest is sent with the next try. The Indexer is busy or a file does not answer. | Nothing. If it lasts, check the Indexer. |

## Room and load

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-4001` | Waiting telemetry is kept only in memory (`spool.unavailable`) | High | It is lost when the Node stops. The folder for waiting telemetry cannot be written. | Free some room and check the rights of the folder. |
| `NODE-4002` | A file of sent telemetry was left behind (`spool.cleanup_failed`) | Medium | It only takes room. Nothing is stored twice. The file is in use or the disk does not answer. | Nothing. If it repeats, check the disk. |
| `NODE-4003` | Telemetry could not be kept on the disk (`spool.write_failed`) | High | The source is read again later when it can be. Other telemetry is lost. The disk is full or does not answer. | Free some room and check the disk. |
| `NODE-4004` | Telemetry was lost (`spool.records_lost`) | Critical | There was no room for it any more. No Indexer was reachable for a long time, and the space for waiting telemetry is full. | Bring the Indexer back. Give the Node more space for waiting telemetry in its policy. |

## Settings and policies

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-5001` | The Node uses its policy (`policy.applied`) | Info | The record names the version. The policy was changed or the Node started. | Nothing. |
| `NODE-5002` | A policy could not be used (`policy.refused`) | High | The Node keeps the last good one. A value in it is wrong for this Node or this version. | Correct the value named in the record and save the policy again. |
| `NODE-5003` | A changed policy does not apply completely yet (`policy.apply_delayed`) | Medium | The Node tries again. A technology of the Node did not take its part. | Nothing. If it lasts, look at the records before this one. |
| `NODE-5101` | The Node read its settings again (`node.reload`) | Info | Somebody asked for it. The Node uses the newest settings from now on, and takes new requests again. | Nothing. |
| `NODE-5102` | The Node is ready to restart (`node.restart.prepared`) | Low | Somebody asked for a restart. Open requests are finished and the Node restarts next. | Nothing. |
| `NODE-5103` | The Node takes no new requests (`node.drain`) | Low | Somebody asked for it. Open requests are finished. New ones are refused until the settings are read again. | Nothing. |
| `NODE-5104` | An update lies ready on the Node (`node.update.staged`) | Info | The new version was checked and unpacked. It starts with the next restart. | Nothing. |
| `NODE-5105` | The Node uses new settings (`node.config.applied`) | Info | Its Node Policy or its place in the platform changed. | Nothing. |
| `NODE-5106` | The Node returned to its kept settings (`node.config.recovered`) | Low | It could not use the newest ones, or its settings file was changed on the host and was put back. | Nothing. |
| `NODE-5107` | New settings were taken back (`node.config.rollback`) | High | The Node could not work with them and uses the last good ones again. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `NODE-5108` | New settings were refused (`node.config.rejected`) | High | A value in them is wrong for this Node or this version. The Node keeps its last good settings. | Nothing, if it was planned. Otherwise ask the person who did it. |

## Access and security

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-6001` | An address stays closed because it cannot be protected (`listener.refused`) | High | The Node answers nobody without a valid certificate. The certificate is missing, belongs to another Node, or cannot be used. | Check the certificate of the Node. Enroll it again when it is lost. |
| `NODE-6002` | An address uses the renewed certificate (`listener.certificate_renewed`) | Info | Open work was not interrupted. The certificate was renewed. | Nothing. |
| `NODE-6003` | The list of allowed callers could not be renewed (`peer.list_outdated`) | Medium | The last list is used until it is too old. After that nobody is let in. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `NODE-6004` | The Control Plane does not sign its policies (`policy.unsigned`) | Medium | The Node takes them only over its protected connection. Signing is switched off. | Switch it on in the settings of the Control Plane. |
| `NODE-6005` | A policy was refused because its signature is wrong (`policy.altered`) | Critical | The Node keeps the last good one. The policy was changed on its way or on the disk, or the signing key changed. | Find out who changed it. Check the signing keys when they were renewed. |
| `NODE-6006` | The enrollment was started again (`enrollment.restarted`) | Medium | The last try ended without a certificate. The token was used up, refused or too old, or the connection broke. | Nothing. If it repeats, make a new token. |
| `NODE-6007` | The key for a lost certificate is not stored yet (`enrollment.recovery_key_missing`) | High | The Node works. It tries again. Without the key an expired certificate means a new enrollment. The Control Plane does not answer. | Nothing. Check the connection when it lasts. |
| `NODE-6008` | The Node waits to be enrolled (`enrollment.waiting`) | Low | It tries again by itself. The Control Plane does not answer, or the token is not accepted yet. | Check the address and the token. |
| `NODE-6009` | The Node is enrolled (`enrollment.completed`) | Info | It has its identity and its certificate. A person ran the join command. | Nothing. |
| `NODE-6010` | Telemetry will be refused by a protected Indexer (`telemetry.key_missing`) | High | The Node has no certificate and no key for the Indexer. The Node is not enrolled and `service_api_key_file` is empty. | Enroll the Node. |
| `NODE-6011` | The certificate of the Node should be renewed by now (`certificate.renewal_overdue`) | High | When it expires the Node is cut off. It tries again. The Control Plane does not answer or refuses. | Check the connection and the Certificates page. |
| `NODE-6012` | The certificate of the Node is valid (`certificate.checked`) | Info | The record names its end and when it is renewed. The Node starts. | Nothing. |
| `NODE-6013` | The certificate could not be renewed (`certificate.renewal_failed`) | Medium | The Node tries again. The old one is still valid. The Control Plane does not answer or refuses. | Check the connection and the Certificates page when it repeats. |
| `NODE-6014` | The Node renews its certificate (`certificate.renewal_started`) | Info | The old one is valid until the new one is there. It ends soon, or the role of the Node changed. | Nothing. |
| `NODE-6015` | The certificate was renewed (`certificate.renewed`) | Info | All connections use the new one. The old one would end soon. | Nothing. |
| `NODE-6016` | The identity of the Node was read from its copy (`identity.recovered`) | Medium | The main file is missing or damaged. The host stopped while it was written, or the file was removed. | Nothing. Check the disk when it repeats. |
| `NODE-6017` | No copy of the identity could be made (`identity.copy_failed`) | Medium | The Node works. Without a copy a damaged file means a new enrollment. The disk is full or the folder cannot be written. | Free some room and check the rights of the folder. |
| `NODE-6018` | The removal of this Node was allowed (`uninstall.allowed`) | Info | The token was checked by the Control Plane. A person removes the Node. | Nothing. |
| `NODE-6101` | Settings with a wrong signature were refused (`node.config.tampered`) | Critical | Somebody changed them on the way, or they do not come from the Control Plane of this platform. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `NODE-6102` | The data of the realm is being erased (`node.realm_erasure.started`) | High | Somebody removed the realm. The Node erases everything it keeps for it, and this cannot be undone. | Nothing, if it was planned. Otherwise ask the person who did it. |

## Work

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-7001` | The record of a command cannot be read (`command.recovery_needed`) | Medium | The command is not repeated by itself, so nothing is done twice. The Node stopped at a bad moment, or the disk failed. | Look at the command on the page of the Node and repeat it when needed. |
| `NODE-7002` | The result of a command is not known to the Control Plane yet (`command.result_waits`) | Low | It is kept and sent again. The Control Plane does not answer. | Nothing. |
| `NODE-7003` | The Node carries out a command (`command.started`) | Info | The record names it. A person or a rule sent it. | Nothing. |
| `NODE-7004` | A command could not be carried out (`command.failed`) | Medium | Nothing was changed. See the reason in the record. | Solve the reason and send the command again. |
| `NODE-7005` | The update of this Node failed (`update.failed`) | High | It keeps the version it has. The package could not be downloaded, does not fit or the disk is full. | Solve the reason and start the update again. |
| `NODE-7006` | Data of the tenant is still on this Node (`erasure.incomplete`) | Medium | It is tried again. A file is in use or cannot be removed. | Check the place named in the record. |
| `NODE-7007` | The data of the tenant was not deleted (`erasure.refused`) | High | Nothing was removed. The command is not valid for this Node, or it could not be recorded. | Start the deletion of the tenant again. |
| `NODE-7008` | The data of the tenant was deleted from this Node (`erasure.done`) | Low | The Node gives up its identity after that. The tenant was deleted. | Uninstall the Node or enroll it for another tenant. |

## Program fault

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-9010` | A command was not carried out (`command.refused`) | Medium | The Node does not know it or its form is wrong. The Control Plane and the Node have different versions. | Update the Node. |

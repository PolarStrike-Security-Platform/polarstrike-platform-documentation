---
description: "Look up a code of Nodes: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-24"
---

# Node events

Every record of Nodes about what happened, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

## Start, stop and update

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-1001` | The Node starts (`service.starting`) | Info | It read its settings and begins to load its parts. The service was started. | Nothing. |
| `NODE-1002` | The Node runs (`service.started`) | Info | All its work has begun. The Node started. | Nothing. |
| `NODE-1003` | The Node was asked to stop (`service.stop_requested`) | Info | It finishes open work, then ends. A person, the service manager or an update stopped it. | Nothing. |
| `NODE-1006` | A task of the Node broke and was started again (`task.restarted`) | High | The Node stayed up. The work of this task paused for a moment. A fault in the program. | Send the code and the task to support when it repeats. |
| `NODE-1007` | A part of the Node ended and was started again (`capability.restarted`) | Low | Its work paused for a moment. The rest of the Node went on. The part lost something it needs, such as a port or a connection. | Nothing. If it repeats, look at the records before this one. |
| `NODE-1008` | The Node stopped (`service.stopped`) | Info | All its work is finished. It was asked to stop. | Nothing. |
| `NODE-1009` | The Node stopped because of an error (`service.stopped_by_error`) | Critical | It does no work until it runs again. The error in the record: most often wrong settings, a lost identity or a missing file. | Put right what the error names. The service manager starts the Node again. |
| `NODE-1010` | A technology of the Node stopped (`product.stopped`) | High | Its work is not done here until it is started again. The Node tries it. A fault in the program, or a port or file it needs is missing. | Look at the records before this one. Send the code to support when it repeats. |
| `NODE-1011` | The work of the Node waits, because the Node ended several times shortly after its start (`work.waits`) | High | The Node reports, takes a new Node Policy and answers commands. Nothing else is done here until then. A fault that comes back with the work, or too little memory. | Look at the records of the last ends. Correct the Node Policy, or start the work on the page of the Node. |

## Connection

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-2001` | An address accepts connections (`listener.opened`) | Info | Other parts can reach the Node here. The Node started or the address was changed in the policy. | Nothing. |
| `NODE-2002` | An address no longer accepts connections (`listener.closed`) | Info | The Node answers on its new address. The address was changed in the policy. | Nothing. |
| `NODE-2003` | An address cannot be used (`listener.failed`) | High | Nobody reaches the Node over it. Another program uses the port, or the address is not on this host. | Free the port or choose another address in the policy. |
| `NODE-2004` | An old address was not closed cleanly (`listener.close_failed`) | Low | Some requests were cut off. They did not end in time. | Nothing. |
| `NODE-2007` | No Indexer takes telemetry (`telemetry.unreachable`) | High | It waits on this Node and is sent later. All Indexers are stopped or not reachable. | Check the Indexers and the network. |
| `NODE-2008` | The list of Indexers could not be renewed (`telemetry.routes_outdated`) | Medium | The Node goes on with the last list. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `NODE-2009` | Commands could not be fetched (`command.fetch_failed`) | Medium | The Node works on with its policy. Commands wait. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `NODE-2010` | The policy could not be fetched (`policy.fetch_failed`) | Medium | The Node works on with the last one. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `NODE-2011` | The addresses of the Control Plane could not be renewed (`control_plane.list_outdated`) | Low | The Node uses the ones it has. The Control Plane does not answer. | Nothing. Check the connection when it lasts. |
| `NODE-2012` | The Node cannot report that it is alive (`heartbeat.failed`) | Medium | The Control Plane shows it as offline after a while. The Node works on. The Control Plane is stopped or not reachable. | Check the connection to the Control Plane. |
| `NODE-2013` | A service the Node needs answers again (`dependency.recovered`) | Info | Requests go to it again. The service is back. | Nothing. |
| `NODE-2014` | A service the Node needs does not answer (`dependency.paused`) | Medium | Requests to it fail at once for a short time, then one is tried. The service is stopped, busy or not reachable. | Check the service named in the record. |
| `NODE-2015` | Telemetry waits because no Index is named for it (`telemetry.placement_unknown`) | Low | It waits on this Node and is sent as soon as an Index is named. The Node has just joined, or neither the source nor the Node Policy names an Index. | Nothing after a start. If it lasts, name an Index in the source or in the Node Policy. |
| `NODE-2016` | The Node refused an answer of the Control Plane because of its size (`control_plane.answer_too_large`) | Medium | It goes on with what it has, such as the configuration in use. The answer is larger than any answer of its kind should be. | Send the code and the kind of the answer to support. |
| `NODE-2017` | The versions of this Node and of the Control Plane do not fit (`control_plane.version_does_not_fit`) | Medium | The Node still sends its logs and reports, but it gets no new settings and no commands. One of the two was not updated for a long time. | Update the one that the record names. The Console offers the update of the Node. |
| `NODE-2018` | The folder of the waiting telemetry can be used again (`spool.back`) | Info | Every source goes on where it was. A disk or a network share is connected again. | Nothing. |

## Data

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-3001` | The model runtime is ready (`model.runtime_ready`) | Info | Models can run on this Node. The Node starts. | Nothing. |
| `NODE-3002` | Models cannot run on this Node (`model.runtime_failed`) | High | Work that needs a model is not done here. The runtime library is missing or does not fit this version. | Install the Node again. |
| `NODE-3003` | The Node chose what its models run on (`model.device_chosen`) | Info | The record names the processor or graphics card. The Node starts. | Nothing. |
| `NODE-3004` | No graphics card for the models (`model.gpu_missing`) | Medium | They run on the processor and are slower, or not at all when a card is required. The host has no card, or its driver is missing. | Install the driver, or choose the processor in the policy. |
| `NODE-3006` | Waiting telemetry could not be read (`spool.line_unreadable`) | High | What stands behind the damaged place of the file is not sent. The file stays. The drive is damaged, or something else changed the file. | Check the drive. |
| `NODE-3007` | An Indexer refused telemetry for good (`telemetry.batch_refused`) | High | These records are not in the Index. They are in the file that is named. Their form does not fit the Index, or they are too large. | Look at the reason. Correct the source or the Index. |
| `NODE-3009` | Telemetry of another tenant was set aside (`spool.other_tenant`) | Medium | It is not sent to the tenant that the Node has now. It is deleted after 30 days. The Node belonged to another tenant before, and not all of its telemetry was sent. | Nothing. If you need the records, let the Node join their tenant again. |
| `NODE-3010` | Collected lines cannot be stored (`telemetry.line_refused`) | High | These lines are left out. All others are sent. A line is too long, or a field of it has a name that belongs to the Indexer. | Look at the reason, and correct the source. |

## Room and load

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-4001` | The folder for waiting telemetry cannot be used (`spool.unavailable`) | High | Telemetry waits in the folder that is named. The folder of the Node Policy or of the settings does not exist on this host, or cannot be written. | Check the folder and its rights. Then start the Node again. |
| `NODE-4002` | A file of sent telemetry was left behind (`spool.cleanup_failed`) | Medium | It only takes room. Nothing is stored twice. The file is in use or the disk does not answer. | Nothing. If it repeats, check the disk. |
| `NODE-4003` | Telemetry could not be kept on the disk (`spool.write_failed`) | High | Sources that can wait are read later. What the Node says about itself waits in the memory. The disk is full or does not answer. | Free some room and check the disk. |
| `NODE-4004` | Telemetry was lost (`spool.records_lost`) | Critical | There was no room for it any more. Sources that can wait lost nothing, unless the policy lets the Node delete its oldest telemetry. An Indexer took no telemetry for a long time, and the room for what waits for it is used up. What the Node reports about itself has only a small room. | Bring the Indexer back. Free some room on the disk of the Node, or raise the limit in its policy when it has one. |
| `NODE-4005` | The folder of the waiting telemetry is away (`spool.away`) | High | The Node does not know how far each source was read. Files, event logs and services are read again when the folder is back. New messages of syslog wait beside the identity of the Node. A disk or a network share is not connected, or somebody deleted the folder. | Bring the folder back. If it is lost, stop the Node, delete the file place.json in the folder waiting beside its identity, and start it. Every source then begins anew. |

## Settings and policies

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-5001` | The Node uses its policy (`policy.applied`) | Info | The record names the version. The policy was changed or the Node started. | Nothing. |
| `NODE-5002` | A policy could not be used (`policy.refused`) | High | The Node keeps the last good one. A value in it is wrong for this Node or this version. | Correct the value named in the record and save the policy again. |
| `NODE-5003` | A changed policy does not apply completely yet (`policy.apply_delayed`) | Medium | The Node tries again. A technology of the Node did not take its part. | Nothing. If it lasts, look at the records before this one. |
| `NODE-5101` | The Node read its settings again (`node.reload`) | Info | Somebody asked for it. The Node uses the newest settings from now on, and takes new requests again. | Nothing. |
| `NODE-5102` | The Node is ready to restart (`node.restart.prepared`) | Low | Somebody asked for a restart. Open requests are finished and the Node restarts next. | Nothing. |
| `NODE-5103` | The Node takes no new requests (`node.drain`) | Low | Somebody asked for it. Open requests are finished. New ones are refused until the settings are read again. | Nothing. |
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
| `NODE-6005` | A policy was refused because its signature is wrong (`policy.altered`) | Critical | The Node keeps the last good one. The policy was changed on its way or on the disk. | Find out who changed it. |
| `NODE-6006` | The enrollment was started again (`enrollment.restarted`) | Medium | The last try ended without a certificate. The token was used up, refused or too old, or the connection broke. | Nothing. If it repeats, make a new token. |
| `NODE-6007` | The key for a lost certificate is not stored yet (`enrollment.recovery_key_missing`) | High | The Node works. It tries again. Without the key an expired certificate means a new enrollment. The Control Plane does not answer. | Nothing. Check the connection when it lasts. |
| `NODE-6008` | The Node waits to be enrolled (`enrollment.waiting`) | Low | It tries again by itself. The Control Plane does not answer, or the token is not accepted yet. | Check the address and the token. |
| `NODE-6009` | The Node is enrolled (`enrollment.completed`) | Info | It has its identity and its certificate. A person ran the join command. | Nothing. |
| `NODE-6011` | The certificate of the Node should be renewed by now (`certificate.renewal_overdue`) | High | When it expires the Node is cut off. It tries again. The Control Plane does not answer or refuses. | Check the connection and the Certificates page. |
| `NODE-6012` | The certificate of the Node is valid (`certificate.checked`) | Info | The record names its end and when it is renewed. The Node starts. | Nothing. |
| `NODE-6013` | The certificate could not be renewed (`certificate.renewal_failed`) | Medium | The Node tries again. The old one is still valid. The Control Plane does not answer or refuses. | Check the connection and the Certificates page when it repeats. |
| `NODE-6014` | The Node renews its certificate (`certificate.renewal_started`) | Info | The old one is valid until the new one is there. It ends soon, the role of the Node changed, or the authority that signed it was replaced. | Nothing. |
| `NODE-6015` | The certificate was renewed (`certificate.renewed`) | Info | All connections use the new one. The old one would end soon. | Nothing. |
| `NODE-6016` | The identity of the Node was read from its copy (`identity.recovered`) | Medium | The main file is missing or damaged. The host stopped while it was written, or the file was removed. | Nothing. Check the disk when it repeats. |
| `NODE-6017` | No copy of the identity could be made (`identity.copy_failed`) | Medium | The Node works. Without a copy a damaged file means a new enrollment. The disk is full or the folder cannot be written. | Free some room and check the rights of the folder. |
| `NODE-6018` | The removal of this Node was allowed (`uninstall.allowed`) | Info | The token was checked by the Control Plane. A person removes the Node. | Nothing. |
| `NODE-6019` | The Control Plane refused the enrollment (`enrollment.refused`) | High | The Node goes on with the identity that it has. Without one it does no work. The license, the settings or the state of the Control Plane. | Look at the log of the Control Plane at the same time, then enroll again. |
| `NODE-6020` | The update service of this computer does not know the Node (`host_record.missing`) | Medium | The Node works. Updates from the Console cannot start until it is known. The disk is full, or an update runs right now. | Nothing. The Node tries again with every report. |
| `NODE-6021` | The Node was asked to join anew and has no new identity yet (`enrollment.unfinished`) | Medium | It goes on with the identity that it has. The Control Plane refused the token or did not answer, or the answer cannot be used yet. | Give the join command again. The error in the record says with which token. |
| `NODE-6101` | Settings with a wrong signature were refused (`node.config.tampered`) | Critical | Somebody changed them on the way, or they do not come from the Control Plane of this platform. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `NODE-6102` | The data of the tenant is being erased (`node.realm_erasure.started`) | High | Somebody removed the tenant. The Node erases everything it keeps for it, and this cannot be undone. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `NODE-6103` | The Node uses the new keys of its Control Plane (`keys.taken`) | Info | It makes a new certificate at once. Open work was not interrupted. Somebody changed the keys of the platform with the recovery code. | Nothing. |

## Work

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-7001` | The record of a command cannot be read (`command.recovery_needed`) | Medium | The command is not repeated by itself, so nothing is done twice. The Node stopped at a bad moment, or the disk failed. | Look at the command on the page of the Node and repeat it when needed. |
| `NODE-7002` | The result of a command is not known to the Control Plane yet (`command.result_waits`) | Low | It is kept and sent again. The Control Plane does not answer, or the disk of the Node is full. | Free space on the disk when it is full. Otherwise nothing. |
| `NODE-7003` | The Node carries out a command (`command.started`) | Info | The record names it. A person or a rule sent it. | Nothing. |
| `NODE-7004` | A command could not be carried out (`command.failed`) | Medium | Nothing was changed. See the reason in the record. | Solve the reason and send the command again. |
| `NODE-7005` | The update of this Node failed (`update.failed`) | High | It keeps the version it has. The package could not be downloaded, does not fit or the disk is full, or the update service of the computer does not run. | Solve the reason and start the update again. |
| `NODE-7006` | Data of the tenant is still on this Node (`erasure.incomplete`) | Medium | It is tried again. A file is in use or cannot be removed. | Check the place named in the record. |
| `NODE-7007` | The data of the tenant was not deleted (`erasure.refused`) | High | Nothing was removed. The command is not valid for this Node, or it could not be recorded. | Start the deletion of the tenant again. |
| `NODE-7008` | The data of the tenant was deleted from this Node (`erasure.done`) | Low | The Node gives up its identity after that. The tenant was deleted. | Uninstall the Node or enroll it for another tenant. |
| `NODE-7009` | Work was set aside because the Node ended with it twice (`work.set_aside`) | High | Everything else goes on. An input keeps its position. Without the newest Node Policy the Node uses the one before. Most often a very large or damaged record, or a setting with an extreme value. | Correct what the record names, and send the record to support. Then start the work again on the page of the Node. |
| `NODE-7010` | The next update of this Node cannot be installed yet (`update.not_ready`) | Medium | Nothing was changed. The Console shows the reason beside the update. The Node loaded the package days before its window and tried it. The disk is too full, the package does not fit, or the update service of the computer does not run. | Solve the reason. It is tried again by itself. |

## Program fault

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `NODE-9010` | A command was not carried out (`command.refused`) | Medium | The Node does not know it or its form is wrong. The Control Plane and the Node have different versions. | Update the Node. |

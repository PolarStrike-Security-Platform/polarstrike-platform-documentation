---
description: "Look up a code of every component: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
---

# Events of every component

Every record of every component about what happened, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

## Start, stop and update

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CORE-1001` | The program stops because its runtime broke (`program.runtime_failed`) | Critical | The part that moves all network traffic failed. The program ends itself so that it can be started again. Windows or Linux ran out of network memory, or too many connections are open. | Check that the service started again. Look at memory and open connections of the host. |
| `CORE-1002` | The operating system did not accept the state of the service (`service.control_failed`) | High | The program could not tell the operating system that it starts, runs or stops. The service was registered with other rights, or the service manager does not answer. | Restart the service. If it fails again, install the service again. |
| `CORE-1003` | The service stopped because of a fault (`service.failed`) | Critical | The program ended by itself. See the reason in the record. | Start the service again after the reason is solved. |
| `CORE-1004` | The service asked to be started again (`service.restart_requested`) | Medium | The program cleaned up and lets the service manager start it again. A change or a fault that needs a new start. | Nothing. Check that it runs again. |

## Connection

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CORE-2001` | Test event of the Security Platform (`syslog.tested`) | Info | Somebody pressed the test button of this syslog server, and the event arrived. A test on the Telemetry page. | Nothing. |
| `CORE-2002` | A syslog server does not take records (`syslog.sending_failed`) | Medium | Records wait on this machine and are sent when the server answers again. The Index gets them as always. The server is down, a firewall is between, or its certificate changed. | Test the server on the Telemetry page. Nothing is lost while the room for waiting records lasts. |
| `CORE-2003` | A syslog server takes records again (`syslog.sending_works`) | Info | What waited is sent now, oldest first. The server answers again. | Nothing. |
| `CORE-2004` | A syslog server has settings this version does not know (`syslog.server_not_known`) | Medium | This program sends nothing to it. The other servers are not touched. The server was saved by a newer version of the Control Plane. | Update this program, or save the server again with the settings it knows. |

## Data

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CORE-3001` | Records for a syslog server could not be kept (`syslog.queue_failed`) | Medium | The disk did not take or give back the records that wait for this server. They are missing there. The Index has them. The disk is full or broken, or the program may not write into its folder. | Check the disk and the rights on the folder. |

## Room and load

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CORE-4001` | An old configuration file was left behind (`config.cleanup_failed`) | Low | It only takes room on the disk. The file is in use. | Nothing. |
| `CORE-4002` | Records for a syslog server were left out (`syslog.records_left_out`) | High | More records waited than the room chosen for this server. The oldest are missing there. The Index has them. The server did not answer for a long time, or it is slower than the records come. | Bring the server back, give it more room on the Telemetry page, or send it less. |

## Settings and policies

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CORE-5001` | A stored configuration was not accepted (`config.version_refused`) | Medium | The next older version that is complete is used. The file is damaged or its signature does not fit. | Check the Config versions page. If nobody changed the file, check the disk. |

## Program fault

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `CORE-9001` | A library reported something (`library.reported`) | Low | The words come from a part that other people wrote. They are in the record as they are. A connection that broke, a wrong certificate or a busy disk, for example. | Nothing when it happens once. Look at the records around it when it repeats. |
| `CORE-9002` | Log records were left out (`log.left_out`) | Medium | The program had more to say than it can write. The record counts what is missing. Very many problems at once, or a disk that does not answer. | Look at the records before this one and check the disk. |
| `CORE-9003` | A part of the program broke (`program.broke`) | Critical | The part that broke is started again when that is safe. Otherwise the program ends and is started again. A fault in the program. | Send the record to support. Check that the service runs. |

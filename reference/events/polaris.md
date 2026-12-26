---
description: "Look up a code of Polaris: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-15"
---

# Polaris events

Every record of Polaris about what happened, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

## Start, stop and update

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `POLARIS-1001` | This Node works on investigations (`executor.started`) | Info | It asks the Control Plane for work. The Node started with the executor role. | Nothing. |

## Connection

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `POLARIS-2001` | A connected system is asked again (`connector.retry`) | Low | It was busy or the connection broke. The other system is slow. | Nothing. |
| `POLARIS-2003` | A verdict could not be written back (`connector.write_failed`) | Medium | The alert in the other system has no verdict yet. It is sent again when the connector recovers, when its test succeeds or when the alert changes. The other system does not answer or the key may not write. | Test the connector. |
| `POLARIS-2004` | Threat information could not be saved (`source.not_saved`) | Medium | What the source brought before stays in use. It is read again. The database did not answer. | Check the database. |
| `POLARIS-2005` | Open investigations could not be fetched (`executor.no_work_list`) | Medium | The Node asks again. Others can do the work. The Control Plane does not answer. | Check the connection to the Control Plane. |
| `POLARIS-2006` | The Node could not answer a question (`executor.answer_failed`) | Medium | The person can ask again. The model or the Control Plane does not answer. | Check the model server of the Node. |
| `POLARIS-2007` | Alerts cannot be fetched (`connector.failed`) | Medium | The SIEM does not answer or refuses the sign-in, so its new alerts are not investigated. The record holds its answer. | Test the connection. |
| `POLARIS-2008` | Alerts are fetched again (`connector.recovered`) | Info | The connection to the SIEM works again. Alerts of the time between are fetched too. | Nothing. |
| `POLARIS-2009` | Threat information cannot be read (`source.stopped`) | Low | The source does not answer or refuses the sign-in. What it brought before stays in use. The record holds the reason. | Check the address and the sign-in of the source when it lasts. |
| `POLARIS-2010` | Threat information is read again (`source.recovered`) | Info | The source works again. | Nothing. |
| `POLARIS-2011` | An alert could not be read and was left out (`connector.alert_left_out`) | Medium | The alerts after it are read. The history of the connector names it. The other system sent an alert that is very large or no valid JSON. | Look at the alert in the other system. |

## Data

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `POLARIS-3001` | A fact for an investigation could not be read (`investigation.fact_missing`) | Medium | The verdict is made without it and says so. A source or the database did not answer. | Check the source when it repeats. |
| `POLARIS-3002` | A step is missing in the story of an investigation (`investigation.step_not_recorded`) | Low | The investigation goes on. The database did not answer. | Nothing. |
| `POLARIS-3003` | Alerts of a connected system have no readable time (`connector.time_unreadable`) | Medium | They get the time of their arrival. The time field or its form is set wrongly. | Correct the time field in the connector. |
| `POLARIS-3004` | An answer of a source could not be kept or read (`source.answer_lost`) | Low | The source is asked again when it is needed. The database did not answer. | Nothing. |

## Room and load

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `POLARIS-4001` | Old investigations were removed (`retention.deleted`) | Info | Their time is over. The retention of Polaris. | Nothing. |

## Settings and policies

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `POLARIS-5001` | The settings of Polaris could not be read (`settings.unreadable`) | Medium | Investigations wait or use the defaults. The database did not answer. | Check the database. |
| `POLARIS-5002` | The Node uses its model settings (`executor.settings_applied`) | Info | The record names the model. The Node started or the policy was changed. | Nothing. |
| `POLARIS-5003` | Settings of Polaris changed (`polaris.settings.updated`) | Medium | The record names the settings and their old and new value. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `POLARIS-5004` | Source of alerts or knowledge added (`polaris.source.created`) | Low | Polaris reads it from now on. | Nothing. |
| `POLARIS-5005` | Source of alerts or knowledge changed (`polaris.source.changed`) | Low | Polaris reads it with the new settings. | Nothing. |
| `POLARIS-5006` | Source of alerts or knowledge removed (`polaris.source.deleted`) | Low | Polaris does not read it any more. | Nothing. |
| `POLARIS-5007` | Connection to a SIEM added (`polaris_connector.create`) | Low | Polaris takes alerts from it. | Nothing. |
| `POLARIS-5008` | Connection to a SIEM changed (`polaris_connector.update`) | Low | Polaris uses the new settings at the next fetch. | Nothing. |
| `POLARIS-5009` | Connection to a SIEM removed (`polaris_connector.delete`) | Low | Polaris takes no more alerts from it. | Nothing. |
| `POLARIS-5010` | Connection to a SIEM paused (`polaris_connector.pause`) | Low | Polaris takes no alerts from it until it goes on. | Nothing. |
| `POLARIS-5011` | Connection to a SIEM goes on (`polaris_connector.resume`) | Low | Polaris takes alerts from it again. | Nothing. |
| `POLARIS-5012` | Known value added (`polaris.intel_value.added`) | Info | Polaris treats this address, name or file as described. | Nothing. |
| `POLARIS-5013` | Known values imported (`polaris.intel_value.imported`) | Low | Polaris treats these addresses, names or files as described. | Nothing. |
| `POLARIS-5014` | Known value removed (`polaris.intel_value.removed`) | Info | Polaris does not know this address, name or file any more. | Nothing. |
| `POLARIS-5015` | Fact about the company added (`polaris_memory.create`) | Info | Polaris uses it in every investigation. | Nothing. |
| `POLARIS-5016` | Fact about the company removed (`polaris_memory.delete`) | Info | Polaris does not use it any more. | Nothing. |
| `POLARIS-5017` | Alerts closed, suppressed or reopened (`polaris.siem_alert.status_changed`) | Low | A person decided about these alerts. The SIEM they came from is told too. | Nothing. |

## Work

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `POLARIS-7001` | An investigation stopped and could not be put back in line (`investigation.stuck`) | High | Nobody works on it. The database did not answer. | Check the database, then start the investigation again. |
| `POLARIS-7002` | An investigation stopped and waits for its next run (`investigation.interrupted`) | Low | Work already done is kept. The model or a source did not answer. | Nothing. |
| `POLARIS-7009` | A question about an investigation has no answer (`question.failed`) | Medium | The person was told. The model or the database did not answer. | Ask again. Check the model when it repeats. |
| `POLARIS-7011` | The guide to the query language was added to the knowledge (`knowledge.added`) | Info | Polaris writes better searches. A model for it is there now. | Nothing. |
| `POLARIS-7012` | A notice could not be created (`notice.not_created`) | Medium | The person was not told. The change itself is done. The database did not answer. | Check the database. |
| `POLARIS-7013` | The Node works on an investigation (`executor.investigation_started`) | Info | The record names it. It was next in line. | Nothing. |
| `POLARIS-7014` | The Node gave an investigation back (`executor.investigation_returned`) | Low | Another Node or a later run goes on with it. The model does not answer, or the Node stops. | Nothing. If it repeats, check the model. |
| `POLARIS-7015` | Investigation started (`polaris.investigation.started`) | Info | Polaris looks into the alerts named in the record. | Nothing. |
| `POLARIS-7016` | Investigation started again (`polaris.investigation.retried`) | Info | The earlier result is replaced once it is finished. | Nothing. |
| `POLARIS-7017` | New investigation requested (`polaris_investigation.reinvestigate`) | Info | Polaris looks at the same alerts again. | Nothing. |
| `POLARIS-7018` | Investigation opened (`investigation.opened`) | Info | Polaris looks into these alerts or this question. The record names them and who or what asked. | Nothing. |
| `POLARIS-7019` | Investigation started again (`investigation.restarted`) | Info | A person asked for another run, or a new alert joined it. | Nothing. |
| `POLARIS-7020` | Information looked up (`investigation.lookup`) | Info | One question to a source during an investigation. The record names the source and how long it took. | Nothing. |
| `POLARIS-7021` | Information could not be looked up (`investigation.lookup_failed`) | Low | The investigation goes on without it. The record holds the reason. | Check the source when it repeats. |
| `POLARIS-7022` | Investigation failed (`investigation.failed`) | High | Every run stopped before it was done, so there is no result. | Check the model and start it again, or decide it yourself. |
| `POLARIS-7023` | Alerts fetched (`connector.alerts_fetched`) | Info | New alerts of a connected SIEM arrived. The record holds how many. | Nothing. |

## Findings and decisions

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `POLARIS-8001` | Result of an investigation reviewed (`polaris_investigation.review`) | Low | A person agreed with the result or corrected it. | Nothing. |
| `POLARIS-8002` | Action after an investigation taken (`polaris_investigation_action.create`) | Medium | The record names what was done and to whom. | Nothing, if it was planned. Otherwise ask the person who did it. |
| `POLARIS-8003` | Feedback for an investigation given (`polaris_investigation_feedback.create`) | Info | Polaris keeps it and uses it for similar alerts. | Nothing. |
| `POLARIS-8004` | Investigation waits for a person (`investigation.waits`) | Low | Polaris does not decide this one alone. The record holds its verdict, how sure it is and why it asks. | Open it and decide. |
| `POLARIS-8005` | Investigation closed (`investigation.closed`) | Info | No threat was confirmed. The record holds the verdict and who decided: Polaris or a person. | Nothing. |
| `POLARIS-8006` | Threat confirmed (`investigation.escalated`) | High | The alerts belong to a real attack and are handed on. The record holds who decided: Polaris or a person. | Open the investigation and respond. |
| `POLARIS-8007` | Question answered (`investigation.answered`) | Info | Polaris looked into a question of a person. The answer is in the investigation. | Nothing. |
| `POLARIS-8008` | State of the investigations (`investigation.measured`) | Info | The counts of this moment: what waits for a person, what waits for the model and for how long. Written every hour while something is open. | Nothing. |

## Program fault

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `POLARIS-9010` | A part of Polaris registered itself wrongly (`program.registration_refused`) | High | The wrong entry was left out. A fault in the program. | Send the code and the part to support. |
| `POLARIS-9011` | The connectors could not be read or saved (`connector.list_failed`) | Medium | The person saw an error. The database did not answer. | Check the database. |

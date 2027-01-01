---
description: "Look up a code of Indexers: what the record says, what it means and what to do."
tags: [Platform, Reference, Events]
publishedAt: "2026-12-15"
updatedAt: "2026-12-24"
---

# Indexer events

Every record of Indexers about what happened, by code. See [Records of the platform](../platform-records.md) for the form of a record and how to search for a code.

## Start, stop and update

| Code | Event | Severity | What it means | What to do |
| --- | --- | --- | --- | --- |
| `INDEXER-1001` | The Indexer starts (`service.starting`) | Info | It read its settings and begins to open its data. The service was started. | Nothing. |
| `INDEXER-1002` | The Indexer stopped (`service.stopped`) | Info | All accepted data is on the disk. The service was stopped. | Nothing. |
| `INDEXER-1011` | The settings file has names this version does not know (`settings.not_known`) | Medium | They have no effect. A name is misspelled, or the file is of a newer version. | Correct the names in the settings file. |
| `INDEXER-1020` | The Indexer takes connections (`service.ready`) | Info | Its data is open. The Control Plane knows it by this key. The start is over. | Nothing. |
| `INDEXER-1021` | What the Control Plane said last cannot be read (`lists.not_used`) | High | Nobody but the Control Plane can connect until it calls again. No record is lost. A file of the identity is damaged. | Nothing, when the Control Plane is there. Test the disk. |
| `INDEXER-1022` | The certificate of the Indexer cannot be used (`certificate.not_used`) | Medium | Nodes cannot connect until the Control Plane gives it another one. The certificate has expired, or its file was changed. | See that the Control Plane reaches this Indexer. |
| `INDEXER-1023` | The Indexer needs somebody to look at something (`health.changed`) | Low | The sentence says what it is. It goes on working. The disk, the computer or the stored data is not as it should be. | Do what health.way_out says. |
| `INDEXER-1024` | The packs of this Indexer cannot be used (`packs.not_used`) | High | Lines wait at their Nodes until the Control Plane brings the packs again. Searches go on. No record is lost. A file in the folder of the packs is gone or damaged, or this version cannot read it. | Nothing, when the Control Plane can reach this Indexer. Else repair the connection. |
| `INDEXER-1025` | The Indexer reads lines with new settings (`packs.adopted`) | Info | New lines are read with them. An Index that is named here is held: its lines wait at their Nodes. The Control Plane sent them. | Nothing, when no Index is named. Else look at its pack in the Console. |
| `INDEXER-1026` | A parser broke on a line (`parser.broke`) | High | The line is stored as it came, with a word that says so. The other lines are read. This is told once for each parser. The parser has a fault that this line met. | Look at the records of the Index that say parse.failed_step parser, and report the pack. |
| `INDEXER-1027` | The Indexer does not know any more where the lines of its Indexes went (`goals.not_read`) | Medium | A delivery that comes a second time is looked for in every Index. That takes longer. No line is lost, and none is stored twice. A file in the folder of the packs was damaged. | Test the disk. |
| `INDEXER-1028` | Lines for a new Index cannot be stored (`goals.not_written`) | High | They wait at their Nodes. No record is lost. The disk is full or cannot be written. | Make room on the disk, or test it. |
| `INDEXER-1029` | The Indexer cannot store what it says about itself (`own_records.not_stored`) | Medium | These lines or measurements are missing in the Index. The files of the log on this computer have the lines. No record of anybody else is touched. The Index does not take them. | Look at the reason that stands here. |
| `INDEXER-1030` | The settings for the log of this Indexer cannot be used (`own_settings.not_used`) | Medium | The log goes on with the settings of before. The level is not one that this version knows. | Choose another level in the Console. |
| `INDEXER-1031` | This Indexer cannot help to decide which Control Plane leads (`vote.not_used`) | Medium | Records and searches go on. With fewer than three computers no other Control Plane takes over by itself while this lasts. A file below identity/vote is damaged or cannot be read. | Test the disk, then bring the file back from a backup. |
| `INDEXER-1032` | This Indexer cannot write down what it said about which Control Plane leads (`vote.not_kept`) | High | It says nothing until it can. With fewer than three computers no other Control Plane takes over by itself while this lasts. The disk is full or cannot be written. | Make room on the disk, or test it. |
| `INDEXER-1033` | An update of this Indexer could not be prepared (`update.not_prepared`) | Medium | Nothing was changed. The version of now runs on. The reason stands here. | Remove the reason, then start the update again in the Console. |
| `INDEXER-1034` | A port at which this Indexer takes lines does not work (`input.failed`) | High | Nothing is received there. The Indexer tries it again by itself. Another program uses the port, or this computer does not have the address. | Free the port, or change the input in the Console. |
| `INDEXER-1035` | A port at which this Indexer takes lines works again (`input.recovered`) | Info | Lines are received there. The reason for which it failed is gone. | Nothing. |
| `INDEXER-1036` | Lines that a device sent to this Indexer wait (`input.waits`) | Medium | Devices that send over TCP wait too. Over UDP lines are lost when no room is left. The reason stands here. | Look at the Index and its parser in the Console, and at the disk of the Indexer. |
| `INDEXER-1037` | Lines that a device sent to this Indexer are lost (`input.records_lost`) | High | They are not in the Index. The reason stands here. | Let the device send over TCP, or put a Node in front: it keeps lines on its disk. |
| `INDEXER-1038` | A device sent something that is no line of syslog (`input.record_refused`) | Low | Its connection was ended there. The lines before are taken. The device sends in another form, or it is no sender of syslog at all. | Compare the form of the input in the Console with the settings of the device. |
| `INDEXER-1039` | Something on this Indexer stands still or was lost (`health.stands_still`) | High | The sentence says what it is. The disk, the computer or the stored data is not as it should be. | Do what health.way_out says. |
| `INDEXER-1040` | Stored records are damaged or gone (`records.damaged`) | Critical | The sentence names them. A search that needs them says that they are missing. Somebody changed a file of this Indexer outside of the platform, or the disk is damaged. | Put the file back from a copy. Find out who changed it, and test the disk. |
| `INDEXER-1041` | The certificate of the Indexer ends and there is no new one (`certificate.ends`) | High | When it has ended, nobody can connect any more. Records wait at their Nodes. The Indexer asks its Control Plane for a new one each day, and got none. | See that the Control Plane reaches this Indexer. |
| `INDEXER-1042` | The count of received bytes cannot be kept (`volume.not_kept`) | Medium | Records are stored as always. If the Indexer stops now, what came since the last write is missing in the usage of the licence. The disk is full, or the file with the count is damaged. | Free some room on the disk of the Indexer. |

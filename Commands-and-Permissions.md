| **Command**                                                    | **Permission**                    | **Module** |
|------------------------------------------------------------|-------------------------------|--------|
| /ban [player] [reason] (--note [note ...])                 | sentinelmc.command.ban        | Ban    |
| /unban [player] (reason)                                   | sentinelmc.command.unban      | Ban    |
| /checkban [player]                                         | sentinelmc.command.checkban   | Ban    |
| /tempban [player] [duration] [reason] (--note [note ...])  | sentinelmc.command.tempban    | Ban    |
| /kick [player] [reason]                                    | sentinelmc.command.kick       | None   |
| /history [player]                                          | sentinelmc.command.history    | None   |
| /mute [player] [reason] (--note [note ...])                | sentinelmc.command.mute       | Mute   |
| /tempmute [player] [duration] [reason] (--note [note ...]) | sentinelmc.command.tempmute   | Mute   |
| /unmute [player] (reason)                                  | sentinelmc.command.unmute     | Mute   |
| /checkmute [player]                                        | sentinelmc.command.checkmute  | Mute   |
| /note [id] [note ...]                                      | sentinelmc.command.note       | None   |
| /report [player] [reason]                                  | None                          | Report |
| /reportlist                                                | sentinelmc.command.reportlist | Report |
| /resolveall [player]                                       | sentinelmc.command.resolveall | Report |
| /warn [player] [reason] (--points [points])                | sentinelmc.command.warn       | Warn   |
| /unwarn [player]                                           | sentinelmc.command.unwarn     | Warn   |
| /delwarn [id]                                              | sentinelmc.command.delwarn    | Warn   |
| /warnings [player]                                         | sentinelmc.command.warnings   | Warn   |
| /vanish                                                    | sentinelmc.command.vanish     | Misc   |
| /spectate [player]                                         | sentinelmc.command.spectate   | Misc   |
| /staffchat [message]                                       | sentinelmc.command.staffchat  | Misc   |
| /punish [player] [template]                                | sentinelmc.command.punish     | None   |

***
| **Permission**          | **Description**                             |
|-------------------------|---------------------------------------------|
| sentinelmc.see-vanished | See vanished staff members                  |
| sentinelmc.ban.exempt   | Exempt from bans (Console can still ban!)   |
| sentinelmc.mute.exewmpt | Exempt from mutes (Console can still mute!) |
| sentinelmc.staffchat    | See staff chat                              |
| bansystem.notify        | See ban messages                            |
| mutesystem.notify       | See mute messages                           |
| warnsystem.notify       | See warn messages                           |
| reportsystem.notify     | See report notifications                    |
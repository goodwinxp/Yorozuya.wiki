Настройки находятся по пути:<br>
**<папка с ZoneServerUD_x64.exe>\YorozuyaGS\global.json**<br>
Имя модуля в конфигурации:<br>
**addon.chat_log**<br>
Назначение:<br>
Логирование чатов<br>

Пример строчки лога(сообщение в ЛС):<br>
`[29.12.2017 12:41:01.124'549"1][Chat channel: far][Player ip:192.168.1.2][Player race:2][Player serial:10;Player name:7][Recipients:7][Message:test private message]`

| Атрибут | Тип значения | Описание |
| - | - | - |
| activated | boolean | отвечает за активацию функционала модуля |
| folder | string | папка куда складываются логи |
| circle | string | включает логирование белого чата  |
| far | string | включает логирование личных сообщений |
| party | string | включает логирование сообщений группового чата  |
| race | string | включает логирование чата ламп(расовый чат) |
| race_boss_cry | string | включает логирование уведомления патриарха(кричалка) |
| guild | string | включает логирование гильдийного чата |
| map | string | включает логирование сообщений карты |
| race_boss | string | включает логирование чата ламп |
| guild_est_sen | string | включает логирование  |
| multi_far | string | включает логирование мульти ЛС |
| re_resentation | string | включает логирование  |
| all | string | включает логирование чата "все" |
| trade | string | включает логирование трейд чатов |


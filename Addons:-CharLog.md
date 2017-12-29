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
| circle | boolean | включает логирование белого чата |
| far| boolean | включает логирование белого чата |
| party| boolean | включает логирование белого чата |
| race| boolean | включает логирование белого чата |
| race_boss_cry| boolean | включает логирование белого чата |
| guild| boolean | включает логирование белого чата |
| map| boolean | включает логирование белого чата |
| map| boolean | включает логирование белого чата |
| map| boolean | включает логирование белого чата |
| map| boolean | включает логирование белого чата |

          "folder": "./YorozuyaGS/Logs/Chat/",
          "circle": true,
          "far": true,
          "party": true,
          "race": true,
          "race_boss_cry": true,
          "guild": true,
          "map": true,
          "race_boss": true,
          "guild_est_sen": true,
          "multi_far": true,
          "re_resentation": true,
          "all": true,
          "trade": true
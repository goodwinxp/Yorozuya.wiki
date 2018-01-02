Settings are on the path:<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\global.json**<br>
Name module in configuration:<br>
**addon.pvp_potion**<br>
Description:<br>
Currency accrual when using potion<br>
Remark for settings:<br>
Setting the type of currency and the number of currencies to be credited for 1 unit is regulated through scripts <br>
Create a new effect for the potion currency type is specified in the m_nTempEffectType field and the number in the m_fTempValue[0] field. Then we hang this effect on the potion.

| Type money | Value |
| - | - |
| Dalants  | 182 |
| Gold | 183 |
| OC | 184 |
| Pvp point | 185 |
| Processing point | 186 |
| Hunter point | 187 |
| Gold point | 188 |

Main settings

| Attribute | Type value | Description |
| - | - | - |
| activated | boolean | Activate module |
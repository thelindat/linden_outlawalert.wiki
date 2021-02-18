Find `while robbing do Wait(0) if IsPedDeadOrDying(peds[i]) then robbing = false end end` at line 257

Add the following code above it
```
local street = exports['linden_outlawalert']:getStreetandZone(Config.Shops[i].coords)
local data = {displayCode = '211', description = 'Robbery', isImportant = 0, recipientList = {'police'}, length = '10000', infoM = 'fa-info-circle', info = Config.Shops[i].name}
local dispatchData = {dispatchData = data, caller = 'Alarm', street = street, coords = Config.Shops[i].coords}
TriggerServerEvent('wf-alerts:svNotify', dispatchData)
```
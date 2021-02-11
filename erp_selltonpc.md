## <a href='https://github.com/FlawwsX/erp-selltonpc'>erp_selltonpc</a> - client.lua
Find
```
local playerCoords = GetEntityCoords(PlayerPedId())
streetName,_ = GetStreetNameAtCoord(playerCoords.x, playerCoords.y, playerCoords.z)
streetName = GetStreetNameFromHashKey(streetName)

exports['mythic_notify']:SendAlert('inform', 'The buyer is calling the police!', 4000)
TriggerServerEvent('np_selltonpc:saleInProgress', streetName)
```
Replace with
```
local playerCoords = GetEntityCoords(PlayerPedId())
local street = exports['linden_outlawalert']:getStreetandZone(playerCoords)
local data = {displayCode = '420', description = 'Drug sale in progress', isImportant = 1, recipientList = {'police'}, length = '4000'}
local dispatchData = {dispatchData = data, caller = 'Local', street = street, coords = playerCoords)}
TriggerServerEvent('wf-alerts:svNotify', dispatchData)
```
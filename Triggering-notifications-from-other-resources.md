## <a href='https://github.com/SpikE-Odets/esx_jewelrobbery'>esx_jewelrobbery</a> - server.lua
Find `RegisterServerEvent('esx_JewelRobbery:policenotify')` and replace
```
RegisterServerEvent('esx_JewelRobbery:policenotify')
AddEventHandler('esx_JewelRobbery:policenotify', function()
    local data = {displayCode = '211', description = 'Robbery', isImportant = 0, recipientList = {'police'}, length = '10000', infoM = 'fa-info-circle', info = 'Vangelico Jewelry Store'}
    local dispatchData = {dispatchData = data, caller = 'Alarm', street = 'Portola Dr, Rockford Hills', coords = vector3(-633.9, -241.7, 38.1)}
    TriggerEvent('wf-alerts:svNotify', dispatchData)
end)
```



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
# Radar documentation

## Getting the radar proxy

By address

```lua
local component = require("component")
local radar = component.proxy("xxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx")
```

By searching through all the components

```lua
local component = require("component")
local radar = nil

for k,v in component.list() do
  local p = component.proxy(k)
  if not (p.isICBM == nil) and p.isICBM("component_radar_station") then
    radar = p
  end
end
```

## Radar Methods

* ```radar.getFrequency() : number```<br>
Returns the frequency the radar operates on.

* ```radar.setFrequency(frequency : number)```<br>
Sets the frequency the radar operates on.

* ```radar.getSafetyRange() : number```<br>
Returns the SafetyRange the radar operates on.

* ```radar.setSafetyRange(range : number)```<br>
Sets the safetyrange of the radar.

* ```radar.getAlarmRange() : number```<br>
Returns the Alarm Range of the radar.

* ```radar.setAlarmRange(range : number)```<br>
Sets the safetyrange of the radar.

* ```radar.getMissiles() : Table```<br>
Returns a table with Missiles currently detected by the radar.
The table has the following format <br>
`{
  {uuid:string, x: number y: number, z : number},
  {uuid:string, x: number y: number, z : number}, ....
}`<br>
Where x,y,z are the coordinates of the missile at the time of the function call and the UUID is a identifier for the missile.

* ```radar.getIncomingMissiles() : Table```<br>
Alias for `radar.getMissiles()`

## Navigation

* [Getting Started](Getting_Started)
* [Example Programs](Example_Programs)
* [Radar Documentation](Radar)
* [EMP Tower Documentation](EMP)
* [Missile Launcher Documentation](Missile_Launcher)
* [Cruise Launcher Documentation](Cruise_Launcher)

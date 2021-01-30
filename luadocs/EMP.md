# EMP Tower documentation

## Getting the EMP proxy

By address

```lua
local component = require("component")
local emp = component.proxy("xxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx")
```

By searching through all the components

```lua
local component = require("component")
local emp = nil

for k,v in component.list() do
  local p = component.proxy(k)
  if not (p.isICBM == nil) and p.isICBM("component_emp_tower") then
    emp = p
  end
end
```

## Radar Methods

* ```emp.getRadius() : number```<br>
Returns the current radius setting of the EMP Tower.

* ```emp.setRadius(r: number)```<br>
Sets the radius of the EMP Tower.

* ```emp.isReady() : boolean```<br>
Returns true if the EMP is ready to fire an EMP, false otherwise.

* ```emp.launch() : boolean```<br>
Will activiate the EMP tower if the EMP is ready.<br>
Returns true if it successfully fired, false otherwise.

* ```emp.getMode():number```<br>
Gets the mode of the EMP Tower,<br>
0 = Both, 1 = Missile, 2 =  Energy

* ```emp.setMode(mode : number)```<br>
Sets the mode of the EMP Tower,<br>
0 = Both, 1 = Missile, 2 =  Energy

## Navigation

* [Getting Started](Getting_Started)
* [Example Programs](Example_Programs)
* [Radar Documentation](Radar)
* [EMP Tower Documentation](EMP)
* [Missile Launcher Documentation](Missile_Launcher)
* [Cruise Launcher Documentation](Cruise_Launcher)
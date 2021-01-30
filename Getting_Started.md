# Getting Started

If you are not yet familiar with LUA and opencomputers check this guide first: [OC Tutorial: Getting Started](https://ocdoc.cil.li/tutorial:oc1_basic_computer)

## Accessing components

There are two ways of accesing the components:

### Adress

You can use the [analyzer](https://ocdoc.cil.li/item:analyzer) to get the address of the components

```lua
local component = require("component")
local proxy = component.proxy("xxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx")
```

!! Know issue, the address of the missile launcher is not persistent accros world reloads. This is not a issue I can fix on my end!!

### Searching

By searching through all the components on and checking if it is a ICBM component.

```lua
local component = require("component")
local proxy = nil

-- Possible values: 
-- "component_missile_launcher", 
-- "component_emp_tower",
-- "component_radar_station", 
-- "component_cruise_launcher"
local component_name = "component_missile_launcher" 

for k,v in component.list() do
  local p = component.proxy(k)
  if not (p.isICBM == nil) and p.isICBM(component_name) then
    proxy = p
  end
end
```

That is it, you are now ready to write your own programs, happy nuking!

### Navigation

* [Example Programs](Example_Programs.md)
* [Radar Documentation](luadocs/Radar.md)
* [EMP Tower Documentation](luadocs/EMP.md)
* [Missile Launcher Documentation](luadocs/Missile_Launcher.md)
* [Cruise Launcher Documentation](luadocs/Cruise_Launcher.md)

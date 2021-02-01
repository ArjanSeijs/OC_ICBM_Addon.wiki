# Missile Launcher documentation

## Getting the launcher proxy

By address

```lua
local component = require("component")
local launcher = component.proxy("xxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx")
```

By searching through all the components

```lua
local component = require("component")
local launcher = nil

for k,v in component.list() do
  local p = component.proxy(k)
  if not (p.isICBM == nil) and p.isICBM("component_missile_launcher") then
    launcher = p
  end
end
```

## Radar Methods


### Getters and setters

* ```launcher.setDetonationHeight(y : number)```<br>
Sets the missile destination height of the missile launcher, only supported by tier 3 and tier 2 launchers, throws exception on 1.

* ```launcher.getDetonationHeight() : number```<br>
Gets the missile destination height of the missile launcher, only supported by tier 3 and tier 2 launchers, throws exception on 1.

* ```launcher.setFrequency(freq: number)```<br>
Set the Frequency of the launcher, only supported by tier 3 launchers, throws exception on tier 2 and 1.

* ```launcher.getFrequency() : number```<br>
Get the Frequency of the launcher, only supported by tier 3 launchers, throws exception on tier 2 and 1.

* ```launcher.getInaccuracy() : number```<br>
Gets the inaccary in block of the launcher, determined by the tier and support frame

* ```launcher.setLockHeight(height: number)```<br>
Set the LockHeight of the launcher, only supported by tier 3 and tier 2 launchers, throws exception on 1.

* ```launcher.getLockHeight() : number```<br>
Get the LockHeight of the launcher, only supported by tier 3 and tier 2 launchers, throws exception on 1.

* ```launcher.setTargetPos(x : number, z : number)```<br>
Sets the missile destination location of the missile launcher

* ```launcher.getTargetPos() : {x : number, z : number}```<br>
Gets the missile destination location of the missile launcher

* ```launcher.getTier() : number```<br>
Gets the launcher tier 1, 2 or 3



### Methods

* ```launcher.isInRange(x : number, y : number) : boolean```<br>
Returns `true` if the position is within the supported range of the missile launcher, `false` otherwise.

* ```launcher.getRange() : number```<br>
Gets the maximum range of the missile launcher

* ```launcher.containsMissile() : boolean```<br>
Returns `true` if a missile is loaded in the missile launcher, `false` otherwise.

* ```launcher.getMissile() : string```<br>
Returns name of the missile if a missile is loaded in the missile launcher, nil otherwise.<br>
Possible values are:<br>
`Conventional_missile, Shrapnel_missile, Incendiary_missile, Debilitation_missile, Chemical_missile, Anvil_missile, Repulsive_missile, Attractive_missile, Fragmentation_missile, Contagious_missile, Sonic_missile, Breaching_missile, Thermobaric_missile, Nuclear_missile, EMP_missile, Exothermic_missile, Endothermic_missile, Anti-Gravitational_missile, Ender_missile, Hypersonic_missile, Antimatter_missile, Red_Matter_missile`

* ```launcher.launch() : boolean```<br>
Launches the missile at the location set by `launcher.setTargetPos`. Returns `true` if the launch succeed, `false` otherwise.

* ```launcher.launch(x : number, z : number) : boolean```<br>
Launches the missile at the the x and z coordinates, overwrites the location set by `launcher.setTargetPos`. Returns `true` if the launch succeed, `false` otherwise.

* ```launcher.launchMissile() : boolean```<br>
Alias for  ```launcher.launch()```

## Navigation

* [Getting Started](Getting_Started)
* [Example Programs](Example_Programs)
* [Radar Documentation](Radar)
* [EMP Tower Documentation](EMP)
* [Missile Launcher Documentation](Missile_Launcher)
* [Cruise Launcher Documentation](Cruise_Launcher)

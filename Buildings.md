**Config location: /plugins/FactionsXL/buildings/Building-Name.yml**

[Resources](https://github.com/Malfrador/FactionsXL/blob/master/src/main/java/de/erethon/factionsxl/economy/Resource.java)

[Materials (for required blocks)](https://papermc.io/javadocs/paper/1.16/org/bukkit/Material.html)

Population-Levels:
* BEGGAR
* PEASANT
* CITIZEN
* PATRICIAN
* NOBLEMEN
```yaml
#
# GENERAL
#
# The name of the building. You can use color codes and spaces (& ...) here
name: Building-Name
# The description of the building. Shown in the /f build menu ingame
description:
 - Line 1 of the lore
 - Line 2
 - You can add as many lines as you want
# The size of the building. The building box is moved upwards by (size / 2), to prevent the building 
# from being sunken into the ground
size: 10
# Faction buildings are special buildings that provide buffs for the entire faction
isFactionBuilding: false

#
# REQUIREMENTS 
# 
# Only buildable in core regions?
coreRequired: false
# Only buildable in the capital region?
capitalRequired: false
# A list of PopulationLevel: amount, required to unlock this building.
requiredPopulation:
  CITIZEN: 500
  PEASANT: 755
# A list of buildings that are required to be able to unlock this building. Uses the building's "name:" value.
requiredBuildings:
  - Building1
  - Building2
# A list of Resource: amount, required to unlock the building. The resources are removed 
# from the /f storage when the building is unlocked.
# FXL-Resources, NOT Minecraft blocks!
unlockCost:
  APPLE: 200
  CHICKEN: 20
# The blocks required for the building to be finished. Material: Amount
requiredBlocks:
  COBBLESTONE: 10
  STONE: 100
  OAK_LOG: 10
  DARK_OAK_LOG: 50
  GOLD_BLOCK: 10

#
# EFFECTS
# 
# A list of effects that the owning faction gets when the building is finished
effects:
  # Name of the effect. Can be anything. A single building can have multiple effects!
  test:
    # If the modifiers below should only apply to the region the building is situated in or the entire faction.
    regionEffect: true
    # The name of the effect. Gets displayed ingame. Effects with the exact same name will be combined.
    # e.g. if you have two buildings that each give the effect "Increased Tax Revenue" to the faction 
    # and both have a value of "+20%" the ingame display will show "Increased Tax Revenue +40%".
    displayName: Best Buff!
    # Should the effect expire? Usually not used for effects from buildings. 0 -> no expiration
    expiration: 0
    # A modifier for the maximum members of the faction. 1.0 -> 100%. Currently useless, as there is no member limit.
    member: 1.0
    # If finishing this building should give any prestige. Ignores regionEffect
    prestige: 0
    # A modifier for the maximum amount of regions a faction can have before it looses stability. 
    regions: 1.0
    # A modifier for the manpower of the faction or region.
    manpower: 1.0
    # Production modifiers from this building. A list of Resources: Percentage. 1.0 -> 100%
    # With the values below, the production of crafts will be increased by 80%, but your tax revenue will suffer.
    production:
      CRAFT: 1.8 
      TAXES: 0.8 
    # It is also possible to use flat buffs instead of percentage-based modifiers.
    # This can be used to only produce certain resources when a specific building has been built. 
    productionBuff:
      PURPUR: 5
    # Consumption modifiers for the population in this region/the faction from this building.
    # A list of Resources: Percentage. 1.0 -> 100%
    consumption:
      EXPERIENCE: 2.5
```
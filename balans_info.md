## Changing buildings and units

You can directly change buildings prices and attributes in
[buildings config file](https://github.com/YaroslavHavrylovych/eafall/blob/develop/eafall/src/main/res/raw/mutants_buildings.xml).

Same is possible for units in
[units config file](https://github.com/YaroslavHavrylovych/eafall/blob/develop/eafall/src/main/res/raw/mutants_units.xml).

## Changing armor/damage

Changing the whole game specific values of armor and damage is possible by modifying java code. To take a look on existing damage and armor types,
take a look on 
[Damage.java](https://github.com/YaroslavHavrylovych/eafall/blob/develop/eafall/src/main/java/com/yaroslavlancelot/eafall/game/entity/gameobject/equipment/damage/Damage.java)
or
[Armor.java](https://github.com/YaroslavHavrylovych/eafall/blob/develop/eafall/src/main/java/com/yaroslavlancelot/eafall/game/entity/gameobject/equipment/armor/Armor.java).

The table of particular damage type to armor type you could find at
[Armor.java](https://github.com/YaroslavHavrylovych/eafall/blob/develop/eafall/src/main/java/com/yaroslavlancelot/eafall/game/entity/gameobject/equipment/armor/Armor.java)
in variable _sArmorSafetyTable_.

The formula of damage calculations is in 
[Armor.java](https://github.com/YaroslavHavrylovych/eafall/blob/develop/eafall/src/main/java/com/yaroslavlancelot/eafall/game/entity/gameobject/equipment/armor/Armor.java),
copied below:

```java
public int getDamage(Damage damage) {
        return (int) (
                (damage.getDamageValue() + damage.getAdditionalDamage())
                        * sArmorSafetyTable[damage.getDamageType().ordinal()][mArmorType.ordinal()]
                        * ((float) (100 - mAdditionalArmor - mArmorValue) / 100));
}
```

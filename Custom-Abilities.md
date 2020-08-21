# File Structure
You need the following nodes:

`Define` - Define the base attributes of the ability.

`Description` - Have the content text be the ability's description.

`CanUse` - Have the content text be `true` or `false`.

`Fitness` - Have the content text be a real number of how likely they should be to use the ability.

`EffectStart` - Called once when the ability is used.

`EffectTarget` - Called once per targeted unit.

`EffectEnd` - Called once after all units have been targeted.
# Loading
### loadAbilityFile(string filename)
Loads a yarn ability file. The file will be under the current story's directory, and have it's file extension read as '.yarn'.

You should call this in PreLoad.yarn for any abilities your story uses.
# Ability Creation
## Defining
### setALongID(int abilityid)
NOTE: use a unique negative number as the abilityid
### setAName(string name)
### setATargetType(int targettype)
### setAType(int abilitytype)
## Can Use Stuff
### getStamina(int personid)
Gets the raw stamina of the person.
### canAttack(int personid)
## Using
### getBasicAttackDamage(int personid)
### getWeapon1(int personid)
Returns the itemid of the weapon in hand one.
### getWeapon2(int personid)
Returns the itemid of the weapon in hand two.
### doesHit(int attacker personid,int defender personid,real accuracy)
### doesHit(int defender personid,int attacker personid,real damage)
### getWeaponBaseDamage(int personid,int weaponid)
### drainStamina(int personid,real amount)
### sufferStablity(int personid,real amount)
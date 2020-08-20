# Essential Functions
## Loading
### loadYarnFile(filename)
Loads a yarn file. The file will be under the current story's directory, and have it's file extension read as '.yarn'.

NOTE: YOU MUST LOAD YARN FILES WITH THIS FUNCTION BEFORE ENTERING THEM. The only exceptions are PreLoad.yarn and StoryStart.yarn, which are loaded for you.
# Person Alteration
## Stats and Skills
### getStat(personid,[statconstant](https://github.com/realDragon11/Project-W/wiki/Constants#stats))
Gets the person's base stat.
### setStat(personid,[statconstant](https://github.com/realDragon11/Project-W/wiki/Constants#stats),amount)
Set the given person's stat to an amount.
### modStat(personid,[statconstant](https://github.com/realDragon11/Project-W/wiki/Constants#stats),amount)
Adds the given person's stat by the amount.
### getSkill(personid,[skillconstant](https://github.com/realDragon11/Project-W/wiki/Constants#skills))
Gets the person's base skill.
### setSkill(personid,[skillconstant](https://github.com/realDragon11/Project-W/wiki/Constants#skills),amount)
Sets the person's base skill.
### modSkill(personid,[skillconstant](https://github.com/realDragon11/Project-W/wiki/Constants#skills),amount)
Adds the given person's skill by the amount.
### getStatEff(personid,[statconstant](https://github.com/realDragon11/Project-W/wiki/Constants#stats))
Gets the person's effective stat.
### getSkillEff(personid,[skillconstant](https://github.com/realDragon11/Project-W/wiki/Constants#skills))
Gets the person's effective skill.
## Abilities
### addAbility(personid,abilityid)
Add the given ability to a person.
### removeAbility(personid,abilityid)
Removes the given ability from a person.
### hasAbility(personid,abilityid)
## Attributes
### heal(personid,percent)
Heals percent/100.0% hp to the person.
### getHp(personid)
Gets the person's hp as a percent (from 0 to 100).
### refreshPerson(personid)
### sleepPerson(personid)
## Gimmicks
### setCanFocus(personid,boolean)
Sets whether or not the person has a focus pool.
### setCanTension(personid,boolean)
Sets whether or not the person has a tension pool.
## Barks
### setBarkFile(personid,filename)
Set the person's bark file to filename, file will be under the current story's directory, and have it's file extension read as '.yarn'.
## Items
### findFirstWeapon(personid,[weaponconstant](https://github.com/realDragon11/Project-W/wiki/Constants#weapons))
Returns the itemid of the first weapon of type weaponconstant, or 0 if none is found.
### findNextWeapon(personid,[weaponconstant](https://github.com/realDragon11/Project-W/wiki/Constants#weapons),weapon{itemid})
Returns the itemid of the next weapon of type weaponconstant, or 0 if none is found.
### equipWeapon(personid,itemid,slot)
|parameter|input|
|---|---|
|personid|The id of the person to equip|
|itemid|The id of the weapon to equip, or 0 to unequip.|
|slot|1 or 2 (which hand)|

Note: While the game won't stop you, you should only equip items that are already in the person's inventory.
### addItem(personid,itemid)
### removeItem(personid,itemid)
# Party Management
## Players
### getPlayerID(slot)
Returns the personid of the player in the playergroup slot.
### getPlayerSize()
Returns how many player characters there are in the party.
### addPlayer(personid)
Add a person to the player group.
### removePlayer(personid)
Removes a person from the player group.
### sleepParty()
### clearParty()
## Foes
### addFoe(personid)
Add a person to the foe group.
### clearFoes()
Clear the foe group.
# Combat
### doCombat()
Start a combat. Setup with other functions- this function should be called after setup to start it.
# Person Making, Saving, and Loading
### makePerson(string type)
| type |
| --- |
|sheriff|
|wolf|
|railer|
|nativebow|
|nativerifle|
### savePersonJSON(personid,filename,boolean saveastemplate)
Saves a person (from it's personid) to a file (file will be under the current story's directory, and have it's file extension set as .json).

`saveastemplate` dictates whether or not it should be a template save (for loading copies) or a real save (for saves).

Said file will be human readable and editable.
### loadPersonCopyJSON(filename)
Loads a copy of a person (with a new personid) from a file (file will be under the current story's directory, and have it's file extension read as .json). Then returns the new person's id.
### savePersonBIN(personid,filename,boolean saveastemplate)
Saves a person (from it's personid) to a file (file will be under the current story's directory, and have it's file extension set as .wper).

`saveastemplate` dictates whether or not it should be a template save (for loading copies) or a real save (for saves).

Said file will NOT be human readable and editable. This is much faster than the corresponding JSON function.
### loadPersonCopyBIN(filename)
Loads a copy of a person (with a new personid) from a file (file will be under the current story's directory, and have it's file extension read as .wper). Then returns the new person's id.

This is much faster than the corresponding JSON function.

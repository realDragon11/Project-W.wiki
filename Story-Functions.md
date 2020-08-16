## setStat(personid,statconstant,amount)
Set the given person's stat to an amount.
## modStat(personid,statconstant,amount)
Adds the given person's stat by the amount.
## getPlayerID(slot)
Returns the personid of the player in the playergroup slot.
## getPlayerSize()
Returns how many player characters there are in the party.
## addPlayer(personid)
Add a person to the player group.
## addFoe(personid)
Add a person to the foe group.
## clearFoes()
Clear the foe group.
## doCombat()
Start a combat. Setup with other functions- this function should be called after setup to start it.
## makePerson(string type)
| type |
| --- |
| blank |
|sheriff|
|wolf|
|railer|
|nativebow|
|nativerifle|
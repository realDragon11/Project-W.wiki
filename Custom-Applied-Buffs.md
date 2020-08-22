# File Structure
You need the following nodes:

`Define` - Define the base attributes of the buff.

`Description` - Have the content text be the buffs's description.

`Effect` - Called whenever stats and buffs need to be recalculated.
# Loading
### aBuffLoadFile(string filename)
Loads a yarn buff file. The file will be under the current story's directory, and have it's file extension read as '.yarn'.
# Buff Creation
## Defining
### setAName(string name)
### setAEndType(int endconstant)
### setAApplyTime(int num)
`-` apply times are applied sooner, `+` apply times are applied later.
### setAClearType(int clearconstant)
## Application
### setABuffTime(int buffid, int turns)
### addABuffAmount(int buffid,any amount)
### applyABuff(int buffid,int personid applier, int personid target)
## Effect
### modStatBoost(int personid,int statconstant,real amount)
### getABuffAmount(int buffid,int amountnumber)
### multDamMult(int personid, real amount)
### multTakeMult(int personid, real amount)
### multDodgeMult(int personid, real amount)
### multAimMult(int personid, real amount)
### multStableMult(int personid, real amount)
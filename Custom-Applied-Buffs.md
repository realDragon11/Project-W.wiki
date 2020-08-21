# File Structure
You need the following nodes:

`Define` - Define the base attributes of the buff.

`Description` - Have the content text be the buffs's description.

`Effect` - Called once after all units have been targeted.
# Loading
### aBuffLoadFile(string filename)
Loads a yarn buff file. The file will be under the current story's directory, and have it's file extension read as '.yarn'.
# Ability Creation
## Defining
### setAName(string name)
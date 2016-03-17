# JoinAlert module

Features:
- Receive an alert when a watched player joins.


### Command(s)
`.join`  

This command is used to toggle the macro in case you want to temporarily disable the join messages.  
**Warning**: As of now, there is no way to adjust the groups other than editing the variables at the top of the file manually.

### Installation instructions
Bind `$$<PMC_Join.txt>` to the **onPlayerJoin** event.  

*Optional*:
Add a *Textarea* named `LastJoined_Ingame` to the **inGame** GUI. This will show a list of *all* players that joined recently; special user groups will be marked with colours.


### Required files
Make sure the following files are inside your ***macros*** folder:
- PMC_Core.txt
- PMC_Internal_Join.txt
- PMC_Join.txt
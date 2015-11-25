# ToolSwitcher module

Features:
- Automated selection of the appropriate mining tool for materials.
- Toggle via a command or a key press (key optional).
- Selects a weapon when pointed at mobs.

**Important**: Due to the way it works, you need to set up your hotbar like this, 1 being the far left:  
1 - Silk touch pickaxe  
2 - Shovel  
3 - Axe  
4 - Sword  
9 - Fortune pickaxe

### Command(s)
`.tool`  

This command is used to toggle the macro in case you want to place blocks or simply not use the macro for now.


### Installation instructions
Bind `$${EXEC(PMC_ToolSwitch.txt,PMC_TS)}$$` to the **onChat** event.  
*Optional*: Bind `$${TOGGLE(@pmctoolswitch)}$$` to any key you wish in order to toggle it with that key.


### Required files
Make sure the following files are inside your ***macros*** folder:
- PMC_Core.txt
- PMC_Internal_ToolSwitch.txt
- PMC_ToolSwitch.txt
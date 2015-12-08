# ToolSwitcher module

Features:
- Automated selection of the appropriate mining tool for materials.
- Toggle via a command or a key press (key optional).
- Selects a weapon when pointed at mobs.


### Command(s)
`.tool`  
`.tool set <tool> <slot>`

Parameter explanation:  
`<needed>`

Without `set`, the command is used to toggle the macro in case you want to place blocks or simply not use the macro for now.  
Using `set` you can set the slot ID of the following \<tool\> items:
- silk (Silk touch pickaxe)
- shovel
- axe
- sword
- fortune (Fortune Pickaxe)

For example, `.tool set fortune 5` would set the slot of the fortune pickaxe to the fifth from the left. This means any materials that can be fortuned (for example coal ore) will be mined using the tool in slot 5.


### Installation instructions
Bind `$${EXEC(PMC_ToolSwitch.txt,PMC_TS)}$$` to the **onJoinGame** event.  
Use `.tool set <tool> <slot>` for the fortune pickaxe, the silk touch pickaxe, the axe, the shovel and the sword.  
*Optional*: Bind `$${TOGGLE(@pmctoolswitch);IF(@pmctoolswitch);LOG("&2&l[&a&lPMC: Mining&2&l]&6 ToolSwitch-Macro &aenabled&6.");ELSE;LOG("&2&l[&a&lPMC: Mining&2&l]&6 ToolSwitch-Macro &cdisabled&6.");ENDIF}$$` to any key you wish in order to toggle it with that key.


### Required files
Make sure the following files are inside your ***macros*** folder:
- PMC_Core.txt
- PMC_Internal_ToolSwitch.txt
- PMC_ToolSwitch.txt
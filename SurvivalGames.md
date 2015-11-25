# SurvivalGames module

Features:
- Automated /sg vote when joining an arena.
- Quick kit selection.


### Command(s)
`.sg vote`  
`.sg kits [Kits]`

Parameter explanation:  
`[optional]`

The vote command enables the automated voting to start a SG match as soon as you join an arena. The kit command stores a list of your preferred kits to give them to you whenever you join a game. You toggle it with `.sg kits` and set kits by adding them as parameters, for example with `.sg kits miqp,bfrpp,pf` - please note that kits **must** be separated with a comma and not with a space.


### Installation instructions
Bind `$$<PMC_Stats.txt>` to the **onChat** event if you haven't already done so for the Statistics module.


### Required files
Make sure the following files are inside your ***macros*** folder:
- PMC_Core.txt
- PMC_Internal_SG.txt
- PMC_Stats.txt
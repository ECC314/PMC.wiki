# Statistics
The Statistics module has been designed to keep track of various types of data.

Features:
- Statistics about voting, farming, mining and general chat analysis.
- Automated calculation of mined/farmed items since the last statistics reset.

**Warning**: Due to its size, the statistics module *may* slow down the game when used.


### Command(s)
`.stats [reset] <type>`  

Parameter explanation:  
`<needed> [optional]`

Available types are "farming", "mining", "voting" and "chat". Adding a "reset" in front of any of these types resets the corresponding variables. An example command would be `.stats mining` to show statistics about mined materials, while `.stats reset farming ` would reset the amount of all kinds of farmed crops back to zero.

Existing command aliases:   
`.stats` = `.stat` = `.statistic` = `.statistics`


### Installation instructions
Bind `$$<PMC_Stats.txt>` to the **onChat** event.  
Bind `$$<PMC_Stats.txt>` to the **onPickupItem** event.


### Required files
Make sure the following files are inside your ***macros*** folder:
- PMC_Core.txt
- PMC_Internal_Stats.txt
- PMC_Stats.txt

---------
Example screenshot of `.stats voting`:  
![Voting statistics](http://i.imgur.com/DBh6NMz.png)
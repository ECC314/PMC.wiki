# Timer module

Features:
- Define the timer setting in hours, minutes and seconds.
- Alert in chat once time runs out.
- Optional countdown display label.
- The ability to pause the timer.


### Command(s)
`.timer [<hours>h] [<minutes>m] [<seconds>s]`  
`.timer pause`


Parameter explanation:  
`<needed> [optional]`


The time can be given in hours, minutes, and seconds. "2h 10m 21s" is an example. If a value is zero, it can be omitted. "2h 21s", "21s" or "10m 21s" is equally acceptable. However, the order of parameters must not be changed. "1m 14s 2h" will not work. Using large numbers - e.g. "3600s" instead of "1h" - works fine.


### Installation instructions
Bind `$${EXEC(PMC_Timer.txt,"PMC Timer module")}$$` to the **onJoinGame** event.  

*Optional*:
Add a *Label* named `TimerDisplay` to the **inGame** GUI. Use `&6Timer: &e%%` as label text and `@#pmctimertime` as binding. This will show the countdown.


### Required files
Make sure the following files are inside your ***macros*** folder:
- PMC_Core.txt
- PMC_Internal_Timer.txt
- PMC_Timer.txt
# ShoutIgnore module

Features:
- Toggle the visibility of \[SHOUT\] messages if you wish to ignore them.

**Warning**: This module is installed differently compared to others. See below.


### Command(s)
`.shout`  


This module is designed to ignore shout messages as the forum has shown that quite a few players would like a macro that can filter shouts from chat.


### Installation instructions
Go to the keyboard map, click the menu at the top left. Select "Edit Chat Filter".
Add `IF(@pmcshout);IFMATCHES(%CHATCLEAN%,"\*\*\*\[SHOUT\]\*\*\* .*");FILTER();ENDIF;ENDIF` to the appearing file.
**Important**: This macro must ***not*** be encased in $${ }$$.


### Required files
Make sure the following files are inside your ***macros*** folder:
- PMC_Core.txt
- PMC_Internal_Shout.txt
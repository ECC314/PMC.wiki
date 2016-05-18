# Setting up PMC
The PMC_Core.txt file is the basis for any other module.   
The PMC_Init.txt file exists to define required variables when you join the game.  
For the modules, see their respective wiki pages.

Features:
- Command-based execution of commands.
- The ability to add multiple modules which are referenced by the core file.

The core and the initialization files do not provide any 'user-wanted' functionality and need to be extended by using any of the modules.


### Command(s)
`.about`  
`.help [chapter]`

Parameter explanation:  
`<required> [optional]`

Available help chapters are listed on the `.help` page.

Existing command aliases:   
`.about` = `.help pmc`


### Installation instructions
It is recommended to place all .txt files obtained from the [.zip file](https://github.com/ECC314/PMC/archive/master.zip) (except the README file) inside  
`.minecraft/liteconfig/common/macros` (referenced as the ***macros*** folder later on) to prevent any issues with missing files.

Bind `$$<PMC_Core.txt>` to the **onSendChatMessage** event.  
Important: Make sure that you actually select *onSendChatMessage* and not the similar *onChat*.

Bind `$$<PMC_Init.txt>` to the **onJoinGame** event.

### Required files
Make sure the following files are inside your ***macros*** folder:
- PMC_Core.txt
- PMC_Init.txt
- PMC_Internal_Help.txt

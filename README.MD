# ZBOT
Small Simple SourceMod plugin for Counter-Strike: Global Offensive server that helps you to setup competitive match like on faceit or ESL. Good for PCW server.  
You dont need to install additional tools/servers like other for other plugins/bots.

**NOTICE: The plugin was created in 2017/2018 and I haven't tested it with newer versions of SourceMod or CS:GO. However, it's a simple plugin, so it should work.**

## CONTENT
| FOLDER        | DESC                                  |
| ----          | ----                                  |
| zBotC/zBot.sp | WIP version (ALPHA)                   |
| zBotC/zBot/   | First working implementation (ALPHA)  |
| ZBOTV2/       | Rewritten better version (v1.0*)      |
| ZBOT_TEST/    | Playground for experiments (TEST)     |

\* Actually it's 0.49.1, because I wanted to improve a few more things, but I didn't find the time for it. So we can call it version 1.0 or 2.0

## Building
To build this plugin you need Source Pawn compiler.  
First download SourceMod package ([sourcemod.net/downloads.php](https://www.sourcemod.net/downloads.php?branch=stable)).  
Then unzip and go to folder addons/sourcemod/scripting. In here you should find example scripts and pawn compiler `spcomp`.

Then copy the script file you want to compile into this folder (sourcemod/scripting) and run the command
``` sh
spcomp <source code file>
```

for example
``` sh
spcomp zbot.sp
```

More information about compiling scripts can be found here [wiki.alliedmods.net/Compiling_SourceMod_Plugins](https://wiki.alliedmods.net/Compiling_SourceMod_Plugins)

Licensed under the GNU General Public License 3.0.
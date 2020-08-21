# ZBOT VERSION 2
This is rewritten version of my own plugin. Its more clean and optimised and a little bit smaller (600+ lines, not 1100++).

## SETUP
In line 255 you can set your server ip and port, to have fast copy paste command for other players to join. Plugin was intended only for my personal use, so I hardcoded some values.
Also you should configure groups or user permissions for some commands like zbot create. So only admins/moderators can use it.

### Chat Commands
Every command need to start with '!' or '.' Ex. `!ready` or `.ready`
- During warmup (before match starts)
  - !ready \- Indicates that your team is ready to play
  - !unready \- Indicates that your team is not ready to play
- After knife round (available only for team that won knife round)
  - !switch \- Switches side where team starts
  - !stay \- You stay on your side
- Available during match
  - !pause \- Pauses the match (no time limit for pause)
  - !unpause \- Unpauses the match (agreement of both sides is needed to unpause match)


### Console Commands
- zbot
  - create \- Create match
  - forceready \- forces ready state for both teams
  - forceunpause \- like the name says, unpause mach no confirmation from teams is needed
  - update \- updates teams names, and server password with values configured via plugin CVars
  - delete \- delete match, you can also type **cancel**

### Custom ConVars
Default values are in parentheses.
- zbot_demo (1) \- Turn on/off demo recording ***!YOU NEED TO SETUP GOTV!***
- zbot_knife (1) \- Turn on/off knife round
- zbot_pass ("pcw") \- Changes server password during match so no one will join to the server after match and you can practise in peace
- zbot_config ("esl5on5.cfg") \- File name for config that should be loaded when match starts
- zbot_team1 ("Team1") \- Name for first team
- zbot_team2 ("Team2") \- Name for second team

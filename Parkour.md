Parkour is a minigame we all know and some love.

Mainly because it can be very hard to accomplish a course and win it.

The basic idea behind the minigame is to jump over a course of blocks and avoid so called fail blocks.
Common fail blocks include but are not limited to: water lava and void.

`#################################################`
`#           Name: NewParkour                    #`
`#           Config Version: 1.2                 #`
`#           Only change this if i say so!       #`
`#           ConfigRelation: Parkour             #`
`#################################################`
`#Quick note:`
`#Parkour is setup to work with puchases.`
`#This means you need credits/cash to "buy" an arena`
`#For this plugin to work you need PointsAPI OR Vault`
`#If you don't want people to pay for an arena just set`
`#the points for that arena to 0 on the sign.`
`#info on how pointsapi works can be found here:`
`#https://www.spigotmc.org/resources/pointsystem-api.20241/`
``
`Settings:`
`  parkourcmdonly: '&9Only use &6/parkour &9commands!'`
`  prefix: '&6[&9Parkour&6]'`
`  color1: '&9'`
`  color2: '&6'`
`  console: 'Command may only be used ingame'`
`  reloaded: '&9You reloaded the configuration file'`
`  notingame: '&9You are not ingame'`
`  signcreated: '&9Successfully created &6{0} &9sign'`
`  noperm: '&9You dont have permission to do this'`
`  created: '&9Succesfully created arena &6{0}'`
`  exists: '&9Arena &6{0} &9already exists'`
`  noexist: '&9Arena &6{0} &9does not exist'`
`  removed: '&9Successfully removed arena &6{0}'`
`  joined: '&9You joined the arena &6{0}'`
`  left: '&9You left the arena &6{0}'`
`  hidden: '&9You are now hiding players'`
`  lobbyset: '&9Set the &6Lobby world &9to world &6{0}'`
`  nolobby: '&4No lobby set. Access denied'`
`  nopoints: '&9Insufficient points to buy &6{0}&9!'`
`  showing: '&9You are now showing players'`
`  checkpoint: '&9You reached a checkpoint'`
`#Valid options: "points"(PointSystemAPI) and "money"(Vault)`
`#This option is used for purchasing the arena.`
`  currency: "points"`
`  checkpointrespawn: '&9Respawned at last checkpoint'`
`  respawnstart: '&9You respawned at the start'`
`  finished: '&6{0} &9Finished Arena &6{1} &9in Parkour'`
`  notonline: '&9Player &6{0} &9is not online We are working on a fix sorry for any inconvinience'`
`  timedcommand: '&9Please don''t spam this command!'`
`  commandset: '&6Command for arena &9{0} &6set in config under &9{1}'`
`  purchased: '&3Succesfully purchased arena &9{0}'`
`  pluginsign: '&3This sign already belongs to &9{0}&3.'`
`  guiset: '&3New Gui title set to &9{0}'`
`  guilength: '&4Gui Title may be a maximum of 15 letters'`
`  recordbroken: '&9{0} &3just broke the record on arena &8{1} &3with a time of &9{2}'`
`  help:`
`  - '&9&m=-======-=&6[&9Parkour&6]&9&m=-======-='`
`  - '&6/pk leave/quit &9- To leave the arena'`
`  - '&9&m=-======-=&6[&9Parkour&6]&9&m=-======-='`
`  helpadmin:`
`  - '&9&m=-======-=&6[&9Parkour&6]&9&m=-======-='`
`  - '&6/pk create <arena> &9- Creates the arena <arena>'`
`  - '&6/pk delete/remove <arena> &9- Removes an arena'`
`  - '&6/pk setcommand <arena> &9- Allows for commands on that location'`
`  - '&6/pk setlobby &9- Sets the lobby world at your location'`
`  - '&6/pk admin &9- Returns only the admin commands'`
`  - '&6/pk addsign <arena> &9- Create join sign for arena'`
`  - '&6/pk addleader <arena> &9- Sets the leaderboard for that arena'`
`  - '&9&m=-======-=&6[&9Parkour&6]&9&m=-======-='`
``
`Signs:`
`  line1: '&6%arena%'`
` line2: '&9Join'`
`LeaderboardSign:`
`  line1: '&6%arena%' #%player% is also valid`
`  line2: '&9Time'`
`  line3: '&3%time%' #Time returns in 00:00:00 form.`
``
`Scoreboard:`
`  Title: '&3===[&9BearCraft&3]==='`
`  List:`
`  - '&3Arena:'`
`  - '&9%arena%'`
`  - '&8'`
`  - '&3Time:'`
`  - '&9%time%'``
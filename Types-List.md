This is a list of all the types included with the controller (may not be up to date so be careful)

Properties with (???) have no proper description and sometimes are rather speculative
#### TMChallenge
- string `id` - The challenge UId
- string `name` - The challenge name
- string `fileName` - The challenge file location (Relative to `GameData/Tracks` directory)
- string `author` - The challenge author
- string `environment` - The challenge environment (`Stadium`, `Desert`, etc.)
- string `mood` - The challenge mood (`Sunrise`, `Night`, etc.)
- number `bronzeTime` - The bronze medal time
- number `silverTime` - The silver medal time
- number `goldTime` - The gold medal time
- number `authorTime` - The author medal time
- number `copperPrice` - The coppers 'price' of the track
- boolean `lapRace` - Whether the track is a multilap
- number `lapAmount` - Amount of laps
- number `checkpointsAmount` - Amount of checkpoints
#### TMCall
- string `method` - Dedicated server method name
- any[] `params?` - Optional parameters for the specified method
- boolean `expectsResponse?` - Whether to wait for the response from the server
#### TMCheckpoint
- number `index` - Checkpoint index
- number `time` - Time at which the checkpoint was crossed
- number `lap` - Current player lap
#### TMCommand
- string[] `aliases` - Possible aliases for a command
- string `help?` - Optional help for a command
- Function `callback` - Function to be executed
- number `privilege` - Privilege level for a command
#### TMDedi
- string `login` - Login of the Dedimania record holder
- string `nickName` - Nickname of the Dedimania record holder
- number `score` - Time of the Dedimania record
- number[] `checkpoints` - Checkpoint times of the Dedimania record
#### TMEvent
- string `event` - The event name
- Function `callback` - Function to be executed
#### TMGame
- number `gameMode` - Number of the gamemode
- number `chatTime` - Amount of time (in msec) to be spent at scoretable
- number `challengeNo` - Amount of challenges in the playlist
- number `roundsPointsLimit` - Amount of points to end the map in rounds mode
- boolean `roundsUseNewRules` - Use "New Rules" (???) in rounds mode
- number `roundsForcedLaps` - Amount of forced laps in rounds mode
- number `timeAttackLimit` - Amount of time (in msec) to be spent in race
- number `timeAttackSynchStartPeriod` - Amount of time (in msec) to be added to the start countdown
- number `teamPointsLimit` - Amount of points to end the map in teams mode
- number `teamMaxPoints` - Same as above (???)
- boolean `teamUseNewRules` - Use "New Rules" (???) in teams mode
- number `lapsNo` - Amount of laps on the current track (laps mode only???)
- number `lapsTimeLimit` - Amount of time left for players to finish the track after the leader in laps mode (???)
- number `finishTimeout` - Amount of time left for players to finish the track after the leader in rounds mode (???)
- number `allWarmUpDuration` - Duration of the warm-up in rounds mode
- boolean `disableRespawn` - Whether respawning on the checkpoints is disabled
- boolean `forceShowAllOpponents` - Whether to force display of all opponents
- number `roundsPointsLimitNewRules` - Amount of points to end the map in rounds mode when using "New Rules" (???)
- number `teamPointsLimitNewRules` - Amount of points to end the map in teams mode when using "New Rules" (???)
- number `cupPointsLimit` - Amount of points to be gained to win in cup mode
- number `cupRoundsPerChallenge` - Amount of times the challenge will be replayed until skip in cup mode
- number `cupWinnersNo` - Amount of winners in cup mode (???)
- number `cupWarmUpDuration` - Duration of the warm-up in cup mode
#### TMMessage
- string `id` - Identifier of the message
- string `login` - Message author login
- string `text` - Text of the message
- Date `date` - Timestamp of the message
#### TMPlayer
- string `login` - Login of the player
- string `nickName` - Nickname of the player
- string `nation` - Nation of the player (top level, no subregions)
- string `nationCode` - Three-letter code of the player's nation (in-game codes are used)
- number `timePlayed` - Amount of time the player spent on the server (database value)
- number `joinTimestamp` - Timestamp indicating the beginning of the last player session
- TMCheckpoint[] `checkpoints` - Current player checkpoints
- number `visits` - Amount of player visits
- number `wins` - Amount of wins the player had
- number `privilege` - Privilege level of the player
- boolean `isSpectator` - Whether the player is in spec-mode
#### TMRecord
- string `challenge` - UId of the map
- string `login` - Login of the record holder
- number `score` - Time of the record
- Date `date` - Timestamp of the record
- number[] `checkpoints` - Checkpoint times of the record
#### TODO
This is a list of all the types included with the controller (may not be up to date so be careful)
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
- number `roundsPointsLimit` - Amount of points to end one round
- boolean `roundsUseNewRules` - Use "New Rules" (?) in rounds-based gamemodes
- number `roundsForcedLaps` - Amount of forced laps in rounds-based gamemodes
- number `timeAttackLimit` - Amount of time (in msec) to be spent in race
ЕЩВЩЕЩВЕЩ
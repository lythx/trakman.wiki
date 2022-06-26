This is a list of all the types included with the controller (may not be up to date so be careful)

Properties with (???) have no proper description (as in, I have no clue what it means)
## Basic types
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
- { name: string, type?:  'int' | 'double' | 'boolean' | 'time' | 'multiword', optional?: true}[] `params?` - Optional parameters for a command 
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
- number `playerId` - Identifier of the player
- string `login` - Login of the player
- string `nickName` - Nickname of the player
- string `nation` - Nation of the player (top level, no subregions)
- string `nationCode` - Three-letter code of the player's nation (in-game codes are used)
- string `region` - Full zone of the player
- number `timePlayed` - Amount of time the player spent on the server (database value)
- number `joinTimestamp` - Timestamp indicating the beginning of the last player session
- TMCheckpoint[] `checkpoints` - Current player checkpoints
- string `ip` - Internet protocol (version 4) address of the player
- boolean `isUnited` - Whether player account is united
- number `visits` - Amount of player visits
- number `wins` - Amount of wins the player had
- number `privilege` - Privilege level of the player
- boolean `isSpectator` - Whether the player is in spec-mode
#### TMRecord
- string `challenge` - The challenge UId
- string `login` - Login of the record holder
- number `score` - Time of the record
- Date `date` - Timestamp of the record
- number[] `checkpoints` - Checkpoint times of the record
#### TMVote
- string `mapId` - The map UId
- string `login` - The player login
- number `vote` - The vote value
- Date `date` - The date of the vote
## TMX types
These are the types used by TM Exchange service
#### TMXComment
- string `author` - Comment author (???)
- string `text` - Comment text (???)
- Date `date` - Comment date
#### TMXFileData
- string `name` - Name of the file
- string `content` - Contents of the file (toString()'d)
#### TMXReplay
- number `id` - Identifier of the replay
- number `userId` - Identifier of the TMX user
- string `name` - Name of the TMX user
- number `time` - Time of the replay
- Date `recordDate` - Date at which the replay was submitted
- Date `trackDate` - Date at which the track was last updated
- any `approved` - (???)
- number `leaderboardScore` - Leaderboard score of the replay (LB points)
- any `expires` - (???)
- any `lockspan` - (???)
- string `url` - Download URL of the replay
#### TMXTrackInfo
- number `id` - Identifier of the track
- string `name` - Name of the track
- number `authorId` - Identifier of the track author
- string `author` - Name of the track author
- Date `uploadDate` - Date at which the track was first uploaded
- Date `lastUpdateDate` - Date at which the track was last updated
- string `type` - Track type (`Stunts`, `Platform`, `Normal`, etc.)
- string `environment` - Track environment (`Stadium`, `Coast`, etc.)
- string `mood` - Track mood (`Night`, `Sunrise`, etc.)
- string `style` - Track style (`LOL`, `Fullspeed`, etc.)
- string `routes` - Track routes (`Single`, `Multi`, etc.)
- string `length` - Approximate track length (author time dependent)
- string `difficulty` - Track difficulty (`Lunatic`, `Hard`, etc.)
- number `leaderboardRating` - Current leaderboard rating of the track
- string `game` - Game for which the track was built (???)
- string `comment` - Author comments for the track
- number `commentsAmount` - Amount of user comments on the track
- number `awards` - Amount of user awards on the track
- string `pageUrl` - TM Exchange URL of the track
- string `screenshotUrl` - Custom user screenshot URL
- string `thumbnailUrl` - Default track thumbnail URL
- string `downloadUrl` - Track download URL
- TMXReplay[] `replays` - Currently available replays on the track
## Event return types
#### BeginChallengeInfo
Readonly version of `TMChallenge` with:
- TMRecord[] `records` - Current challenge records
#### ChallengeDedisInfo
Readonly version of `TMChallenge` with:
- TMDedi[] `dedis` - Current challenge Dedimania records
#### CheckpointInfo
Readonly fusion of `TMPlayer` & `TMCheckpoint`
#### DediRecordInfo
Readonly fusion of `TMPlayer` & `TMDedi` with:
- number `position` - Position of the player
- number `previousPosition` - Previous position of the player (`-1` if none)
- number `previousScore` - Previous score of the player
#### EndChallengeInfo
Same as `TMChallenge` with:
- TMRecord[] `records` - Current challenge records
- boolean `isRestarted` - Whether challenge is being restarted
- boolean `wasWarmUp` - Whether previous race was a warm-up (???)
- boolean `continuesOnNextChallenge` - Whether the race should skip to the next map (cup mode???)
#### FinishInfo
Readonly fusion of `TMPlayer` & `TMRecord` without Date `date`
#### GameInfo
Readonly version of `TMGame`
#### InfoChangedInfo
- string `login` - The player login
- string `nickName` - The player nickname
- number `id` - The player identifier
- number `teamId` - The player team identifier (???)
- number `ladderRanking` - The player ladder ranking
- number `forceSpectator` - The player forcespec mode (???)
- boolean `isReferee` - Whether the player is a referee
- boolean `isPodiumReady` - (???)
- boolean `isUsinStereoscopy` - (???)
- boolean `isManagedByOtherServer` - (???)
- boolean `isServer` - Whether the player is ... the server ..?
- boolean `hasPlayerSlot` - Whether the player has a reserved player slot
- boolean `isSpectator` - Whether the player is a spectator
- boolean `isTemporarySpectator` - (???)
- boolean `isPureSpectator` - (???)
- boolean `autoTarget` - Whether the player has autotarget in spec-mode
- number `currentTargetId` - Identifier of the player currently being watched by the spectator
#### JoinInfo
Readonly version of `TMPlayer`
#### LeaveInfo
Readonly version of `TMPlayer` without boolean `isSpectator`, with:
- number `sessionTime` - Amount of time the player spent on the server
#### ManialinkClickInfo
Readonly version of `TMPlayer` with:
- number `answer` - ActionID of the clicked manialink
#### MessageInfo
Readonly version of `TMPlayer` with:
- string `text` - The message text
#### RecordInfo
Readonly fusion of `TMPlayer` & `TMRecord`
- number `position` - Position of the player
- number `previousPosition` - Previous position of the player (`-1` if none)
- number `previousScore` - Previous score of the player
## Miscellaneous types
#### CallResponse
- string `method` - The executed method name
- any[] `params` - Returned parameters for the method
#### DBPlayerInfo
Readonly version of `TMPlayer` without number `joinTimestamp`, boolean `isSpectator` & TMCheckpoint[] `checkpoints`
#### LocalRecord
Same as `RecordInfo` without number `previousPosition` & number `previousScore`
#### ServerInfo
- string `name` - The server name
- string `comment` - The server comment
- string `password` - The server player password
- string `passwordForSpectator` - The server spectator password
- number `currentMaxPlayers` - Current round max players amount
- number `nextMaxPlayers` - Next round max players amount
- number `currentMaxSpectators` - Current round max spectators amount
- number `nextMaxSpectators` - Next round max spectators amount
- boolean `isP2PUpload` - Whether peer-to-peer upload is enabled
- boolean `isP2PDownload` - Whether peer-to-peer download is enabled
- number `currentLadderMode` - Current round ladder mode (`1` = Enabled, `0` = Disabled)
- number `nextLadderMode` - Next round ladder mode (`1` = Enabled, `0` = Disabled)
- number `currentVehicleNetQuality` - Current round vehicle quality (`1` = Good, `0` = Bad)
- number `nextVehicleNetQuality` - Next round vehicle quality (`1` = Good, `0` = Bad)
- number `currentCallVoteTimeOut` - Current round callvote timeout time
- number `nextCallVoteTimeOut` - Next round callvote timeout time
- number `callVoteRatio` - Current callvote ratio
- boolean `allowChallengeDownload` - Whether challenge downloads are enabled
- boolean `autoSaveReplays` - Whether replay autosaving is enabled
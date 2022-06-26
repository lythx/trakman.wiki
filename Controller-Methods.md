## General information
It is adviced that you use the controller methods to not add any useless imports of core services.

As mentioned before, if you feel like something is missing from here, [submit an issue](https://github.com/felacek/trakman/issues).

Make sure you have this at the top of the file first:
```typescript
import { TRAKMAN as TM } from '../src/Trakman.ts' // TBD
```
## Methods list
May not be entirely up to date, always double check the relevant files.
#### Getters
- `TM.gameInfo: TMGame` - Returns an object containing various information about game state
- `TM.players: TMPlayer[]` - Returns an array of objects containing information about current server players
- `TM.localRecords: LocalRecord[]` - Returns current track local records
- `TM.dediRecords: TMDedi[]` - Returns current track Dedimania records
- `TM.liveRecords: FinishInfo[]` - Returns best finish times for current round
- `TM.records: TMRecord[]` - Returns an array of all records
- `TM.challenge: TMChallenge` - Returns current challenge information
- `TM.messages: TMMessage[]` - Returns recent messages information
- `TM.colours: object` - Returns an object containing various colours as keys, and their 3-digit hexes as values. Useful for text colouring in plugins
- `TM.palette: object` - Returns an object containing the current server palette
- `TM.challenges: TMChallenge[]` - Returns all server challenges information
- `TM.challengeQueue: TMChallenge[]` - Returns the current map queue
- `TM.previousChallenges: TMChallenge[]` - Returns previously played maps
- `TM.commandList: TMCommand[]` - Returns available chat commands
- `TM.banlist: []` - Returns list of currently banned players
- `TM.blacklist: []` - Returns list of currently blacklisted players
- `TM.guestlist: []` - Returns list of current guests
- `TM.mutelist: []` - Returns list of currently muted players
- `TM.TMXPrevious: (TMXTrackInfo | null)[]` - Returns list of previous challenges (info fetched from TMX)
- `TM.TMXCurrent: TMXTrackInfo | null` - Returns current challenge (info fetched from TMX)
- `TM.TMXNext: (TMXTrackInfo | null)[]` - Returns list of next challenges (info fetched from TMX)
- `TM.jukebox: TMChallenge[]` - Returns list of current challenges in the queue
- `TM.votes: TMVote[]` - Returns list of votes
- `TM.voteRatios: {mapId, voteRatio}` - Returns vote ratios
#### Utils
- `TM.Utils.getTimeString(time: number): string` - Returns properly formatted time
- `TM.Utils.getPositionString(pos: number): string` - Returns position string with ordinal suffix
#### Dedicated server communication
- `TM.call(method: string, params?: any[]): Promise<any[] | Error>` - Calls a dedicated server method. Throws error if the server responds with error
- `TM.callNoRes(method: string, params?: any[]): void` - Calls a dedicated server method and ignores the response
- `TM.multiCall(...calls: TMCall[]): Promise<CallResponse[] | Error>` - Calls multiple dedicated server methods in one `system.multicall` call. Throws error if the server responds with error
- `TM.multiCallNoRes(...calls: TMCall[]): void` - Calls multiple dedicated server methods in one `system.multicall` call and ignores the response

##### Multicall example:
```typescript
const res: CallResponse[] = await TM.multiCall({
 method: 'ForceSpectator',
 params: [{ string: info.login }, { int: 1 }]
},
{
 method: 'ForceSpectator',
 params: [{ string: info.login }, { int: 0 }]
},
{
 method: 'ChatSendServerMessage',
 params: [{ string: `$g[${info.nickName}$z$s$g] Away from keyboard!` }]
})
```
Or if you're into creating some useless variables:
```typescript
const c1: TMCall = { method: 'ForceSpectator', params: [{ string: info.login }, { int: 1 }] } 
const c2: TMCall = { method: 'ForceSpectator', params: [{ string: info.login }, { int: 0 }] }
const c3: TMCall = { method: 'ChatSendServerMessage', params: [{ string: `$g[${info.nickName}$z$s$g] Away from keyboard!` }] }
const res: CallResponse[] = await TM.multiCall(c1, c2, c3)
```
#### Administration
- `TM.setPrivilege(login: string, privilege: number): void` - Changes the specified player privilege
- `TM.addToBanlist(ip: string, login: string, callerLogin: string, reason?: string, expireDate?: Date): void` - Adds a player to the banlist
- `TM.addToBlacklist(login: string, callerLogin: string, reason?: string, expireDate?: Date): void` - Adds a player to the blacklist
- `TM.addToMutelist(login: string, callerLogin: string, reason?: string, expireDate?: Date): void` - Adds a player to the mutelist
- `TM.addToGuestlist(login: string, callerLogin: string): void` - Adds a player to the guestlist
- `TM.removeFromBanlist: (login: string): void` - Removes a player from the banlist
- `TM.removeFromBlacklist: (login: string): void` - Removes a player from the blacklist
- `TM.removeFromMuteist: (login: string): void` - Removes a player from the mutelist
- `TM.removeFromGuestlist: (login: string): void` - Removes a player from the guestlist
#### Other methods
- `TM.getTitle(player: any)` - Gets the player title (from login)
- `TM.strip(str: string, removeColours?: boolean)` - Strip formatting from the given string. Optionally remove colours
- `TM.msToTime(ms: number)` - Convert milliseconds to human-readable time
- `TM.getPlayer(login: string): TMPlayer | undefined` - Returns an object containing information about specified player or undefined if player is not on the server
- `TM.fetchPlayer(login: string): Promise<any | undefined>` - Searches the database for player information, returns object containing player info or undefined if player isn't in the database
- `TM.getPlayerRecord(login: string): TMRecord | undefined` - Returns an object containing information about specified player's record on current map or undefined if the player doesn't have a record
- `TM.getPlayerDedi(login: string): TMDedi | undefined` - Returns an object containing information about specified player's Dedimania record on current map or undefined if the player doesn't have a record
- `TM.getPlayerMessages(login: string): TMMessage[]` - Returns an array of objects containing information about recent messages from a specified player
- `TM.sendMessage(message: string, login?: string): void` - Sends a server message. If login is specified the message is sent only to login, otherwise it's sent to everyone
- `TM.sendManialink(manialink: string, login?: string, deleteOnClick?: boolean, expireTime?: number): void` - Sends a server manialink. If login is specified the manialink is sent only to login, otherwise it's sent to everyone
- `TM.addCommand(command: TMCommand): void` - Registers a chat command
- `TM.addListener(event: string, callback: Function): void` - Registers a callback on specified event
- `TM.addChallenge(fileName: string): Promise<TMChallenge | Error>` - Adds a challenge to the playlist
- `TM.randomUUID(): string` - Returns a random UUID
- `TM.safeString(str: string): string` - Escapes HTML characters
- `TM.queryDB(query: string): Promise<any[] | Error>` - Queries the database with specified query
- `TM.getTMXTrackInfo(trackId: string): Promise<TMXTrackInfo | Error>` - Returns TMX track info
- `TM.fetchTrackFileByUid(trackId: string): Promise<TMXFileData | Error>` - Fetches the track from TMX via its UId
- `TM.error(...lines: string[]): void` - Sends an error message to the console
- `TM.fatalError(...lines: string[]): void` - Sends an error message to the console and exits the process
- `TM.addToJukebox(challengeId: string): void` - Adds the specified challenge to queue
- `TM.removeFromJukebox(challengeId: string): void` - Removes the specified challenge from the queue
- `TM.openManialink(id: number, login: string): void` - Emits the ManialinkClick event and provides info to it
- `TM.fetchWebServices(login: string): Promise<any | Error>` - Fetches information about a player from TMWS
- `TM.nickNameToLogin(nickName: string): string | undefined` - Matches player nickname to login
- `TM.addProxy(methods: string[], callback: Function): void` - Adds a proxy (szymek plz edit this)
- `TM.removeRecord(login: string, challengeId: string): Promise<any[]>` - Removes a record on the specified map
- `TM.removeAllRecords(challengeId: string): Promise<any[]>` - Removes all records on the specified map
- `TM.parseParamTime(timeString: string): number | null` - Parses `time` type parameter
- `TM.addVote(mapId: string, login: string, vote: number): Promise<void>` - Adds a player vote to the specified map
- `TM.fetchVotes(mapId: string): Promise<TMVote[]>` - Fetches votes for a map

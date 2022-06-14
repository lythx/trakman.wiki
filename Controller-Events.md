## General information
Events prefixed with `Controller` are emitted from the controller, rest are emitted directly from the dedicated server.

**USE CONTROLLER EVENTS IF THEY ARE AVAILABLE**

They exist to reduce number of database and client calls, as they call them once (if needed) and pass the result in arguments.

In some cases using dedicated server event instead of controller event might even cause errors, as the order of actions performed by the core and the plugins will be unclear.

Controller events pass an interface in arguments, dedicated server events pass array (any[]).

When using controller events, you should set the callback function argument to a given type from the list below to get some info about the passed object's arguments and types, which will also allow your IDE to help you. Example: 
```typescript 
import { TRAKMAN as TM } from '../src/Trakman.js'

const event  = 'Controller.PlayerJoin'
const callback = (player: JoinInfo) => {
  TM.sendMessage(`Welcome ${player.nickName}`)
}
TM.addListener(event, callback)
```
## Events list
See the [list of types](https://github.com/felacek/trakman/wiki/Types-List) for additional information regarding returned parameters.
- `Controller.Ready` (no params) - Triggered on startup, after all core services are ready
- `Controller.PlayerChat` (MessageInfo) - Triggered after every player message
- `Controller.PlayerJoin` (JoinInfo) - Triggered after player joins the server
- `Controller.PlayerLeave` (LeaveInfo) - Triggered after player leaves the server
- `Controller.PlayerRecord` (RecordInfo) - Triggered after player gets a local record
- `Controller.PlayerFinish` (FinishInfo) - Triggered after every player finish
- `Controller.PlayerInfoChanged` (InfoChangedInfo) - Triggered after player state changes
- `Controller.ManialinkClick` (ManialinkClickInfo) - Triggered when player clicks a manialink which has an actionID
- `Controller.PlayerCheckpoint` (CheckpointInfo) - Triggered after player gets a checkpoint
- `Controller.BeginChallenge` (BeginChallengeInfo) - Triggered when new challenge starts
- `Controller.EndChallenge` (EndChallengeInfo) - Triggered when challenge ends
- `Controller.DedimaniaRecords` (ChallengeDedisInfo) - Triggered after dedimania records get fetched

## Dedicated server events
These events do not have a controller counterpart either because they are undone yet, unneeded or simply too obscure.
- `TrackMania.BeginRace` - Appears to be a crappy version of `TrackMania.BeginChallenge`. Potentially unneeded
- `TrackMania.EndRace` - Appears to be a crappy version of `TrackMania.EndChallenge`. Potentially unneeded
- `TrackMania.BeginRound` - Triggered after a new round starts in rounds-based gamemodes. TODO
- `TrackMania.EndRound` - Triggered after a round ends in rounds-based gamemodes. TODO
- `TrackMania.StatusChanged` - Triggered when server is changing states during startup and/or during gameplay. TODO
- `TrackMania.BillUpdated` - Certainly has something to do with copper payments. For now, TODO 
- `TrackMania.ChallengeListModified` - Triggered when.. well.. the challenge list gets modified. TODO
- `TrackMania.PlayerIncoherence` - Triggered when a player gets redtime. Potentially unneeded
- `TrackMania.Echo` - Presumably triggered when `Echo` method is executed. [See here](https://methods.xaseco.org/methodstmf.php#69), potentially unneeded
- `TrackMania.VoteUpdated` - Callvote specific event, seeing how redundant that system is, this event is useless
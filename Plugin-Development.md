If you are interested in making your own plugin, this is likely the correct place to go to for learning the very basics.

It is assumed you have had at least some minor experience in making plugins for ASECO, with examples from there.
## Getting started
1. Maybe, just maybe, you want to know the language first. That is, JavaScript. In case you cannot write the code yourself... Sorry.
2. Make sure you have all the requirements (and that everything is up to date) as specified in the `README`.
3. Create your plugin file in the `/plugins` directory. If there are multiple files, it is best to create a directory for them specifically to not make a mess. Of course, if you like having a mess you can safely ignore this step.
4. Include your newly created files via `import` statements inside the `Plugins.ts` file. The extension **MUST** be `.js`, else it won't work.
5. Optionally, enable watch-mode compilation with `npx tsc watch` so that you are not required to type `npx tsc` after every minor change.
6. Write code. Or search on Stackoverflow. Whatever suits you most.
## Things to know
It might be useful to [check the available controller methods](https://github.com/felacek/trakman/wiki/Controller-Methods) first for you to be aware of what is currently possible.

If a certain getter/whatever is not in the main class and you are 100% sure it should be, [open an issue](https://github.com/felacek/trakman/issues).

Remember, despite this being a modern app written in a modern language, the game we're interacting with is **over 14 years old** with little to no support from the developers. Some things are straight up **impossible** to implement and that is, obviously, unfortunate.
## Events
Current list of controller events can be found on the wiki.
### Adding a callback to a certain event
In ASECO you would do something like this:
```php
Aseco::registerEvent('EventName', 'callback'); # Executed method is 'callback'.

function callback (mixed $params): void {
 # ... the callback code ...
}
```
Here, the system may appear a bit more complicated:
```typescript
const events: TMEvent[] = [
 {
  event: 'EventName',
  callback: async (params: any): Promise<void> => { // example param type. always refer to the types list!
   // ... the callback code ...
  }
]

// To actually enable the callback, you need to call addListener
for (const event of events) { Events.addListener(event.event, event.callback) }
```
But it works all the same.
## Commands
Keep in mind that `admin` commands (privilege > 0) are always preceded with double slash (e.g. `//mute <login>` as opposed to `/me [text]`).
### Adding a chat command
Your ASECO code for adding a command would be similar to:
```php
Aseco::addChatCommand('command_name', 'help_text_for_the_command_hehe', false); # Boolean to determine visibility in /a help

# Every ASECO chat command must be prefixed with "chat_", else it's not registered
function chat_command_name(mixed $aseco, mixed $command): void {
 # ... the command code ...
}

# Creating a command alias
function chat_command_name_alias(mixed $aseco, mixed $command): void {
 chat_command_name(mixed $aseco, mixed $command);
}
```
Once again, if that is familiar to you, you'll likely find the next expression more complex:
```typescript
const commands: TMCommand[] = [
 {
  // Put whatever you want, really
  // If several commands share the same alias, they'll be executed simultaneously!
  aliases: ['commandName', 'commandNameAlias'],
  help: 'helpTextForTheCommandHehe',
  // See the type TMCommand for clarification
  params: [{name: 'paramName', type: 'int'}],
  callback: async (info: MessageInfo, paramName: number) => {
   // ... the command code ...
  },
  privilege: 0 // 0 = User
 }
]

// To register the command, you must invoke addChatCommand
for (const command of commands) { ChatService.addCommand(command) }
```
## After you are done
As the author, you certainly have all the rights to keep everything you have written to yourself - there is nothing wrong about that. Maybe, it is even for the better that way :).

If you think that the inclusion of your plugin would immensely help our project, [submit a PR](https://github.com/felacek/trakman/pulls), and we'll look at it. Consider [opening an issue](https://github.com/felacek/trakman/issues) first though.
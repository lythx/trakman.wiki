If you are interested in making your own plugin, this is likely the correct place to go to for learning the very basics.

It is assumed you have had at least some minor experience in making plugins for FAST/(X/U)ASECO, with examples from there (PHP WARNING).
## Getting started
1. Maybe, just maybe, you want to know the language first. That is, JavaScript (TypeScript, to be precise). In case you cannot write the code yourself... Sorry.
2. Make sure you have all the requirements (and that everything is up to date) as specified in the `README.md` file.
3. Create your plugin file in the `/plugins` directory. If there are multiple files, it is best to create a directory specifically for them to not make a mess. Surely, if you like having a mess you can safely ignore this step.
4. Include your newly created files via `import` statements inside the `Plugins.ts` file. The import extension **MUST** be `.js`, else it won't work - remember that TypeScript is still JavaScript.
5. Optionally, enable watch-mode compilation with `npx tsc watch` so that you are not required to type `npx tsc` after every minor change.
6. Write code. Or steal it from StackOverflow. Whatever suits you most, nobody will judge you anyway.
## Things to know
It might be useful to [check the available controller methods](https://github.com/felacek/trakman/wiki/Controller-Methods) first for you to be aware of what is currently possible.

If a certain getter/function/whatever is not in the main class and you are 100% sure it should be there, [open an issue](https://github.com/felacek/trakman/issues) and tell us the reason why.

Remember, despite this being a modern app written in a modern language, the game we're interacting with is **over 14 years old** with little to no support from the developers. Some things are straight up **impossible** to implement (e.g. using ManiaScript, wrong game lil dude) and that is, of course, unfortunate.
## Events
Current list of controller events can be found on the [wiki](https://github.com/felacek/trakman/wiki/Controller-Events).
### Adding a callback to a certain event
This is a fairly trivial task in any of the available controllers, and exactly what makes them "automatic".
#### FAST
In FAST, you need to add the event name to the very end of the method definition, e.g.:
```php
function callbackPlayerFinish(mixed $params...): void {
 # ... Code to be executed ...
}
```
Where `PlayerRecord` is the event to execute `callback` at.

Truly incredible code we've had in 2006 huh?
#### (X)ASECO
ASECO appears to have slightly improved in that regard. First of all, we must call static method `registerEvent` of the `Aseco` class, with the 2 arguments being the event name, and the callback name:
```php
Aseco::registerEvent('onPlayerFinish', 'callback');
```
Afterwards, it only makes sense to add our function later in the file:
```php
function callback (mixed $params): void {
 # ... Code to be executed ...
}
```
This will execute `callback` on the `PlayerFinish` event.
#### Our Implementation
Due to difference in language and overall coding style, our system may appear more complex.

First of all, you should likely import the controller methods file, that is easily done with the following:
```typescript
import { TRAKMAN as TM } from '../../Trakman.js'
```
Then, proceed with creation of an `events` const, of type `TMEvent[]`:
```typescript
const events: TMEvent[] = [
 // ...
]
```
Every element of type `TMEvent` must include `event` and `callback` properties, former being the event to execute the function on, and latter the function itself, be it a lambda or something else.

Before you continue on, make sure you've read the events list wiki page, otherwise you won't know the return type.

Inside the array, insert the `TMEvent` type object, adjusted accordingly:
```typescript
 {
  event: 'Controller.PlayerFinish',
  callback: async (params: FinishInfo): Promise<void> => {
   // ... Code to be executed ...
 },
```
At this stage, the callback is still inactive, and will not be called. To make it do its job, call the controller method `addListener`:
```typescript
for (const event of events) { TM.addListener(event.event, event.callback) }
```
That's all for the events handling.
## Commands
### Adding chat commands
What sort of plugin doesn't have fancy commands accompanying it? Everyone should know how to make one!
#### FAST
Insanely obsolete FAST coming in clutch once again, allowing you to register a chat command in mere seconds. All you need to do is use `registerCommand` providing 2 arguments, first - the command name, second - its help message:
```php
registerCommand('ilovephp', 'Show others that you love PHP!');
```
That, however, only adds your command to the help menus. For the command to actually exist, you may want to write it first:
```php
function chat_ilovephp(mixed $params...): void {
 # ... Code to be executed ...
}
```
Before you ask - Yes, you **must** prefix the function name with `chat_`. That's just another genius design decision from 2006.
#### (X)ASECO
ASECO is rushing at us with its insanely powerful OOP another time. New crazy static method of the `Aseco` class is here, all that method wants is 3 arguments (well, technically the last one is unnecessary) - command name, help message and a boolean to indicate whether it's an admin-only command (aka it won't show in user `/help`):
```php
Aseco::addChatCommand('ilovephp', 'Show others that you love PHP!', false);
```
Isn't that exciting..? Oh wait, we forgot to add the command:
```php
function chat_ilovephp(mixed $aseco, mixed $command): void {
 # ... Code to be executed ...
}
```
Don't forget to add an alias:
```php
function chat_ilp(mixed $aseco, mixed $command): void {
 chat_ilovephp(mixed $aseco, mixed $command);
}
```
Uh-oh.. Looks like our more modern PHP buddy couldn't escape the `chat_` curse too.. Wouldn't it be a shame if we simply..
#### Our Implementation
Hey there, was passing by and heard you wanted a better command system.

It is best that you start with importing the controller methods file, if you haven't already:
```typescript
import { TRAKMAN as TM } from '../../Trakman.js'
```
Then, create the `commands` const with the type `TMCommand[]`:
```typescript
const commands: TMCommand[] = [
 // ...
]
```
Each object of type `TMCommand` has 5 total properties:
- string[] `aliases`,
- string `help`,
- object[] `params`,
- Function `callback`,
- number `privilege`.

In case you couldn't figure it out yourself:
- `aliases` is an array of strings containing all possible aliases for your command. There's essentially no limit.
- `help` is a string containing the command help, or generally whatever you'd like. Leaving it empty makes the command invisible in `/help`.
- `params` is an array of objects containing the information about argument types. See the TMCommand entry in the types list for more information. In short, this allows you to remove all the type-checking from the callback itself, as it will be done by the chat service.
- `callback` is the function that will be executed once the chat command is typed in (unless the controller crashes).
- `privilege` is an integer determining who's able to use the command. 0 - User, 1 = Operator, etc.

With our fresh knowledge, we can now fill in the `commands` array with `TMCommand` objects:
```typescript
 {
  // If several commands share the same alias, they'll be executed simultaneously!
  aliases: ['ilovets', 'ilovetypescript'],
  help: 'Show others that you love TypeScript!',
  params: [{name: 'paramNameOne', type: 'int'}, {name: 'paramNameTwo', type: 'boolean', optional: true}],
  callback: async (info: MessageInfo, paramNameOne: number, paramNameTwo?: boolean) => {
   // ... Code to be executed ...
  },
  privilege: 0
 },
```
As you could guess, the command needs to be registered for us to actually use it, that is done by invoking the controller method `addCommand`:
```typescript
for (const command of commands) { TM.addCommand(command) }
```
Your command is ready to use after that (that is, if you didn't just copy without changing), enjoy.
## After you are done
As the author, you certainly have all the rights to keep everything you have written to yourself - there is nothing wrong about that. Maybe, it is even for the better that way :).

If you think that the inclusion of your plugin would immensely help our project, [submit a PR](https://github.com/felacek/trakman/pulls), and we'll look at it. Consider [opening an issue](https://github.com/felacek/trakman/issues) first though.
to make your own plugin:

1. `import` it in the `Plugins.ts` file (extension MUST be js).
2. make some commands lol (more possibilities later).
3. add `for (const command of commands) ChatService.addCommand(command)` in the end (assuming `commands` is the array of your commands).
4. ???
5. PROFIT
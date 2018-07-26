Welcome to the MHScript wiki!
MHScript is a JS-like scripting engine for C#, that support script serialization and documentation autogeneration.

Hello world in MHScript:
```javascript
//If you define a global "alert" function, that shows MessageBox
alert("Hello, world!");
```

You can create custom global functions and custom types (see respective wiki pages for it).

Script and Engine are very different objects. You can run many scripts on same engine.
Engine is a "container" for all global/local functions, variables and standart types (static definitions).
Script is just a block with commands (he himself is also a command) and with local functions, that contains commands.
All MHScript operations are defined as commands, that execute all of their subcommands and process their results as they wants.
When you run scripts on engine, they add to engine all of their local functions (or replace existing ones by name). That is not critical (script always have newest versions of his local functions), but make sure, that you don't have name collisions between cached old local functions and calls to global functions.

See the [how to start](https://github.com/Mishin870/MHScript/wiki/How-to-start) page.
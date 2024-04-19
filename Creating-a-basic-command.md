Now that your development environment has CraterChat and Brigadier, you can now add your first command.

But before we do that, we need to create the entrypoint for CraterChat to use while loading commands:
1. Create a class implementing the `CraterChatPlugin` interface
2. Implement the register() method, that has the return type of `List<Class<? extends Command>>`
3. Open your quilt.mod.json, scroll down to `entrypoints` and write a new entry with the name `craterchatplugin` and a value telling where your plugin class is (example: `com.example.example_mod.PluginEntrypoint`)

It should look something like this:

![image](https://github.com/InsertSoda/CraterChat/assets/72355883/87179b8d-dd74-4099-9124-524bf1010c10)

Now we can add our own command! We'll be creating a Ping command that writes `Ping!` into the chat.

4. Create a class implementing the `Command` interface (make sure you implement the Command interface from CraterChat and not from Brigadier)
5. Implement the methods `register(LiteralArgumentBuilder<CommandSource> literalArgumentBuilder)`, `getDescription()`, `getName()`

`register` returns nothing, `getDescription` and `getName` return strings.

The name you put into getName() is the name you also write in the chat to execute that command. We will be returning "ping" in it.

The description you put into getDescription() will be shown with the `/help` command. We will be returning "A ping command!" in it.

6. Writing the command code:
The `register` method has one parameter: the `LiteralArgumentBuilder`, which is where we will be building our command on.
The `LiteralArgumentBuilder` is from Brigadier and you may use any Brigadier-related methods on it such as `.executes()` which we can use to define what code will run when the command is run:

```
literalArgumentBuilder.executes(context -> {
      CraterChat.Chat.sendMessage("Ping!");

      return 1;
});
```

7. Register the command by going back into the code of your plugin entrypoint class and making `register()` return a list containing the `Class` object of the ping command we just created:

![image](https://github.com/InsertSoda/CraterChat/assets/72355883/14f7409e-8fab-425d-a60e-0fa5da3ebc86)

8. Start up the game and test it out!

Open the chat with `t` and type in `/ping`!

![image](https://github.com/InsertSoda/CraterChat/assets/72355883/9d1a9c1b-c22f-4392-a859-5f28afb7a0cb)

Additionally your command will now appear in `/help`

![image](https://github.com/InsertSoda/CraterChat/assets/72355883/7db9f9ef-d63b-4314-be1d-866bb1d6f841)

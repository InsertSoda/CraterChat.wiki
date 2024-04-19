Commands are limited without being able to type in arguments. Brigadier provides some methods to add additional arguments that we can use.

We will be creating a `/say <message here>` command that will put whatever we write into the chat.

1. Follow steps 4 and 5 of the basic command tutorial, but in step 5 we change the name of the command to "say" and its description to "A say command!" instead.

2. In the `register` method, use the `.then(..)` method on the `LiteralArgumentBuilder`:
```java
literalArgumentBuilder.then()
```

We need to pass in a `RequiredArgumentBuilder` within the `.then(..)` method, To get one, use `CommandManager.argument(name, ArgumentType)`

The name in the `CommandManager.argument` method is going to be the name of our argument. We will need this later on to get the value of the argument.

The `ArgumentType` tells what kind of argument it is. There are several available, but we will be using `StringArgumentType.greedyString()` which tells Brigadier that is is a string argument of any length and any amount of words.

Then call the `.executes(..)` method, in which we will be writing our command code.

We are provided with `context`, which is used to get the value of arguments and also extra information provided by CraterChat via `context.getSource()`

Using `StringArgumentType.getString(context, <name of our string argument here>)` we can get the value of our argument.

Now using `CraterChat.Chat.sendMessage(..)` we can send it to the chat.

The `register` method should look like this now:
```java
public void register(LiteralArgumentBuilder<CommandSource> literalArgumentBuilder) {
    literalArgumentBuilder.then(
        CommandManager.argument("text", StringArgumentType.greedyString()).executes(context -> {
                CraterChat.Chat.sendMessage("You said " + StringArgumentType.getString(context, "text"));

                return 1;
        })
    );
}
```

Don't forget to return the class object of our newly added `/say` command to the list of commands in our plugin entrypoint:

```java
public class PluginEntrypoint implements CraterChatPlugin {
    @Override
    public List<Class<? extends Command>> register() {
        return List.of(
                PingCommand.class,
                SayCommand.class
        );
    }
}
```

Start up the game and test the command out!

![image](https://github.com/InsertSoda/CraterChat/assets/72355883/48d2cede-6f2c-43ea-bbcc-0b1e008cddff)

`/say test 123!`

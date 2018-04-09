#Welcome
This API easily allows you to create commands for your plugin, without:
* Command and permission entries in your plugin.yml
* Long argument checking and duplicated error messages

Let's get started!

# Creating Your First Command
Maybe it'll be easier to just teach by example.

```java
package me.pheric.helloworld;

import me.pheric.pcore.commands.*;
import org.bukkit.entity.Player;

public class MyNewCommand {
    @Command ( // Marks the following method as one that handles a specific command
        /* 
            Array of commands that, when run on the server, will run the folowing method.
            The first listed will be the main command name; the rest will be aliases.
            If this is not set at all, _the method name will be the command name._
         */
        names = { "sayhello", "hello", "sh" },

        /*
            Uses the default permissions implementation (Player#hasPermission()) to check if the player has the specified permission node.
            If they do not, they get a permission denied message.

            Default: "general.*"
        /*
        permission = "helloworld.sayhello",

        /*
            Sets the message a player receives when running a command they don't have permission to run.

            Default: "&cRunning the command failed: insufficient permission."
        */
        noPerms = "&cRunning the command failed: insufficient permission.",

        /*
            Sets the message a player receives when they run the command improperly.

            Default: "§cThere is no usage information."
        */
        usage = "&7Usage: /helloworld # Sends \"Hello, world!\" back to you.",

        /*
            Sets whether the command is player-only (console cannot run it)

            Default: true
        */
        playerOnly = true
    )
    public void sayHello (
        @Argument (
            /*
                This argument will be set with an instance of the object running the command. Required.
            */
            dataType = Argument.Data.SENDER,

            /*
                This argument is guaranteed non-null. Required.
            */
            nullable = false
        )
        /*
            The type of instance you want. Must be a Player in this case (playerOnly is set to true), but could also be a CommandSender (in which case you'll need to check type yourself).
        */
        Player sender
    ) {
        sender.sendMessage("Hello, world!");
    }
}
```

See? Simple! Here's all of that code without the annoying comments.

```java
package me.pheric.helloworld;

import me.pheric.pcore.commands.*;
import org.bukkit.entity.Player;

public class MyNewCommand {
    @Command {
        names = { "sayhello", "hello", "sh" },
        permission = "helloworld.sayhello",
        noPerms = "&cRunning the command failed: insufficient permission.",
        usage = "&7Usage: /helloworld # Sends \"Hello, world!\" back to you.",
        playerOnly = true
    }
    public void sayHello ( @Argument (dataType = Argument.Data.SENDER, nullable = false) Player sender ) {
        sender.sendMessage("Hello, world!");
    }
}
```
## Godot
The Godot plugin for GameScript is called [GameScriptGodot](https://github.com/ShortSleeveStudio/GameScriptGodot) and lives on GitHub.

### Quick Start

This guide will take you through the process of downloading our Godot plugin with its demonstration repository, setting up a database, creating your first actor, conversation, and dialogue. See the sections below this quick start for more details on how the plugin works and how to install the plugin into your project.

1. [Setup Database](https://youtu.be/ZA2svNzMtIM)
   1. Open GameScript! Darkmode is selectable from the top left hamburger menu if you value your eyes.
   2. Select the "Settings" tab.
   3. We're going to work with SQLite in this tutorial. Select the triple dot dropdown menu under "Database File" and click "New Database". You can name it whatever you wish.
2. [Create Two Actors](https://youtu.be/FVqgzHBNugs)
   1. In the settings tab, scroll down to the "Actors" heading.
   2. Click the "View" button next to the "Player" row in the actors table to open the default actor in the Inspector.
   3. Here you can rename the default actor. Also, feel free to change the actor's color to whatever you want this actor's nodes to look like in conversation graphs.
   4. In the actors table, click "Add Actor" to create a new actor.
   5. Click "View" for the new actor and give it a name too.
3. [Create a Conversation](https://youtu.be/dSEAWym3ELg)
   1. Select the "Conversation Finder" tab and click the blue "Add Conversation" button.
   2. Click the "New Conversation" row in the Conversation Finder to focus on it. This will bring up the newly created conversation in both the Conversation Editor and the Inspector. You should see only one node in the graph; the start node.
4. [Create Some Dialogue](https://youtu.be/udvjE1ZZa4M)
   1. In the Conversation Editor, click "Add Node". Note: By default, conversation graphs will automatically organize nodes for you. This feature is toggleable from the cog menu at the top of the Conversation Editor. GameScript will only organize nodes that have connections to other nodes.
   2. Connect the start node to your newly created node.
   3. Click on the newly created node and go to the inspector to familiarize yourself with all the various data a node can have. "Voice Text" represents the line spoken by the selected node's actor when this node plays. "UI Response Text" represents text that can appear in your game's UI to represent this node as an option when a player is making the decision to play this node. A decision occurs when one node connects two or more other nodes that are spoken by the same actor.
   4. Create a few more nodes, switching which actor is speaking in the Inspector based on your preference.
5. [Export the Conversation](https://youtu.be/lBq-yr96fLE)
   1. Now that you've written some dialogue, click the "Build" tab (remember, it could be hidden in a dropdown menu if the window is too small).
   2. Scroll to the "Game" header and click the "Select Location" button to decide where you want to export the conversation data.
   3. Click the "Export" button. You should see a new file called "HELPER_DB___DO_NOT_SHIP.db" in the directory you selected.
6. [Import the Conversation](https://youtu.be/bIa7ym_-Ozk)
   1. Checkout a copy of our [demo repository here](https://github.com/ShortSleeveStudio/GameScriptGodot).
   2. Download a copy of Godot (4.2.2 or later) that supports C#.
   3. View the GameScript settings resource file located at: res://addons/GameScriptGodot/Runtime/Resources/GameScriptSettings.tres.
   4. Specify where you would like the plugin to place generated code, data files, and references (actors, locales, conversations, and localizations)
   5. Specify the absolute file path to the database file you exported in step 5.
   6. Click the import button. 
7. [Play the Conversation in Godot](https://youtu.be/LiG0KctDTLI)
   1. To test your conversation, open the test scene under res://TestRig/Nodes/TestRig.tscn.

That's the end of this quick start guide. See the sections below to get an understanding for how you might incorporate this plugin into your own project.

### Installation
This process is a little more clunky than it is for our Unity plugin owing to the fact that we're new to Godot and Godot is not yet as feature complete as Unity or Unreal.

You can install GameEngineGodot by downloading the repository for our Godot plugin located [here](https://github.com/ShortSleeveStudio/GameScriptGodot).

You should be able to just copy the `GameScriptGodot` folder from the plugin repository's addons folder to your own project's addons folder.

### Gotchas
1. I don't currently know of a way to programmatically move Resources so that Godot won't lose track of those resources. The path of a resource is hardcoded into its file. As such, if you change the filters on conversations in the GameScript editor and then reimport the database, you'll end up with broken references since the old file will have had its path change. I'm busy looking for a clean way around this, but in the meantime, it's a significant pothole you'll want to avoid.
2. The main data file that the Godot plugin for GameScript generates is called GameScript.dat. When you import your database, this file will be deposited in whichever directory you specified in the GameScript settings Resource. The actual file will live in `<path you specified>/Data/GameScript.dat`. You must add this file to the list of explicitly exported resources for your build. You can do this in the Project->Export menu under the "Resources" tab that will show up once you've created a preset. You can read more about this process [here](https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html#resource-options). 
3. You must include two dependencies using Nuget before the Godot plugin will work. These dependencies are only used at build time, but unfortunately, I don't know how to exclude them from the build. If you know how, please feel free to reach out. In any case, these are the two required dependencies: Antlr4.Runtime.Standard (4.13.1) and Microsoft.Data.Sqlite (8.0.4)
4. Once you import your database, don't forget to rebuild.

### Usage
Once the plugin is installed, you can start using it! Here are some of the most important classes you'll be interacting with:

#### GameScriptSettings.cs
Settings contains all runtime and editor settings for GameScriptUnity.

You'll also use the Settings menu to import your dialogue database and select which folders you'd like generated code and data to go into.

#### Runner.cs
Runner is a Node that serves as the entry point to starting and stopping conversations, setting flags on running conversations, and listening to conversation events like when a flag is set.

In practice, you'll only want to have a single instance of this Node in your game. We recommend using Godot's Autoload functionality to create a singleton. You can read more about [Autoloads](https://docs.godotengine.org/en/stable/tutorials/scripting/singletons_autoload.html) here.

In our demo repository, you can see we created an Autoloaded resource called GameScriptRunner.tscn under `res://TestRig/GameScriptRunner.tscn`. If you open Project->Project Settings and click the Autoload tab, you can see where we created our Autoload.

#### RunnerListener.cs
Runner.cs requires an implementation of IRunnerListener in order to function. IRunnerListener has a number of callbacks for the primary events that Runner fires off. Here are some examples:
 * OnConversationEnter
 * OnNodeEnter
 * OnNodeDecision
 * etc.

You'll want to implement IRunnerListener so that your UI and game can respond to the events of a running conversation. For example, you might want to present your conversation UI when OnConversationEnter is fired. You can see an example of this in action in our GameScriptGodot repository in a class called `ConversationUI`.

Note: The example files within the TestRig directory of GameScriptGodot are not meant to serve as an example of how to write your conversation UI in a performant manner. The code there exists to serve as an example for how to make use of GameScriptGodot's API. Nothing more.

#### Lease.cs
When you use the keyword @lease within your routines, GameScript will replace it with a Lease struct. Once a lease has been created, Runner will wait until you've released the lease before continuing the conversation. More specifically, Runner will wait until you've released the lease to fire off the exit flags of the scheduled block within your routine that's currently executing. See the documentation for routines for more detail on how this works.

#### ActiveConversation.cs
The ActiveConversation struct is returned to you from Runner when you start a conversation and serves as a reference to the newly created conversation. ActiveConversation's API exposes several methods for interacting with the running conversation it represents, and it can also be used with some of the methods that are part of Runner's API to interact with the running conversation.

#### Database.cs
Database is a singleton representing all of your conversation data that's been loaded into memory by Runner (assuming you created a Runner singleton). The primary property of interest is called "Instance" and returns a GameData object containing all of your conversation, localization, actor, and locale data.

Check out the Runtime/Data directory to see all of the data objects you can interact with from your GameScript database (eg. Actor, Conversation, Node, Edge, Locale, Localization, Property, etc.)

The following "Reference" classes all contain a single uint field, "Id", that represents the unique ID for the resource that reference represents. These are used to look up game data at runtime. 

For instance, with a LocalizationReference, you can find the corresponding localization as follows:
```
// Find Localization
Localization localization = Database.Instance.FindLocalization(localizationReference.Id);

// Find Locale
Locale locale = Database.Instance.FindLocale(localeReference.Id);

// Grab Correct Localization String
string localizedString = localization.GetLocalization(locale);
```

#### ActorReference.cs
ActorReference is a Resource you can use to reference specific actors you want to look up at runtime.

#### ConversationReference.cs
ConversationReference is a Resource you can use to reference specific conversations you want to look up at runtime.

#### LocaleReference.cs
LocaleReference is a Resource you can use to reference specific locale you want to look up at runtime.

#### LocalizationReference.cs
LocalizationReferenceis a Resource you can use to reference specific localizations you want to look up at runtime.


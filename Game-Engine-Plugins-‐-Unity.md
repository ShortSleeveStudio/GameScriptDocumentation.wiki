## Unity
The Unity plugin for GameScript is called [GameScriptUnity](https://github.com/ShortSleeveStudio/GameScriptUnity) and lives on GitHub.

### Quick Start
This guide will take you through the process of downloading our Unity plugin with its demonstration repository, setting up a database, creating your first actor, conversation, and dialogue. See the sections below this quick start for more details on how the plugin works and how to install the plugin into your project.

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
6. [Import the Conversation](https://youtu.be/HP4K9cf4fTc)
   1. Checkout a copy of our [demo repo here](https://github.com/ShortSleeveStudio/GameScriptUnity).
   2. Select the "Tools" menu and open GameScript Settings.
   3. Select a folder for the plugin to put generated code from your routines.
   4. Select a folder for the plugin to put your final game data. This must be inside of the StreamingAssets folder.
   5. Import the database you just exported in step 5.
7. [Play the Conversation in Unity](https://youtu.be/9EynVMizin0)
   1. To test your conversation, simply open the "SampleScene" and hit the play button.

That's the end of this quick start guide. See the sections below to get an understanding for how you might incorporate this plugin into your own project.

### Installation
You can install GameEngineUnity using the package manager within Unity. Here's [how to install](https://docs.unity3d.com/Manual/upm-ui-giturl.html) a package using GitHub.

The URL you give the package manager will need to look like this:
```
https://github.com/ShortSleeveStudio/GameScriptUnity.git?path=/Packages/studio.shortsleeve.gamescriptunity#v0.0.0
```
Where you replace "v0.0.0" with the tag you want to use.

### Usage
Once the plugin is installed, you can start using it! Here are some of the most important classes you'll be interacting with:

#### Settings.cs
Settings contains all runtime and editor settings for GameScriptUnity. It has a custom UI you can easily view by selecting the GameScript dropdown from to top bar of the Unity editor.

You'll also use the Settings menu to import your dialogue database and select which folders you'd like generated code and data to go into.

#### Runner.cs
Runner is a MonoBehaviour that serves as the entry point to starting and stopping conversations, setting flags on running conversations, and listening to conversation events like when a flag is set.

In practice, you'll only want to have a single instance of this MonoBehaviour in your game. We recommend setting it on an object when your game loads, and then calling DontDestroyOnLoad on that object. The Runner has a checkbox to have it do this for you.

Please be aware: one of Runner's responsibilities is to load all of your conversation data into memory during the first frame of Runner's existence (i.e. in Start()). This can be an expensive operation, so it's best not do it in the middle of gameplay.

#### IRunnerListener.cs
Runner.cs requires an implementation of IRunnerListener in order to function. IRunnerListener has a number of callbacks for the primary events that Runner fires off. Here are some examples:
 * OnConversationEnter
 * OnNodeEnter
 * OnNodeDecision
 * etc.

You'll want to implement IRunnerListener so that your UI and game can respond to the events of a running conversation. For example, you might want to present your conversation UI when OnConversationEnter is fired. You can see an example of this in action in our GameScriptUnity repository in a class called `ConversationUI`.

Note: The example files within the TestRig directory of GameScriptUnity are not meant to serve as an example of how to write your conversation UI in a performant manner. We create and destroy GameObjects with a frequency not befitting a performant game. The code there exists to serve as an example for how to make use of GameScriptUnity's API. Nothing more.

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
ActorReference is a ScriptableObject you can use to reference specific actors you want to look up at runtime.

#### ConversationReference.cs
ConversationReference is a ScriptableObject you can use to reference specific conversations you want to look up at runtime.

#### LocaleReference.cs
LocaleReference is a ScriptableObject you can use to reference specific locale you want to look up at runtime.

#### LocalizationReference.cs
LocalizationReferenceis a ScriptableObject you can use to reference specific localizations you want to look up at runtime.



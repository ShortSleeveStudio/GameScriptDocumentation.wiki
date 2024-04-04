![Localization Editor](https://github.com/ShortSleeveStudio/GameScriptDocumentation/blob/main/.github/localization-editor.png)
The Localization Editor shows a table view of all localizations in your game. You can sort the table by clicking on a column, and if you hover over a column, you will find a hamburger menu that allows you to enter filter criteria for that column.

When you click "Add Localization", it creates a new empty localization row in the table that's not assigned to any conversation. You can assign the row to a conversation by double clicking the "Conversation ID" cell of that row and specifying which conversation ID you want the localization to be associated with.

Associating a localization with a conversation is purely for organizational purposes. In the Unity plugin, the ScriptableObjects representing each localization will be placed in either a global localization folder if that localization is unassociated with any conversation, or in a folder adjacent to and named after the conversation the localization is associated with.

One small convenience feature for associating localizations with specific conversations is that so long as you have filtered the Localization Editor table to a specific conversation ID, all new localizations you created by clicking "Add Localization" will be automatically added to that conversation.

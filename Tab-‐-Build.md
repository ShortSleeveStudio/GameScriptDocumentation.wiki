## Localization
![Build Localizations](https://github.com/ShortSleeveStudio/GameScriptDocumentation/blob/main/.github/build-localization.png)
Here you can export or import localization data in various formats. Just make sure not to export your localizations, alter the locales table, and then try to reimport. It won't work. The locales shouldn't change between export and import.

## Game
![Build Game](https://github.com/ShortSleeveStudio/GameScriptDocumentation/blob/main/.github/build-game.png)
This is where you export your game data as an SQLite database for the GameScript engine plugins to use. We don't use SQLite at runtime, but when you're building your game, the GameScript plugins will make use of this database.
### Database
![Database](https://github.com/ShortSleeveStudio/GameScriptDocumentation/blob/main/.github/database.png)
Here you can choose between working alone locally with an SQLite database, or remotely and with a team using Postgres database.

If you use Postgres, you will need to set the database up yourself and create a database for GameScript to use. Postgres database management is outside the scope of this documentation, but you can find a large volume of documentation and tutorials online.

### Coding
![Coding](https://github.com/ShortSleeveStudio/GameScriptDocumentation/blob/main/.github/coding.png)
#### Programming Language
Here you can select the programming language you will be using with your game engine. We currently only support C#, but C++ is coming soon.

#### Imports
Here you can specify which imports will appear at the top of the routines you write. Here's an example:
```
using System;
using UnityEngine;
```

#### Default Routines
The default routines you create will be available to you in a dropdown menu that appears in the Inspector when you examine nodes. You might use default routines to implement often used common behavior. For instance, you might have a default routine that plays the audio for a line of dialogue.

Setting a default routine as the "default default routine" will ensure that every new node you create uses that routine by default. You can override this in the Inspector as you look at nodes.

#### Auto-Complete Strings
You can create auto-complete strings and templates here that show up when you're editing routines in GameScript's code editor text areas. Here's what a snippet looks like:
```
WalkTo(${1:actor}, ${2:location});
```
When you input this pattern: "${<number>:<string>}", the code editor will interpret this as a parameter you expect the user to fill in. The "<string>" is used as a placeholder for the user, and the "number" lets the editor know which parameter you expect to be filled in first. When the user is coding, they can tab in between these parameters before they're filled in.

### Actors
![Actors](https://github.com/ShortSleeveStudio/GameScriptDocumentation/blob/main/.github/actors.png)
Actors are the entities in your game that participate in conversations. You can create as many or as few as needed. An actor's color determines how nodes using that actor are represented in a conversation graph.

Actors' names are localized in case you want to display them differently depending on which locale is being used.

### Localization
![Localization Editor](https://github.com/ShortSleeveStudio/GameScriptDocumentation/blob/main/.github/settings-localization.png)
Here you can create the locales you expect your game to be supporting. Each locale you create will add an additional column to your localization tables where localized content for that locale to go.

### Conversations
![Conversation Settings](https://github.com/ShortSleeveStudio/GameScriptDocumentation/blob/main/.github/conversations.png)

#### Default Graph Orientation
This determines which orientation to use by default for new conversations you create.

#### Default Graph Auto-Layout
This determines whether auto-layout should be enabled by default for new conversations you create.

#### Filters
Here you can create different "filters" for the Conversation Finder. You are likely to have many conversations, and so the purpose of filters is to allow you to "filter" conversations in the Conversation Finder so that you only have to view the relevant subset of conversations you’re interested in.

You might have filters for "Act", "Location", and "Type" where act represents acts of the game, location represents where the conversation takes place, and type represents the type of conversation (interaction, description, etc.).

It's up to you how you organize your conversations, but filters are there to help. 

#### Custom Node Properties
Custom node properties are textual, numeric, or boolean values you can arbitrarily associate with nodes in your conversation graphs. You can use these however you wish and they're accessible at runtime.
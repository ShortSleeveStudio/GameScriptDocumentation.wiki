## Overview
GameScript's primary export is an SQLite database that each engine we support reads from during development to generate code 
 and data files your game will use at runtime. Our engine plugins will always be free and open source. Here are the links to our current plugins:
 - [Unity](https://github.com/ShortSleeveStudio/GameScriptUnity) - [Documentation](https://github.com/ShortSleeveStudio/GameScriptDocumentation/wiki/Game-Engine-Plugins-%E2%80%90-Unity)
 - Unreal (Coming Soon)
 - Godot (Coming After Unreal)

## Versioning
We use semantic versioning for both GameScript and its game engine plugins. As of our beta release, we plan to maintain compatibility between plugins and GameScript so long as you use versions of both that have same major version.

Here's an example of a combination that works:
```
GameScript - 0.2.5
GameScriptUnity - 0.1.4
```

Here's an example of a combination that doesn't work:
```
GameScript - 0.2.5
GameScriptUnity - 1.2.5
```
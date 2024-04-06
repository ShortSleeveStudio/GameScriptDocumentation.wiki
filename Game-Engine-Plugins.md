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

## Unity
The Unity plugin for GameScript is called [GameEngineUnity](https://github.com/ShortSleeveStudio/GameScriptUnity) and lives on GitHub.

### Installation
You can install GameEngineUnity using the package manager within Unity. Here's [how to install](https://docs.unity3d.com/Manual/upm-ui-giturl.html) a package using GitHub.

The URL you give the package manager will need to look like this:
```
https://github.com/ShortSleeveStudio/GameScriptUnity.git?path=/Packages/studio.shortsleeve.gamescriptunity#v0.0.0
```
Where you replace "v0.0.0" with the tag you want to use.

## Unreal
 * Coming After Beta

## Godot
 * Coming After Unreal
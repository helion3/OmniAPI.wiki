Modding With OmniAPI
-----


## Setup

Mods are written in C#, so you'll need an editor. Artwork or other game assets will require [Unity](https://unity3d.com/) (a game development platform which offers a free version). Unity comes with a C# editor, so if you install Unity you're all set.

If your mod will not use custom game assets (art, audio, etc), any C# editor will do.

## Your First Mod

These instructions assume you're using Unity, but instructions for the editor portion will be generally the same in other editors like Visual Studio.

1. Download a copy of the OmniAPI DLL.
2. Open MonoDevelop (the editor provided with Unity)
3. Choose File -> New
4. Select ".NET", "Library"
5. Name your project (i.e. "CandyBarMod"), click Create

Next, you need to link it with the OmniAPI DLL, and possibly the Unity APIs as well.

1. Click the Project menu, then Edit References
2. Change to the ".NET Assembly" tab
3. Add a new entry, and browse to wherever you've downloaded the OmniAPI DLL file.
4. While optional, we recommend linking the Unity API dll as well:

On Mac, the path is typically ` Applications/Unity.app/Contents/Managed/UnityEngine.dll`.

On Windows, the path is typically ` Program Files\Unity\Editor\Data\Managed\UnityEngine.dll`

## Core Mod Code

Your editor will have created several project files already, including a default C# class file, likely named "MyClass". Change the name of your file, namespace, and class to match your mod name.

You'll have to include the OmniAPI code with `using OmniAPI;`.

Every mod needs a main class which implements the `IMod` interface. This allows the game to properly detect and communicate with your mod.

Here's an example of the most basic core code possible:

```
using OmniAPI;

namespace CandyBarMod {
	public class CandyBarMod : IMod {
		public void OnLoad() {}

		public void OnGameLoad(IGameManager gameManager) {}
	}
}
```

## Building and Running

1. Click "Build (YourProjectName)" in your editor.
2. Find the resulting DLL (usually in a `bin/Debug` or `bin/Release` folder inside your project.
3. Open your game's persistant data folder.
4. Create a new folder inside `Mods` with your mod's name. For example, `Mods/candybarmod`.
5. Copy your DLL to your new folder.
6. Run the game.

## Including Assets (Artwork, Audio, Scenes, etc)

Unity allows you to export game objects into "Asset Bundles" which can be loaded with your mod.

1. Open Unity, click "New Unity Project"
2. Name it, "CandyBarMod", choose "2D"
3. Download and Import the asset bundle manager: https://www.assetstore.unity3d.com/en/#!/content/45836

If you've never worked with Unity, take a few minutes to read through tutorials and get familiar with the workspace.

Here's an example process for exporting a single sprite for inclusion with your mod.

1. Drag your sprite or asset into the Project panel at the bottom of the Unity workspace
2. Click on the resulting sprite icon, and click on the Inspector tab on the right workspace panel
3. In the very bottom of the Inspector panel, under "AssetBundle", choose "New"
4. Enter a name (for example, "candybarmod"), press enter

You can create as many asset bundles as you want, or you can combine multiple assets into a single bundle. It's up to you.

When you're finished creating your assets, it's time to export them.

1. Save your project.
2. Open the "Assets" menu, go to "AssetBundles", click "Build AssetBundles"
3. Open the project directory and look for the "AssetBundles" folder
4. Find your asset, i.e. "candybar" and "candybar.manifest"
5. Copy those files to the mod folder we created during the C# DLL steps.

Your final `Mods/candybarmod` folder will now have three files:

- `candybarmod.dll`
- `candybar`
- `candybar.manifest`

Your assets won't be loaded until you've instructed the game what to do with them. This information will be best covered in future tutorials and the API docs.

As an example, to create a new Item, or `OnGameLoad` method can register one:

`gameManager.GetItemManager().Register(this, CandyBarItem.ID, "assets/candy-bar.png");`

As soon as the game knows a new item has been registered, it searches your asset bundles for the named artwork.
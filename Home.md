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


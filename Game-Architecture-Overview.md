This page is designed to give you a quick overview of the game architecture. Much more details is provided in each page linked below.

## Table of Contents
- [Scenes](#Scenes)
- [Managers](#Managers-and-Systems)
- [State Machines](#State-Machines)
- [Events](#Events)
- [Game data](#Game-data)

### Scenes
We use additive scene loading in the game. The scene flow is as follows:
- The game always begins with a Unity scene called `Instantiation`. This scene persists throughout the whole game, and houses the game's managers which perform across-scene operations, like playing audio or loading new locations. If you ever start the game from any other Unity scene, there is a little editor-only hack that will load `Instantiation`, so these scripts are present.
- Right after this, the `MainMenu` scene is loaded (`Instantiation` stays). This houses all the main menu UI, settings, and allows to begin gameplay.
- After the main menu, gameplay begins and the loading system will load/unload what we call _Locations_. In addition to the scene(s) that constitute a Location, a permanent `GameplayUI` scene is always loaded for as long as the player is in gameplay.
- If the player returns to the main menu, `MainMenu` is loaded again and all the Location scenes unloaded.

On top of the native Unity scenes, we have a data layer made of ScriptableObjects called _Scene Data_. These bits of data are passed around and contain the reference to the actual Unity scene, in addition to some useful data like a descriptive Location name, and the music that plays in it. You can find them in `/ScriptableObjects/SceneData`.

To create a new Location scene, check out [the related page](https://github.com/UnityTechnologies/open-project-1/wiki/Creating-a-new-playable-scene).

### Managers and Systems
Scripts named _-Manager_ and _-System_ are MonoBehaviour scripts which take care of entire parts of the game. Think of them like Singletons, except we don't use the Singleton pattern but an event-driven architecture to have these scripts listen to specific in-game events, and act on them.

### State Machines
Characters in the game are powered via a community-made Finite State Machine (FSM) solution. This State Machine is first composed with a series of interconnected ScriptableObjects (found in `ScriptableObjects/StateMachine/`) which act as the editor-time data. Then, once in Play Mode, is powered by a MonoBehaviour present on the character itself, which first kicks off the first _State_, and from then it plays back _Actions_ (which can run upon entering or exiting a state, or per-frame) and evaluates _Conditions_ to determine which state to move to next. Actions and Conditions can access MonoBehaviour components on the host GameObject, to drive its parts (good examples are the `Animator`, the `CharacterController`, or particle systems). 

Find out more in [the specific State Machine page](https://github.com/UnityTechnologies/open-project-1/wiki/State-Machine).

### Events
The event system is the backbone of the game's architecture. We use ScriptableObjects that we call _Event Channels_ to connect GameObjects between themselves, with Managers, and across scenes.

We use them a lot, so get familiar with them by checking out [the Event System page](https://github.com/UnityTechnologies/open-project-1/wiki/Event-system).

### Game data
We rely a lot of ScriptableObjects to drive the data in the game. Dialogues, quests, character names, events, state machine actions, and much more, are all stored in the folder `/ScriptableObjects`. All of the data that is strings is localised using Unity's [Localisation package](https://docs.unity3d.com/Packages/com.unity.localization@0.9/manual/index.html).
# Mind and Manner

**Recover AI Overhaul routines that equipment or appearance plugins reverted.**

AI-generated source and documentation for Skyrim Special Edition.

AI Overhaul can give an NPC new routines while a cloak, weapon or appearance mod changes something else on the same actor. Mind and Manner checks **only actors present in AI Overhaul** and only when a supported competitor loads after it. It compares four fields independently: AI data, the ordered package list, the spectator override list and the combat override list. A list is forwarded in its original order and is never concatenated or sorted.

The winner must have reverted the field to the value from before AI Overhaul. A third value means someone made a competing edit, so the field stays as it was. The patcher skips actors edited by unknown plugins, deleted or templated records and incompatible race, sex or skin. It preserves scripts and their properties, factions, appearance and gear. In particular it never substitutes an entire VMAD script block based only on a plugin’s name. Use a dedicated author compatibility patch for script changes or custom schedules.

## Supported mods

[Supported mods, plugin names and author files](SUPPORTED-MODS.md)

Reference versions identify the linked author files. Other versions with the same plugin names still undergo the same record checks.

## Install and check

1. Install the source mods with their author-listed dependencies and follow their asset and plugin ordering instructions. Install the [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0) and [Synthesis](https://github.com/Mutagen-Modding/Synthesis/releases).
2. In Synthesis select Skyrim Special Edition and add this repository as a Git patcher, or open its local solution. Select `MindAndManner/MindAndManner.csproj`. Use the pinned project dependencies (Mutagen Skyrim 0.53.1 and Synthesis 0.35.5). Run once after your source plugins so their overrides are visible. Keep any existing author compatibility patches in place.
3. Generate into a separate output. The standalone plugin is ESL-flagged and adds no new FormIDs. Shared output groups retain their own format. Check the patch log and inspect a changed actor’s package order and the winning appearance in xEdit. Check daily routines, combat and quest transitions in a test save. A zero-change run is a valid result.

To build the source separately run `dotnet build MindAndManner.sln -c Release`. The code targets the Skyrim Special Edition record format. Compilation and record comparisons cannot establish appearance, quest or AI behavior in game. Keep a backup of your last generated output before replacing it.

## Verification

Offline Release compilation and a read-only check using overlapping actors in AI Overhaul and Cloaks of Skyrim produced one in-memory override in the selected source pair. Empty inputs, a changed winner and an unknown intervening NPC editor were also checked. The comparison used a reduced plugin order and wrote no game files. Behavior in a full load order and in-game appearance remain to be tested.

## Contributors

- [ShadowPandah](https://github.com/ShadowPandah) chose the compatibility goals and maintains this project.
- [OpenAI Codex](https://github.com/codex) contributed the AI-generated implementation, documentation and checks.

The linked mods and upstream tools belong to their respective authors.

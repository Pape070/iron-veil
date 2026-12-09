# Iron Veil — Roadmap

Where the project stands and what to do next, so work can continue from any machine.
Last updated: 2026-12-09.

## Requirements status

| Requirement | Status | Where |
|---|---|---|
| 2D shooter in Unity | Written | Unity 6.3 LTS (`6000.3.26f1`) side-scrolling run-and-gun |
| Keyboard + mouse and Xbox controller | Written | `Resources/GameInput.inputactions`, both control schemes |
| Key remapping | Written | `Scripts/Input/InputRebinder.cs`, overrides saved as JSON |
| Resolution options, low to high | Written | `Scripts/Core/GameSettings.cs` (monitor-reported list, window mode, VSync, frame cap) |
| Mono / stereo sound | Written | `Scripts/Core/Services.cs` `SetMonoOutput` |
| Easy / Normal (default) / Hard | Written | `GameSettings.DefaultDifficulty = 1` (Normal) |
| Male and female character, same story, different kit | Written | Kade and Vera, six weapons each, own abilities and passives |
| Level-up: attack, defence, armour | Written | `Rules/Stats.cs`, `Rules/XpCurve.cs`, gear rarities, respec |
| ~25 hours with chapters | Written | 12 chapters, 105-145 min each = 25 h (`Rules/Chapters.cs`) |
| Autosave after each chapter | Written | `Core/GameRoot.cs` on chapter complete, plus chapter start and death |
| Savepoint before bosses | Written and validated | `ContentValidator` fails a chapter without a pre-boss savepoint |
| Boss per chapter, more patterns on harder difficulty | Written | 12 bosses, 3 phases, Core / Extended / Full pattern tiers |
| Mini-bosses that give upgrades | Written, **fixed 2026-12-09** | 24 mini-bosses drop gear; 5 also drop a weapon per character |
| Side quests | Written | 36 quests, 3 per chapter |
| Comic-book cutscenes | Written | `Scripts/Story/ComicPlayer.cs`, 4 pages per chapter |
| Story with chapters | Written | [Story](Story.md) |
| Art and audio | Placeholder | `PlaceholderArt` shapes and synthesised sounds |
| Runs in the Unity editor | **Not verified** | Never opened or played in Unity |

## Changes on 2026-12-09

- **Fixed: mini-boss gear was lost.** `ChapterRuntime.OnBossKilled` granted every upgrade drop
  (`g_...` gear ids) as a *weapon*, so gear never reached the inventory. Upgrade drops now go through
  `ProgressionService.GrantGear` (or the new `GrantPerk` for perk ids).
- **Fixed: both characters' weapons were granted.** Bosses drop one exclusive weapon per character;
  the player received both. `LootRules.UsableWeaponDrops` now filters by the chosen character.
- Three EditMode tests cover the above (`ContentTests.cs`). **They have not been run yet**: the machine
  that made the change had no .NET SDK or Unity.
- README: 25 hours (was "~24"), test count 96, link to this roadmap.

## Next steps

### Phase 1 — Make it run in Unity (needs the editor)

1. Install Unity **6000.3.26f1** (or a newer 6000.3 patch) and open the repository folder.
2. Run **Iron Veil ▸ Setup ▸ Apply Project Settings**, restart when asked, then
   **Iron Veil ▸ Setup ▸ Create Scenes**.
3. Fix compile errors in the Console. The code has never been compiled against UnityEngine, so expect some.
   If the Package Manager rejects `com.unity.inputsystem` `1.20.1`, pick the version it offers.
4. **Window ▸ General ▸ Test Runner ▸ EditMode ▸ Run All** and **Iron Veil ▸ Validate ▸ Campaign Content**.
   Or from a shell with the .NET 8 SDK: `dotnet test tools/RulesTests/IronVeil.RulesTests.csproj`.
5. Play the `Sandbox` scene and chapter 1 with keyboard + mouse and with an Xbox controller. Check:
   rebinding, the resolution list, the Mono/Stereo switch, comic pages, a savepoint, a mini-boss drop
   (gear appears in the inventory; only your character's weapon is granted), and the chapter boss.
6. Commit the generated `.meta` files, the `ProjectSettings/` folder and the scenes. None are in the
   repository yet; without the `.meta` files, asset references break between machines.

### Phase 2 — Playtest fixes

Balance, control feel, UI layout at low resolutions, boss telegraph readability.

### Phase 3 — Art and audio (optional, large)

Replace `PlaceholderArt` with character, enemy and boss sprites and comic panel art; add music and
sound effects.

## Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| First compile in Unity shows many errors | High | Fix incrementally from the Console, one assembly at a time |
| Input System package version mismatch | Medium | Use the version the Package Manager offers |
| `.meta` files differ between machines until committed | Medium | Commit them right after the first editor open (Phase 1, step 6) |

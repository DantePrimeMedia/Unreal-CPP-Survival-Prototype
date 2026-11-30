# Unreal Engine 5.7 — C++ Survival and Building Prototype

**Public gameplay programming portfolio project**

An Unreal Engine coursework prototype exploring survival gameplay systems in C++, including resource gathering, health/hunger/stamina, building-piece placement, and on-screen objectives. This is a technical prototype, not a finished survival game.

## Implemented code systems

- **Player stats:** health, hunger, and stamina properties, plus timed hunger reduction and stamina recovery.
- **Resource gathering:** camera-based line tracing, resource actor depletion, inventory counters for wood, stone, and berries, and hit decals.
- **Building prototype:** resource-cost checks, build-part inventory, spawning a building actor in front of the camera, preview positioning, and rotation input.
- **Objectives and UI:** widget classes and updates for resource collection and building counts.
- **Resource actors:** static mesh and text label components.

## Representative C++ source

| Feature | Source |
| --- | --- |
| Player input, survival stats, gathering, building | [PlayerChar.cpp](Source/GAM312_Mills/PlayerChar.cpp) and [PlayerChar.h](Source/GAM312_Mills/PlayerChar.h) |
| Build-piece actor | [BuildingPart.cpp](Source/GAM312_Mills/BuildingPart.cpp) |
| Resource actor | [Resource_M.cpp](Source/GAM312_Mills/Resource_M.cpp) |
| Objective widget | [ObjectiveWidget.h](Source/GAM312_Mills/ObjectiveWidget.h) |
| Player HUD widget | [PlayerWidget.h](Source/GAM312_Mills/PlayerWidget.h) |

## Technology and setup

- Unreal Engine **5.7** (as specified in `GAM312_Mills.uproject`)
- C++, Unreal gameplay framework, UMG, Blueprint-integrated assets
- Open `GAM312_Mills.uproject` in Unreal Engine 5.7 with the Windows C++ development toolchain installed.
- Default map: `/Game/Maps/testMap`.

## Verified gameplay tests

The project owner opened and play-tested the **clean portfolio copy** in Unreal Engine **5.7** on November 7, 2026. All seven reported checks passed:

1. **PASS** — Project opens and C++ compiles in UE 5.7.
2. **PASS** — `testMap` loads and character movement works.
3. **PASS** — Health, hunger, and stamina HUD displays correctly.
4. **PASS** — Resource gathering works (wood, stone, or berries).
5. **PASS** — Gathered resources update in the player's inventory.
6. **PASS** — Building placement and rotation work.
7. **PASS** — Objectives update when collecting resources or building.

These are **user-reported in-editor functional tests**, not an automated test suite or independent code-quality audit. Additional GAM-495 refinements have since been implemented. The creator reported completing a full gameplay playthrough of the refined version before submission, including testing the updated survival mechanics and wandering AI. The earlier seven checks remain a record of the initial portfolio build, not a separately documented regression test suite. Some defensive checks (such as UI-pointer handling) remain opportunities for future improvement.

## GAM-495 refinements (November 2026)

The portfolio copy was refined after its initial GAM-312 submission to improve gameplay logic and presentation:

- Consolidated repeated resource-gathering logic and corrected depletion handling so the remaining amount can be collected before a resource disappears.
- Corrected building spawn-success reporting and prevented a failed spawn from consuming a crafted building piece.
- Adjusted crafting/building pieces, including the extra ceiling output, and verified that the crafting menu closes after successful selection.
- Updated health, hunger, and stamina handling to clamp values within their valid range, including berry consumption near full stamina.
- Improved wandering AI recovery from navigation failures and fixed the idle/walk animation transitions so the NPC walks instead of sliding.
- Reviewed the survival HUD, objective updates, and the loss-screen behavior in editor.

These changes primarily affect C++ and Blueprint behavior rather than the visual environment; the screenshots and gameplay video below remain illustrative of the prototype, but may show the earlier build.

## Gameplay screenshots

Screenshots captured from the working Unreal Engine 5.7 prototype.

### Prototype environment
![Prototype environment with terrain and resource objects](01-prototype-environment.png)

### Survival HUD and objectives
![Survival HUD and objective tracker during gameplay](02-survival-hud-objectives.png)

### Crafting and resource management
![Crafting options, inventory totals, building controls, and objective progress](03-crafting-resource-management.png)

### Objective completion
![Victory screen after completing the prototype objectives](04-objective-completion.png)

**Gameplay video:** [Watch or download the survival gameplay demonstration](Survival.mp4) (tracked with Git LFS).

## GAM-495 ePortfolio artifact details

- **Artifact name:** C++ Survival and Building Prototype
- **Artifact description:** A third-person survival gameplay prototype in which the player gathers resources, manages health, hunger and stamina, crafts and places building pieces, and completes resource and construction objectives in an environment with wandering NPCs.
- **Tools used:** Unreal Engine 5.7, C++, Visual Studio, Blueprints, UMG, Animation Blueprints, Unreal navigation tools, Git, and GitHub.
- **Highlighted skills:** Gameplay programming, resource and inventory management, survival mechanics, building placement, AI navigation, animation state machines, UI integration, debugging, testing, and version control.

## Artifact reflection

**Creating and polishing the artifact.** I originally developed this project for GAM-312 to explore how different gameplay systems could work together in a survival prototype. The player can gather resources, craft building pieces, manage survival statistics, and work toward objectives. When I returned to the project for GAM-495, I wanted to improve the systems I had already created rather than start over. I focused on making resource gathering, building placement, survival mechanics, and NPC behavior more reliable.

**What I learned.** Revisiting my earlier C++ code helped me recognize the importance of avoiding duplicated logic and handling edge cases. I gained more experience with clamping numerical values, reporting whether an operation succeeded, and connecting C++ gameplay functions to Blueprint interfaces and widgets. I also learned more about how AI navigation and animation state machines work together, particularly how movement speed can drive animation transitions independently of player input.

**Challenges.** One challenge was correcting the resource depletion and building placement logic without breaking the existing gameplay. I also discovered that the wandering NPC could stop moving permanently if a navigation attempt failed, and that it appeared to slide instead of walk. I added retry paths for unsuccessful navigation and changed the idle and walking transitions to use ground speed. Another challenge was making berry consumption restore stamina and hunger without rejecting increases near their maximum values. Testing each change separately helped me identify problems before moving on.

**How I incorporated feedback.** My instructor-approved refinement plan called for removing duplicated resource-gathering logic, addressing resource depletion, correcting building-placement success reporting, reviewing the status interface, and polishing the wandering AI demonstration. I used those priorities to guide my changes and completed a full gameplay playthrough before submitting the refined artifact. The instructor awarded the milestone full credit (35/35) and provided positive overall feedback. The overall feedback available to me did not specify further changes; any additional recommendations from the detailed rubric can be incorporated in a future revision.

**How the artifact improved.** The refined prototype handles resource collection and survival statistics more consistently, reports building placement success correctly, and closes the crafting menu after successful building selection. I corrected the duplicate ceiling crafting output and improved the building shapes. The wandering NPC now retries failed navigation attempts and uses walking animations instead of sliding. The building placement viewpoint and visual presentation still have room for improvement, but the project better demonstrates my ability to debug, maintain, and refine interconnected gameplay systems in C++ and Blueprints.

## Provenance and publication

This project originates from SNHU GAM-312 coursework. **Creator-reported asset provenance:** To the best of the creator's recollection, the assets were either personally created or supplied by Unreal Engine. This statement is based on recollection, not a per-asset provenance or license audit.

The repository includes `Content/Characters/Mannequins/` with extensive animation assets that appear to be Unreal Engine template/sample content. These are **not claimed as original student creations**. Epic Games retains rights to its content, and its redistribution is governed by the applicable Epic licenses. Project-specific assets in the other `Content/` folders have not all been independently traced to their source.

The clean portfolio import excludes packaged Windows builds, generated engine binaries, original academic Git history, and generated configuration tokens. The repository is now **public**. Public visibility does not itself establish license or academic redistribution clearance; any ambiguous asset origins and applicable academic publication restrictions still need confirmation.

## Preparation checklist

- [x] Prepare a separate branch without modifying original `main`
- [x] Remove generated Android configuration token on preparation branch
- [x] Ignore packaged builds and generated files for the future clean import
- [x] Create a separate clean-history portfolio repository
- [x] Compile and play-test the clean copy in Unreal Engine 5.7 (7/7 user-reported checks passed)
- [x] Add four actual gameplay screenshots
- [x] Repository made public by the owner
- [ ] Complete outstanding asset-rights and academic publication checks

**Status:** Public portfolio repository; outstanding rights and academic checks are documented above.

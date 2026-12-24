# Local fork for Factorio 2.1

In Simple, select Substation or Big electric pole in the power pole menu. The eight extra controls in Miscellaneous sync with Settings > Mod settings > Per player. Lamp RGB values range from 0 to 255.

- Enable building protection in Simple to keep buildings, rails and earlier ghosts. The planner uses underground belts for short crossings. Check belt and power connections when the planner warns of obstacles.
- Set the Simple output count to 1 through 64 for adjacent station outputs. Zero selects automatic mode. Fewer outputs can limit production. Leave room for the splitter network. If placement fails, the original belts stay in place.
- Enable double-ended rows in Simple for outputs on opposite sides. A row with one drill drop position keeps the selected direction. This mode takes priority over output count, merging, balancing and belt extension.
- Scroll to the bottom of the planner and select Save defaults for new games. Clear defaults leaves your current choices in place. Blueprints and filters stay with the save. Factorio's per-save mod settings can affect whether defaults carry across games.
- Enable output balancing for Simple. Keep 12 tiles clear past the outputs. The planner balances groups of two to four belts separately after merging. Five belts use groups of three and two. It balances whole belts. It keeps the original outputs if placement fails.
- Set the module limit per drill. Zero fills all slots.
- Select red or green wire for resource readings. Large gaps can split the network. Overlapping drills can count the same ore twice.
- Enable ore filtering in the planner and set a preferred ore. If that ore is absent, the planner selects the most common ore.
- Enable lamps and select a color. The color appears after construction.
- With Space Age, Super Compact also supports big mining drills. Use express or turbo belts and medium electric poles or no poles.

This local ZIP uses the upstream mod ID. A later upstream update can replace it. Keep a backup. Run tests/run.ps1 -Save <path> with a Space Age save that has a player at index 1.

## Publish a separate fork

1. Check the [portal terms](https://factorio.com/terms-of-service) and rights to all included files. Keep the upstream MIT license and credits in the ZIP. Check any separate graphics and sound terms. For Robot Army, check the credits for YuokiTani and Klonan.
2. Choose a unique internal name in info.json. Use a distinct title. Identify the maintainer, credit the original author and link both repositories. Add a conflict with the original mod to dependencies, for example `! mining-patch-planner`.
3. Update paths such as `__mining-patch-planner__` and mod name checks in active_mods, mod_changes and rendering.clear. Keep prototype IDs stable for existing saves. A different mod ID has separate script storage. Test a copy of an existing save with the original disabled.
4. Follow the [mod structure guide](https://lua-api.factorio.com/latest/auxiliary/mod-structure.html). For example, package my-planner_1.0.0.zip with one folder my-planner_1.0.0 containing info.json and the mod files. Check that the PNGs contain images and that LICENSE is present.
5. Sign in to the [new mod page](https://mods.factorio.com/mods/new). Upload the renamed ZIP. Describe the changes, link the original and select the correct license. For updates, keep your new ID and increase the version on your listing.

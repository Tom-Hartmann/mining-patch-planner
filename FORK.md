# Local fork for Factorio 2.1

Select Substation or Big electric pole in any automatic layout. Pole spacing accounts for quality. Two-tile poles need wider gaps in dense layouts. The Pipe layout uses side connections for these poles. Blueprints keep their own pole positions and quality. The nine extra controls in Miscellaneous sync with Settings > Mod settings > Per player. Lamp RGB values range from 0 to 255.

- Enable building protection in Simple to keep buildings, rails and earlier ghosts. The planner uses underground belts for short crossings and searches up to eight rows away for a detour around wider obstacles. Check belt and power connections when the planner warns of obstacles.
- Set the Simple output count to 1 through 64 for adjacent station outputs. Zero selects automatic mode. Fewer outputs can limit production. Leave room for the splitter network. If placement fails, the original belts stay in place.
- Enable double-ended rows in Simple for outputs on opposite sides. A row with one drill drop position keeps the selected direction. The planner applies the output count and balancing separately to each side. This mode disables automatic merging and belt extension.
- Scroll to the bottom of the planner and select Save defaults for new games. Clear defaults leaves your current choices in place. Blueprints and filters stay with the save. Factorio's per-save mod settings can affect whether defaults carry across games.
- Enable output balancing for Simple. The planner balances 2 to 64 whole belts together per side. The two lanes on each belt stay separate. Allow 12 tiles for automatic groups of 2 to 4. Larger designs use much more space. A 64-belt balancer with adjacent inputs extends 430 tiles. The approach from the drills can take more space. Counts between powers of two use return loops that can take time to drain. It keeps the original outputs if placement fails.
- Set the module limit per drill. Zero fills all slots.
- Select red or green wire for resource readings. Large gaps can split the network. For a single contiguous field, enable One patch reader. One central drill per connected group reads the whole field. If you connect separate groups later, each group will still report the full amount. Removing the reader stops that signal.
- Enable ore filtering in the planner and set a preferred ore. If that ore is absent, the planner selects the most common ore.
- Enable lamps and select a color. The color appears after construction.
- With Space Age, Super Compact also supports big mining drills. Use express or turbo belts and poles with at least 9 tiles of wire reach, or omit poles. Compact Logistics uses chests and has no belt requirement.

This local ZIP uses the upstream mod ID. A later upstream update can replace it. Keep a backup. Run tests/run.ps1 -Save <path> with a Space Age save that has a player at index 1.

Add -LayoutPoles to the test command to run the pole and drill output checks across the seven additional layouts.

Run tests/balance-geometry.lua from the repository root with 64-bit Lua 5.3 or later to verify connectivity and overlap for all wide balancers.

## Publish a separate fork

1. Check the [portal terms](https://factorio.com/terms-of-service) and rights to all included files. Keep the upstream MIT license and credits in the ZIP. Check any separate graphics and sound terms. For Robot Army, check the credits for YuokiTani and Klonan.
2. Choose a unique internal name in info.json. Use a distinct title. Identify the maintainer, credit the original author and link both repositories. Add a conflict with the original mod to dependencies, for example `! mining-patch-planner`.
3. Update paths such as `__mining-patch-planner__` and mod name checks in active_mods, mod_changes and rendering.clear. Keep prototype IDs stable for existing saves. A different mod ID has separate script storage. Test a copy of an existing save with the original disabled.
4. Follow the [mod structure guide](https://lua-api.factorio.com/latest/auxiliary/mod-structure.html). For example, package my-planner_1.0.0.zip with one folder my-planner_1.0.0 containing info.json and the mod files. Check that the PNGs contain images and that LICENSE is present.
5. Sign in to the [new mod page](https://mods.factorio.com/mods/new). Upload the renamed ZIP. Describe the changes, link the original and select the correct license. For updates, keep your new ID and increase the version on your listing.

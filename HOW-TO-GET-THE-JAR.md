# Get the .jar (about 5 minutes, no installs)

1. Create a free GitHub repo (github.com/new), e.g. `lifesteal-story-mode`.
2. Upload everything in this folder (Add file > Upload files; keep the `.github` folder).
3. Open the **Actions** tab > "Build mod jar" > wait ~3 min for the green tick.
4. Open that run > **Artifacts** > download `lifesteal-story-mode-jar` and unzip it.
   `lifesteal-story-mode-1.3.0.jar` is your mod.
5. Modrinth: Create project > Mod > upload the jar as a version.
   Loader: Fabric. Game version: 1.21.11. Dependencies: Fabric API (required), Carpet (optional).

To play: install Fabric Loader 0.18.1+ for 1.21.11, drop the jar and Fabric API
into `mods/` (add Fabric Carpet for the bots/chapters).

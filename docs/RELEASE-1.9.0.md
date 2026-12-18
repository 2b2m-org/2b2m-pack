# 2b2m 1.9.0

Get the complete [client pack](https://2b2m.org/pack/) to join the fresh world. Use
1.8.1 for the [previous world download](https://2b2m.org/world/). The public map
contains its dimensions, terrain, entities and shared world data. Private player
records, scripts and server databases stay with the operator.

This release keeps Minecraft 1.21.1 and NeoForge 21.1.265. It updates 47 of 153
client mods, including 42 shared with the server. All 133 shared JARs match byte
for byte. Server-only safeguards need no client companion.

The selection preserves the tested compatibility set for JEI, Classic Peripherals,
Waystones, Sodium, Create Propulsion, FTB Ultimine, Reliquified Artifacts, Artifacts,
Relics, Ars Nouveau, Ars Elemental and CC:Tweaked. Review their dependency and
integration requirements together before changing those pins.

Verification covered the 646 indexed files, CurseForge and Modrinth metadata and
payload hashes, the Prism bootstrap and a stock graphical client joining a private
server, opening inventory and viewing a JEI recipe. The server kept all registry
entries. All 13,989 retained recipes passed their network encoders.

## Mod changes

| Mod | Previous JAR | 1.9.0 JAR |
| --- | --- | --- |
| Accessories Compatibility Layer | accessories_compat_layer-neoforge-0.1.12+1.21.1.jar | accessories_compat_layer-neoforge-0.1.13+1.21.1.jar |
| Accessories | accessories-neoforge-1.1.0-beta.53+1.21.1.jar | accessories-neoforge-1.1.0-beta.54+1.21.1.jar |
| Apothic Compats | apothic_compats-0.2.6.jar | apothic_compats-0.2.6.1.jar |
| Applied Energistics 2 Wireless Terminals | ae2wtlib-19.5.1.jar | ae2wtlib-19.6.1.jar |
| Applied Energistics 2 | appliedenergistics2-19.2.18.jar | appliedenergistics2-19.2.20.jar |
| Architectury API | architectury-13.0.11-neoforge.jar | architectury-13.0.12-neoforge.jar |
| Balm | balm-neoforge-1.21.1-21.0.66.jar | balm-neoforge-1.21.1-21.0.68.jar |
| ShatterLib | OctoLib | OctoLib-NEOFORGE-0.6.2+1.21.jar | OctoLib-NEOFORGE-0.6.3.3-1.21.jar |
| Cloth Config API (Fabric/Forge/NeoForge) | cloth-config-15.0.140-neoforge.jar | cloth-config-15.0.166-neoforge.jar |
| Construction Sticks | ConstructionSticks-1.21.1-1.5.0.jar | ConstructionSticks-1.21.1-1.5.1.jar |
| Controlling | Controlling-neoforge-1.21.1-19.0.5.jar | Controlling-neoforge-1.21.1-19.0.7.jar |
| Create: Copycats+ | copycats-3.0.9+mc.1.21.1-neoforge.jar | copycats-3.0.11-mc.1.21.1-neoforge.jar |
| Create Aeronautics | create-aeronautics-bundled-1.21.1-1.3.2.jar | create-aeronautics-bundled-1.21.1-1.3.3.jar |
| Create: Connected | create_connected-1.3.3-mc1.21.1.jar | create_connected-1.3.4-mc1.21.1.jar |
| Create: Radars | create_radar-5.0.3-1.21.1.jar | create_radar-5.1.3-1.21.1.jar |
| Create Crafts & Additions | createaddition-1.6.0.jar | createaddition-1.7.2.jar |
| Curios API | curios-neoforge-9.5.1+1.21.1.jar | curios-neoforge-9.6.1-1.21.1.jar |
| Draconic Evolution | Draconic-Evolution-1.21.1-3.1.4.632.jar | Draconic-Evolution-1.21.1-3.1.4.633.jar |
| Energy Meter | energymeter-neoforge-1.21.1-0.5.3.jar | energymeter-neoforge-1.21.1-0.6.0.jar |
| Evolved Mekanism | Evolved Mekanism-1.21.1-1.3.0-fix2.jar | Evolved-Mekanism-1.21.1-1.3.0-fix3.jar |
| ExtendedAE | ExtendedAE-1.21-2.2.43-neoforge.jar | ExtendedAE-1.21-2.2.44-neoforge.jar |
| FancyMenu | fancymenu_neoforge_3.9.14_MC_1.21.1.jar | fancymenu_neoforge_3.11.2_MC_1.21.1.jar |
| FTB Filter System | ftb-filter-system-neoforge-21.1.4.jar | ftb-filter-system-neoforge-21.1.5.jar |
| FTB Library (NeoForge) | ftb-library-neoforge-2101.1.39.jar | ftb-library-neoforge-2101.1.41.jar |
| FTB Quests (NeoForge) | ftb-quests-neoforge-2101.1.37.jar | ftb-quests-neoforge-2101.1.41.jar |
| FTB Teams (NeoForge) | ftb-teams-neoforge-2101.1.11.jar | ftb-teams-neoforge-2101.1.12.jar |
| FTB XMod Compat | ftb-xmod-compat-neoforge-21.1.14.jar | ftb-xmod-compat-neoforge-21.1.15.jar |
| GeckoLib | geckolib-neoforge-1.21.1-4.9.3.jar | geckolib-neoforge-1.21.1-4.9.6.jar |
| Jade 🔍 | Jade-1.21.1-NeoForge-15.10.6.jar | Jade-1.21.1-NeoForge-15.11.0.jar |
| KeyBind Bundles | keybindbundles-1.4.0.jar | keybindbundles-1.5.0.jar |
| Kotlin for Forge | kotlinforforge-5.12.0-all.jar | kotlinforforge-5.13.0-all.jar |
| KubeJS | kubejs-neoforge-2101.7.2-build.377.jar | kubejs-neoforge-2101.7.2-build.381.jar |
| Modonomicon | modonomicon-1.21.1-neoforge-1.122.0.jar | modonomicon-1.21.1-neoforge-1.123.3.jar |
| Open Parties and Claims | open-parties-and-claims-neoforge-1.21.1-0.30.3.jar | open-parties-and-claims-neoforge-1.21.1-0.34.1.jar |
| Oritech | oritech-neoforge-1.21.1-1.2.13.jar | oritech-neoforge-1.21.1-1.2.14.jar |
| Quark | Quark-4.1-488.jar | Quark-4.1-490.jar |
| Moonlight Lib | moonlight-1.21.1-3.7.2-neoforge.jar | moonlight-1.21.1-3.9.6-neoforge.jar |
| Simple Voice Chat | voicechat-neoforge-1.21.1-2.6.22.jar | voicechat-neoforge-1.21.1-2.6.28.jar |
| Sophisticated Backpacks | sophisticatedbackpacks-1.21.1-3.26.17.2232.jar | sophisticatedbackpacks-1.21.1-3.26.27.2292.jar |
| Sophisticated Core | sophisticatedcore-1.21.1-1.5.19.2434.jar | sophisticatedcore-1.21.1-1.5.51.2541.jar |
| SuperMartijn642's Core Lib | supermartijn642corelib-1.1.26-neoforge-mc1.21.jar | supermartijn642corelib-1.1.28.1-neoforge-mc1.21.jar |
| Trash Cans | trashcans-1.1.2-neoforge-mc1.21.jar | trashcans-1.1.3-neoforge-mc1.21.jar |
| Waystones | waystones-neoforge-1.21.1-21.1.46.jar | waystones-neoforge-1.21.1-21.1.48.jar |
| Xaero's Minimap | xaerominimap-neoforge-1.21.1-26.4.2.jar | xaerominimap-neoforge-1.21.1-26.6.0.jar |
| Xaero's World Map | xaeroworldmap-neoforge-1.21.1-1.45.0.jar | xaeroworldmap-neoforge-1.21.1-1.47.0.jar |
| YUNG's Better Caves (Forge/NeoForge) | YungsBetterCaves-1.21.1-NeoForge-3.1.6.jar | YUNGs-Better-Caves-NeoForge-1.21.1-3.1.7.jar |
| Zeta | Zeta-1.1-40.jar | Zeta-1.1-41.jar |

# Console Commander for Starfield — Complete Command Reference

**CommandFoundry | Windows PC | Release 1.1.0.3**

This reference documents the built-in operations in the 24 Command Categories visible in the Stream Deck Actions list, plus five hidden legacy actions retained for existing keys. It is not a list of every command supported by Starfield. Braces denote parameters supplied by the user or a catalog, not literal console text; `[optional]` indicates optional syntax. Batch commands are issued in the order shown. Repeated operations are described rather than expanded hundreds of times. The appendices include 918 catalog entries with names and identifiers, including 603 inventory entries, 59 named destinations and a starter quest catalog that is not an exhaustive list of quests.

**Safety:** Make a separate save before changing game state. Some commands toggle existing state, affect quests, persist in saves or configuration, or affect achievements. The plugin reports input submission, not verified game results. Catalog presence does not establish that every record has been individually tested. Use current runtime IDs for mods and expansions. Base FormIDs and placed reference IDs are not interchangeable. See the user guide for confirmation, foreground and console-state requirements.

## 1. Custom Command

Submits one or more user-entered console commands (one per line). There is no finite list of user-defined commands. Only use syntax supported by the running game.

### Custom Command Execution Methods

Introduced in version 1.1.0.1.

| Method | Behavior |
| --- | --- |
| Automatic (default) | Preserves existing behavior, including automatic native BAT for eligible sequences. |
| Direct Keyboard | Submits commands individually, bypassing automatic native BAT processing. |
| Temporary Native BAT | Submits supported sequences of 2–500 commands through Starfield's native batch processing. |

**Temporary Native BAT requirements:**

- Enter one command per line; blank lines are ignored.
- Use 2–500 commands, subject to command text limits. For one command, use Automatic or Direct Keyboard.
- Use printable ASCII characters. Nested BAT commands, command names beginning with `bat`, and semicolons are not permitted.
- Temporary files are managed automatically, and existing Windows privilege protections remain enabled.
- If batch preparation fails, no commands are submitted and there is no automatic Direct Keyboard fallback in Temporary Native BAT mode.

Very long or non-ASCII temporary file paths may not be interpreted correctly by Starfield. Use Direct Keyboard if needed; very long Direct Keyboard sequences may need to be split to stay within the input safety deadline. For commands requiring additional processing time, use Stream Deck Multi Actions with appropriate delays.

Existing Custom Command keys without an execution method setting continue to use Automatic. The separate Native BAT File category is unchanged. Console Commander reports command submission, not the resulting game state. Save first.

#### Temporary Native BAT example

```text
player.additem 0000000F 100
player.additem 0000000F 200
player.additem 0000000F 300
```

Select Temporary Native BAT and press the configured key. Console Commander automatically manages the temporary file. See [Custom Command in the User Guide](https://commandfoundrysupport.github.io/console-commander-starfield/user-guide.html#custom-command) for detailed instructions.

## 2. Console Command — general library

| Operation | Console syntax / behavior |
| --- | --- |
| Add Credits | `player.additem 0000000F {amount}` |
| Add Item | `player.additem {formId} {amount}` |
| God Mode | `tgm` |
| Free Camera | `tfc` |
| Inspect Health | `player.getavinfo health` |
| Add Resource | `player.additem {resource} {amount}` |
| Add Manufactured Component | `player.additem {item} {amount}` |
| Add Ammunition | `player.additem {item} {amount}` |
| Add Medication | `player.additem {item} {amount}` |
| Add Chem | `player.additem {item} {amount}` |
| Add Food or Beverage | `player.additem {item} {amount}` |
| Add Throwable | `player.additem {item} {amount}` |
| Add Contraband | `player.additem {item} {amount}` |
| Spawn Skill Magazine | `player.placeatme {item}` |
| Add Currency | `player.additem {item} {amount}` |
| Add Utility Item | `player.additem {item} {amount}` |

## 3–10. Inventory and resource categories

Single item, custom selection and entire group use the same add-item syntax; selections and groups submit one line per item. Magazines are single-item spawns, not inventory grants. Example: `player.additem 0000000F 1000` (credits). All catalog IDs are in Appendix A.

| Command Category | Console syntax / behavior |
| --- | --- |
| Resources | `player.additem {itemFormID} {quantity}` |
| Manufactured Components | `player.additem {itemFormID} {quantity}` |
| Ammo & Explosives | `player.additem {itemFormID} {quantity}` |
| Meds & Chems | `player.additem {itemFormID} {quantity}` |
| Food & Drink | `player.additem {itemFormID} {quantity}` |
| Magazines | `player.placeatme {magazineFormID}` |
| Currency & Utility | `player.additem {itemFormID} {quantity}` |
| Contraband | `player.additem {itemFormID} {quantity}` |

## 11. Camera & Visuals

| Operation | Console syntax / behavior |
| --- | --- |
| Clear Screen Blood | `csb` |
| Toggle Free Camera | `tfc` |
| Enter Free Camera + Freeze | `tfc 1` |
| Exit Free Camera (when active) | `tfc` |
| Set Free Camera Speed | `sucsm {value}` |
| Toggle HUD / Interface | `tm` |
| Toggle Game Pause | `tgp` |
| Set Game Speed | `sgtm {value}` |

## 12. Gameplay

| Operation | Console syntax / behavior |
| --- | --- |
| God Mode | `tgm` |
| Immortal Mode | `tim` |
| Kill Nearby Hostiles | `kah` |
| Toggle All AI | `tai` |
| Toggle Collision | `tcl` |
| Toggle Combat AI | `tcai` |
| Toggle Detection | `tdetect` |

## 13. Character

| Operation | Console syntax / behavior |
| --- | --- |
| Add Experience | `player.modav experience {value}` |
| Set Player Level | `player.setlevel {value}` |
| Adjust Carry Weight | `player.modav carryweight {value}` |
| Set Carry Weight (Base) | `player.setav carryweight {value}` |
| Restore Health | `player.resethealth` |
| Set Maximum Health (Base) | `player.setav health {value}` |
| Set Movement Speed | `player.setav speedmult {value}` |
| Change Player Size | `player.setscale {value}` |
| Open Appearance Editor | `slm player 2` |
| Open Full Character Creator | `slm player 1` |

## 14. Environment

Optional `1` holds forced weather. Hour is 0 to less than 24; gravity scale is 0 to 3. See Appendix B for the weather catalog.

| Operation | Console syntax / behavior |
| --- | --- |
| Set Weather Immediately | `forceweather {weatherID} [1]` |
| Release Weather Override | `ReleaseWeatherOverride` |
| Set Local Time | `SetLocalTime {hour}` |
| Set Interior Gravity | `setgravityscale {scale}` |
| Faster Sleep / Wait | `setgs iSecondsToSleepPerUpdate 3599` |
| Restore Vanilla Wait Speed | `setgs iSecondsToSleepPerUpdate 1800` |

## 15. Travel & Exploration

Revealing markers does not guarantee unlocked fast travel. See Appendix C for destination and crew IDs. The five additional presets below are exact ordered batches.

| Operation | Console syntax / behavior |
| --- | --- |
| Reveal Planet Map Markers | `tmm 1` |
| Teleport to Location | `coc {catalogCellEditorID}` |
| Teleport to Custom Cell | `coc {cellEditorID}` |
| Teleport to Reference | `player.moveto {referenceID}` |
| Travel to Crew Member | `player.moveto {crewReferenceID}` |

### Enhanced Star Map Zoom

```text
setgs "fStarMapInspectCameraDistanceScaleZoomMin:StarMap" 0.24
setgs "fStarMapInspectCameraDistanceScaleZoomMinMoon:StarMap" 0.169
setgs "fStarMapInspectCameraDistanceScaleZoomMax:StarMap" 3.0
```

### Restore Default Star Map Zoom

```text
setgs "fStarMapInspectCameraDistanceScaleZoomMin:StarMap" 0.40
setgs "fStarMapInspectCameraDistanceScaleZoomMinMoon:StarMap" 0.25
setgs "fStarMapInspectCameraDistanceScaleZoomMax:StarMap" 1.04
```

### Resource Explorer – Enhanced (ON)

```text
forceweather 0002B07E
Setini "bUsePressAndHoldControls:Boostpack" "1"
setini "fResourceDecalRenderRadiusFalloffPct:ResourceVeins" "10"
setini "fResourceDecalRenderRadiusPct:ResourceVeins" "2.6"
setini "fScanHighlightDotAngle:Interface" ".59"
player.setav speedmult 500
setgs fHandScannerBaseRange 5000
tgm
```

### Resource Explorer – Restore Defaults (OFF)

```text
Setini "bUsePressAndHoldControls:Boostpack" "0"
setini "fResourceDecalRenderRadiusFalloffPct:ResourceVeins" ".25"
setini "fResourceDecalRenderRadiusPct:ResourceVeins" "0.8"
setini "fScanHighlightDotAngle:Interface" "0.92"
player.setav speedmult 100
setgs fHandScannerBaseRange 50
tgm
```

### Resource Explorer – Extended Visibility (Optional)

```text
Setini "bUsePressAndHoldControls:Boostpack" "1"
setini "fResourceDecalRenderRadiusFalloffPct:ResourceVeins" ".25"
setini "fResourceDecalRenderRadiusPct:ResourceVeins" "1.6"
setini "fScanHighlightDotAngle:Interface" "0.82"
player.setav speedmult 120
setgs fHandScannerBaseRange 200
```

Enhanced and Restore Defaults both include `tgm`, which **toggles** God Mode rather than setting a known state. Restore Defaults is a predefined preset, not a backup of your previous settings.

## 16. Ships & Shipbuilding

| Operation | Console syntax / behavior |
| --- | --- |
| Maximum Owned Ships | `setgs uSpaceshipMaximumOwnedSpaceships {value}` |
| Landable Ship Size X | `setgs fSpaceshipLandableMaxSizeX {value}` |
| Landable Ship Size Y | `setgs fSpaceshipLandableMaxSizeY {value}` |
| Landable Ship Size Z | `setgs fSpaceshipLandableMaxSizeZ {value}` |
| Shipbuilder Size X | `setgs fSpaceshipBuilderMaxSizeX {value}` |
| Shipbuilder Size Y | `setgs fSpaceshipBuilderMaxSizeY {value}` |
| Shipbuilder Height | `setgs fSpaceshipBuilderMaxSizeZ {value}` |
| Shipbuilder Module Limit | `setgs uSpaceshipBuilderMaxModules {value}` |
| Maximum Docking Distance | `setgs fSpaceshipMaxDockingDistance {value}` |
| Base Looting Distance | `setgs fSpaceshipLootingDistanceDefault {value}` |

## 17. Skills

Maximize operations repeat addperk four times per chosen skill. They do not calculate current rank. Category and all select multiple skills from Appendix D.

| Operation | Console syntax / behavior |
| --- | --- |
| Add Skill Points | `cgf "Game.AddPerkPoints" {points}` |
| Add One Skill Rank | `player.addperk {perkID}` |
| Maximize Individual Skill (Rank 4) | `player.addperk {perkID}` |
| Maximize Skill Category | `player.addperk {perkID}` |
| Maximize All Skills | `player.addperk {perkID}` |
| Remove Individual Skill (Experimental) | `player.removeperk {perkID}` |

## 18. Starborn Powers

Every unlock or maximize operation also sends `player.addperk {powerPerkID}` after addspell: once for unlock, ten times for maximize, per power selected. See Appendix E for paired spell and perk IDs.

| Operation | Console syntax / behavior |
| --- | --- |
| Unlock Individual Power (Rank I) | `player.addspell {spellID}` |
| Maximize Individual Power (Rank X) | `player.addspell {spellID}` |
| Unlock All 24 Powers (Rank I) | `player.addspell {spellID}` |
| Maximize All 24 Powers (Rank X) | `player.addspell {spellID}` |
| Set Starborn Power Capacity | `player.setav starpower {value}` |
| Set Starborn Power Recharge Rate | `player.setav starpowerrecoverrate {value}` |

## 19. Advanced Commands

For actor values, target defaults to player, or a placed reference ID. For Reset NPC / Object, use a selected reference or `{referenceID}.recycleactor`; confirm before resetting. Record original values before changing settings.

| Operation | Console syntax / behavior |
| --- | --- |
| Search Records / FormIDs | `help "{searchText}" 4 [{recordType}]` |
| Read Game Setting | `getgs {setting}` |
| Set Game Setting | `setgs {setting} {value}` |
| Read INI Setting | `getini "{setting:section}"` |
| Set INI Setting | `setini "{setting:section}" "{value}"` |
| Read Global Variable | `getglobalvalue {globalEditorID}` |
| Set Global Variable | `set {globalEditorID} to {value}` |
| Read Actor Value | `{target}.getav {actorValue}` |
| Inspect Actor Value | `{target}.getavinfo {actorValue}` |
| Set Actor Value | `{target}.setav {actorValue} {value}` |
| Adjust Actor Value | `{target}.modav {actorValue} {delta}` |
| Reset NPC / Object | `recycleactor` |

### Advanced — Quest Management

| Operation | Console syntax | Second press |
| --- | --- | --- |
| List Quests | `sq` | No |
| Get Quest Running | `getquestrunning {questID}` | No |
| Show Quest Stages | `sqs {questID}` | No |
| Show Quest Objectives | `sqo {questID}` | No |
| Show Current Quest Targets | `sqt` | No |
| Read Current Quest Stage | `getstage {questID}` | No |
| Set Quest Stage | `setstage {questID} {stage}` | Yes |
| Start Quest | `startquest {questID}` | Yes |
| Stop Quest | `stopquest {questID}` | Yes |
| Reset Quest | `resetquest {questID}` | Yes |
| Complete Quest | `completequest {questID}` | Yes |
| Complete All Quest Objectives | `completeallobjectives {questID}` | Yes |

### Advanced — Papyrus & Diagnostics

| Operation | Console syntax |
| --- | --- |
| Show Object Script Variables | `[target.]sv ["{filter}"]` |
| Show Quest Script Variables | `sqv {questID} ["{filter}"]` |
| Call Reference Papyrus Function | `[target.]cf "{functionName}" [{arguments}]` |
| Call Quest Papyrus Function | `cqf {questID} "{functionName}" [{arguments}]` |
| Dump Papyrus Stacks | `dps` |
| Dump Papyrus Timers | `dpt` |

Reference Papyrus operations can use selected reference (no prefix), `player.` or a placed reference ID followed by a period. Function arguments are entered one per line; nonnumeric arguments are quoted automatically. Diagnostic output may appear only in game logs.

## 20. Native BAT File

Select an existing nonempty .txt file located directly beside the running Starfield.exe. Automatically generated internal batches use a separate quoted absolute path under LocalAppData; the user-selected BAT action is not the same storage mechanism.

| Operation | Console syntax / behavior |
| --- | --- |
| Run existing console text file | `bat {filenameWithoutExtension}` |

## 21. System Check

Read-only Windows diagnostics; sends no Starfield console command.

## 22. Actors & Objects

The optional `[referenceID.]` prefix is omitted when using the manually selected console reference. Delete Permanently is two separate lines, not a semicolon command. Recruit, Enable Crew Member, Kill All and Delete Permanently require a second press. Enable Crew Member is restricted to Rafael and Hadrian.

| Operation | Console syntax / behavior |
| --- | --- |
| Select Reference | `prid {referenceID}` |
| Kill Actor | `[referenceID.]kill` |
| Kill All Actors | `killall` |
| Resurrect Actor | `[referenceID.]resurrect` |
| Unlock Object | `[referenceID.]unlock` |
| Lock Object | `[referenceID.]lock {difficulty}` |
| Enable Reference | `[referenceID.]enable` |
| Disable Reference | `[referenceID.]disable` |
| Place At Me | `player.placeatme {baseFormID} {count}` |
| Summon Crew Member | `{crewReferenceID}.moveto player` |
| Recruit Crew Member | `cgf "Game.AddToAvailableCrew" "{crewReferenceID}"` |
| Enable Crew Member | `{crewReferenceID}.enable 1` |
| Delete Permanently | `[referenceID.]disable; then [referenceID.]markfordelete` |

## 23. Game Management

Names containing spaces are quoted automatically. Load Latest selects the most recently modified compatible named save from the active save directory. Load, Load Latest, Quick Load and Exit require confirmation.

| Operation | Console syntax / behavior |
| --- | --- |
| Named Save | `save {name}` |
| Load Named Save | `load {name}` |
| Load Latest Named Save | `load {latestNamedSave}` |
| Quick Save | `qsave` |
| Quick Load | `qload` |
| Exit Starfield | `qqq` |

## 24. Research

Branch, category and all operations submit one command per matching project. Complete All requires confirmation. See Appendix F.

| Operation | Console syntax / behavior |
| --- | --- |
| Check Research Status | `isresearchcomplete {projectID}` |
| Complete Individual Project | `completeresearch {projectID}` |
| Complete Research Branch | `completeresearch {projectID}` |
| Complete Research Category | `completeresearch {projectID}` |
| Complete All Research | `completeresearch {projectID}` |

## Legacy compatibility keys

Five legacy Stream Deck actions remain registered to preserve existing configured keys, but are hidden from the Actions list and are not counted among the 24 Command Categories. For new inventory keys, use Ammo & Explosives or Meds & Chems; for quests, use Advanced Commands.

### Legacy inventory keys

| Legacy action | Console syntax / behavior |
| --- | --- |
| Ammunition | `player.additem {itemFormID} {quantity}` |
| Medications | `player.additem {itemFormID} {quantity}` |
| Chems | `player.additem {itemFormID} {quantity}` |
| Throwables | `player.additem {itemFormID} {quantity}` |

### Legacy Quest Management

Quest identifiers may be valid FormIDs or exact EditorIDs. For new keys, use Advanced Commands → Quest Management (which adds Get Quest Running and uses an additional confirmation for Start Quest). Quest changes can break progression.

| Operation | Console syntax | Second press |
| --- | --- | --- |
| List Quests | `sq` | No |
| Show Quest Stages | `sqs {questID}` | No |
| Show Quest Objectives | `sqo {questID}` | No |
| Show Current Quest Targets | `sqt` | No |
| Read Current Quest Stage | `getstage {questID}` | No |
| Set Quest Stage | `setstage {questID} {stage}` | Yes |
| Start Quest | `startquest {questID}` | No |
| Stop Quest | `stopquest {questID}` | Yes |
| Reset Quest | `resetquest {questID}` | Yes |
| Complete Quest | `completequest {questID}` | Yes |
| Complete All Quest Objectives | `completeallobjectives {questID}` | Yes |

## Appendix A — Inventory catalog (all entries)

Use the FormID column with the shared inventory command in actions 3–14. The combined actions reuse entries; each underlying catalog is listed once. Magazines use placeatme.

### Resources (80)

| Item | FormID | Group |
| --- | --- | --- |
| Adhesive | `000055B1` | Organics |
| Aldumite | `00005DEC` | Solids |
| Alkanes | `00005570` | Gases |
| Aluminum | `0000557D` | Solids |
| Amino Acids | `000055CD` | Organics |
| Analgesic | `000055A9` | Organics |
| Antimicrobial | `000055AB` | Organics |
| Antimony | `0000557B` | Solids |
| Aqueous Hematite | `0029D022` | Solids |
| Argon | `00005588` | Gases |
| Aromatic | `000055B8` | Organics |
| Aurora | `002C5884` | Organics |
| Benzene | `00005585` | Gases |
| Beryllium | `000057D9` | Solids |
| Biosuppressant | `000055B2` | Organics |
| Caelumite | `000788D6` | Solids |
| Caesium | `000057DF` | Liquids |
| Carboxylic Acids | `00005586` | Liquids |
| Chasmbass Oil | `0013BD9C` | Organics |
| Chlorine | `0000557C` | Gases |
| Chlorosilanes | `0000557E` | Liquids |
| Cobalt | `00005575` | Solids |
| Copper | `00005576` | Solids |
| Cosmetic | `000055A8` | Organics |
| Dysprosium | `00005569` | Solids |
| Europium | `000057E1` | Solids |
| Fiber | `000055AF` | Organics |
| Fluorine | `00005577` | Gases |
| Gastronomic Delight | `0000559D` | Organics |
| Gold | `00005579` | Solids |
| Hallucinogen | `0029F405` | Organics |
| Helium-3 | `0000558E` | Gases |
| High-Tensile Spidroin | `000055AA` | Organics |
| Hypercatalyst | `0029F40D` | Organics |
| Immunostimulant | `000055B3` | Organics |
| Indicite | `0004BA37` | Solids |
| Ionic Liquids | `0000557A` | Liquids |
| Iridium | `0000558A` | Solids |
| Iron | `0000556E` | Solids |
| Lead | `00005568` | Solids |
| Lithium | `0000557F` | Solids |
| Lubricant | `000055BA` | Organics |
| Luxury Textile | `0000559E` | Organics |
| Membrane | `000055B0` | Organics |
| Memory Substrate | `0000559B` | Organics |
| Mercury | `0027C4A1` | Liquids |
| Metabolic Agent | `0029F3FC` | Organics |
| Neodymium | `00005580` | Solids |
| Neon | `00005587` | Gases |
| Neurologic | `0029F409` | Organics |
| Nickel | `00005572` | Solids |
| Nutrient | `000777FD` | Organics |
| Ornamental Material | `000055A7` | Organics |
| Palladium | `00005574` | Solids |
| Pigment | `0029F400` | Organics |
| Platinum | `00005573` | Solids |
| Plutonium | `0000558C` | Solids |
| Polymer | `000055A6` | Organics |
| Quark-Degenerate Tissues | `00122EB8` | Organics |
| Rothicite | `000028DF` | Solids |
| Sealant | `000055CC` | Organics |
| Sedative | `000055AD` | Organics |
| Silver | `0000556A` | Solids |
| Solvent | `000055CE` | Organics |
| Spice | `000055AC` | Organics |
| Stimulant | `000055AE` | Organics |
| Structural Material | `000055B9` | Organics |
| Tantalum | `0000556F` | Solids |
| Tasine | `00005DED` | Liquids |
| Tetrafluorides | `00005578` | Gases |
| Titanium | `0000556D` | Solids |
| Toxin | `000055CB` | Organics |
| Tungsten | `0000556B` | Solids |
| Uranium | `00005589` | Solids |
| Vanadium | `0000558B` | Solids |
| Veryl | `00005DEE` | Gases |
| Vytinium | `00005DEF` | Solids |
| Water | `00005591` | Liquids |
| Xenon | `000057DD` | Gases |
| Ytterbium | `00005571` | Solids |

### Manufactured Components (36)

| Item | FormID | Group |
| --- | --- | --- |
| Adaptive Frame | `00246B6A` | Standard |
| Aldumite Drilling Rig | `00202F5A` | Standard |
| Austenitic Manifold | `00246B7C` | Standard |
| Charged Diode | `002C0D6D` | Ammunition Components |
| Comm Relay | `00246B64` | Standard |
| Control Rod | `00246B7B` | Standard |
| Drilling Rig | `0020A02F` | Standard |
| Indicite Wafer | `00203EB4` | Standard |
| Isocentered Magnet | `00246B77` | Standard |
| Isotopic Coolant | `00246B76` | Standard |
| Large Round Primer | `002C0D6C` | Ammunition Components |
| Mag Pressure Tank | `00246B70` | Standard |
| Magnetic Diode | `002C0D6F` | Ammunition Components |
| Microsecond Regulator | `00246B5F` | Standard |
| Molecular Sieve | `00246B75` | Standard |
| Monopropellant | `00246B74` | Standard |
| Nuclear Fuel Rod | `00246B79` | Standard |
| Paramagnon Conductor | `00246B73` | Standard |
| Polytextile | `00246B72` | Standard |
| Positron Battery | `00246B71` | Standard |
| Power Circuit | `00246B5C` | Standard |
| Reactive Gauge | `00246B6F` | Standard |
| Rothicite Magnet | `00203EB2` | Standard |
| Semimetal Wafer | `00246B6D` | Standard |
| Small Round Primer | `002C0D71` | Ammunition Components |
| Sterile Nanotubes | `00246B6C` | Standard |
| Substrate Molecule Sieve | `00202782` | Standard |
| Supercooled Magnet | `00246B69` | Standard |
| Tasine Superconductor | `00203EAF` | Standard |
| Tau Grade Rheostat | `00246B68` | Standard |
| Vac Grade Explosive | `00246B67` | Ammunition Components |
| Veryl Explosive | `00203EBD` | Ammunition Components |
| Veryl-Treated Manifold | `00203EB0` | Standard |
| Vytinium Fuel Rod | `00203EB3` | Standard |
| Zero Wire | `00246B65` | Standard |
| Zero-G Gimbal | `00246B66` | Standard |

### Ammunition (22)

| Item | FormID | Group |
| --- | --- | --- |
| .27 Caliber | `002B559C` | Ammunition |
| .43 MI Array | `002B559A` | Ammunition |
| .43 Ultramag | `002B5599` | Ammunition |
| .45 Caliber ACP | `002B5598` | Ammunition |
| .50 Caliber Caseless | `002B5597` | Ammunition |
| .50 MI Array | `002B5596` | Ammunition |
| 1.5kV LZR Cartridge | `002BAE3F` | Ammunition |
| 11mm Caseless | `002B5595` | Ammunition |
| 12.5mm ST Rivet | `002B5594` | Ammunition |
| 12g Shotgun Shell | `000547A1` | Ammunition |
| 15x25 CLL Shotgun Shell | `002B4AFC` | Ammunition |
| 3kV LZR Cartridge | `0000E8EC` | Ammunition |
| 40mm XPL | `002B5592` | Ammunition |
| 6.5mm CT | `002B5590` | Ammunition |
| 6.5mm MI Array | `002B558F` | Ammunition |
| 7.5mm Whitehot | `002B558E` | Ammunition |
| 7.62x39mm | `002B558D` | Ammunition |
| 7.77mm Caseless | `0004AD3E` | Ammunition |
| 9x39mm | `002B559B` | Ammunition |
| Caseless Shotgun Shell | `002B4AFB` | Ammunition |
| Heavy Particle Fuse | `002B558B` | Ammunition |
| Light Particle Fuse | `002B558A` | Ammunition |

### Medications (22)

| Item | FormID | Group |
| --- | --- | --- |
| Analgesic Poultice | `0003D3B2` | Medications |
| Anchored Immobilizers | `0003D3AD` | Medications |
| Antibiotic Cocktail | `0003D3A9` | Medications |
| Antibiotic Injector | `0003D3AF` | Medications |
| Antibiotic Paste | `0003D3AE` | Medications |
| Antibiotics | `002F4436` | Medications |
| Bandages | `002F4459` | Medications |
| Boosted Injector | `0003D3AC` | Medications |
| Boudicca | `0029A849` | Medications |
| Emergency Kit | `002A9DE8` | Medications |
| Heal Gel | `0003D3AB` | Medications |
| Heal Paste | `002F445C` | Medications |
| Heart+ | `0029CAD9` | Medications |
| Immobilizer | `002F445B` | Medications |
| Infused Bandages | `0003D3B0` | Medications |
| Injector | `002F445A` | Medications |
| Junk Flush | `00143CB1` | Medications |
| Med Pack | `0000ABF9` | Medications |
| Panacea | `0029A859` | Medications |
| Penicillin X | `0029A84F` | Medications |
| Repairing Immobilizer | `0003D3B1` | Medications |
| Snake Oil | `0029A850` | Medications |

### Chems (29)

| Item | FormID | Group |
| --- | --- | --- |
| Addichrone | `0029A851` | Chems |
| AddiJack | `001F3E85` | Chems |
| Alien Genetic Material | `000C1F57` | Chems |
| Amp | `0029A856` | Chems |
| Aurora | `002C5884` | Chems |
| BattleUp | `001F3E87` | Chems |
| Battlestim | `002A5024` | Chems |
| Black Hole Heart | `00122EA8` | Chems |
| CQB-X | `0029A85E` | Chems |
| Dwarf Star Heart | `00122EB6` | Chems |
| Frostwolf | `002C5885` | Chems |
| Giant Heart | `00122EA3` | Chems |
| Hippolyta | `002C5883` | Chems |
| Hypergiant Heart | `00122E9C` | Chems |
| Infantry Alpha | `0029A85C` | Chems |
| Neurajack | `002C5882` | Chems |
| O2 Shot | `001F3E84` | Chems |
| Panopticon | `002A5025` | Chems |
| Paramour | `002C5881` | Chems |
| Pick-Me-Up | `00255DCB` | Chems |
| Reconstim | `0029A855` | Chems |
| RedAMP | `001F3E86` | Chems |
| Red Trench | `002C587F` | Chems |
| S.T.E.V.E. | `00139E4B` | Chems |
| Squall | `002A9DE7` | Chems |
| Subgiant Heart | `00122EB1` | Chems |
| Supermassive Black Heart | `00122EAD` | Chems |
| Synapse Alpha | `002C5880` | Chems |
| Whiteout | `00143CB2` | Chems |

### Food & Beverages (277)

| Item | FormID | Group |
| --- | --- | --- |
| Cabernet Chunkignon | `00249C51` | Chunks |
| Chunks Apple | `00206770` | Chunks |
| Chunks Apple - Packaged | `00206771` | Chunks |
| Chunks Beef | `00206763` | Chunks |
| Chunks Beef - Packaged | `0020676F` | Chunks |
| Chunks Cake | `0020676D` | Chunks |
| Chunks Cake - Packaged | `0020676E` | Chunks |
| Chunks Cheesesteak | `0020676B` | Chunks |
| Chunks Cheesesteak - Packaged | `0020676C` | Chunks |
| Chunks Chick - Packaged | `0020676A` | Chunks |
| Chunks Chicken | `00206764` | Chunks |
| Chunks Choco | `00206769` | Chunks |
| Chunks Choco - Packaged | `00206768` | Chunks |
| Chunks Cola | `00249C52` | Chunks |
| Chunks Cola - Packaged | `00206767` | Chunks |
| Chunks Egg | `00206765` | Chunks |
| Chunks Egg - Packaged | `001E29A8` | Chunks |
| Chunks Pie | `0020675F` | Chunks |
| Chunks Pie - Packaged | `00206760` | Chunks |
| Chunks Potato | `00206761` | Chunks |
| Chunks Potato - Packaged | `00206762` | Chunks |
| Chunks Wine | `0020675D` | Chunks |
| Chunks Wine - Packaged | `0020675E` | Chunks |
| Synthameat Chicken | `002C7242` | Commercial Foods |
| Synthameat Ham | `002C7246` | Commercial Foods |
| Synthameat Hamburger | `002C7243` | Commercial Foods |
| Synthameat Multi | `000304D0` | Commercial Foods |
| Synthameat Steak | `002C7244` | Commercial Foods |
| Synthameat Turkey | `0029A861` | Commercial Foods |
| Synthameat Veal | `002C7245` | Commercial Foods |
| CAN-uck! Bacon | `002C722D` | Commercial Foods |
| CAN-uck! Double Double | `00249C49` | Commercial Foods |
| CAN-uck! Edmontonian | `00249C4A` | Commercial Foods |
| CAN-uck! Haligonian | `00249C4D` | Commercial Foods |
| CAN-uck! Ham Boys | `00249C4C` | Commercial Foods |
| CAN-uck! Maple Cola | `00249C48` | Commercial Foods |
| CAN-uck! Pancakes Plus | `002C7230` | Commercial Foods |
| CAN-uck! Pilsner | `002C720D` | Commercial Foods |
| CAN-uck! Poutine | `002C7231` | Commercial Foods |
| CAN-uck! Shepherd's Pie | `00249C4B` | Commercial Foods |
| CAN-uck! Tourtiere | `002C7232` | Commercial Foods |
| Container of Cereal | `00287D76` | Commercial Foods |
| Cheddar Snack Crackers | `002C7236` | Commercial Foods |
| Chocolate Labs | `002C723B` | Commercial Foods |
| Granola Mix | `002C7235` | Commercial Foods |
| Marshmallow Treat Cereal | `002C7238` | Commercial Foods |
| Meal Kit | `00191214` | Commercial Foods |
| Meal Pack - Cereal | `002C7221` | Commercial Foods |
| Meal Pack - Chicken | `002C721C` | Commercial Foods |
| Meal Pack - Eggs | `002C7222` | Commercial Foods |
| Meal Pack - Ramen | `002C721F` | Commercial Foods |
| Meal Pack - Shrimp | `002C721D` | Commercial Foods |
| Meal Pack - Sushi | `002C7220` | Commercial Foods |
| Meal Pack - Tofu | `002C721E` | Commercial Foods |
| Midnight Delight | `002C722C` | Commercial Foods |
| Miso Soup | `001EE5C5` | Commercial Foods |
| Miso Soup Minislurp | `001EE5C4` | Commercial Foods |
| Miso Soup Multipack | `001EE5C7` | Commercial Foods |
| Mochi | `001EDDDF` | Commercial Foods |
| Mochi Minibite | `001EDDDE` | Commercial Foods |
| Mochi Multipack | `001EDDE0` | Commercial Foods |
| Oat Clusters | `002C723A` | Commercial Foods |
| Instant Oatmeal | `002C7234` | Commercial Foods |
| Pizza Square | `002C7233` | Commercial Foods |
| Raisin Bran Cereal | `002C7237` | Commercial Foods |
| Ramen | `001EE441` | Commercial Foods |
| Ramen Minibite | `001EE442` | Commercial Foods |
| Ramen Multipack | `001EE440` | Commercial Foods |
| Seaweed Snacks | `0030283C` | Commercial Foods |
| Seaweed Minibite | `002C724D` | Commercial Foods |
| Seaweed Snacks Multipack | `0030283B` | Commercial Foods |
| Ships O' the Line Cereal | `002C7239` | Commercial Foods |
| Smoked Salmon Fillet | `0029A860` | Commercial Foods |
| Snack Pack - Apple Bites | `002C7223` | Commercial Foods |
| Snack Pack - Choco Bites | `002C7225` | Commercial Foods |
| Snack Pack - Gummi Bugs | `002C7226` | Commercial Foods |
| Snack Pack - Protein Bar | `002C7224` | Commercial Foods |
| Soba | `001EDDE5` | Commercial Foods |
| Soba Minibite | `001EDDE4` | Commercial Foods |
| Soba Multipack | `001EDDE6` | Commercial Foods |
| Opened Superfood Paste Kit | `001DFCB5` | Commercial Foods |
| Superfood Paste Kit | `001DFCB2` | Commercial Foods |
| Superfood Paste Set | `001DFCB3` | Commercial Foods |
| Sushi Rolls | `001DFCAA` | Commercial Foods |
| Sushi Rolls Minibite | `001DFCAB` | Commercial Foods |
| Sushi Rolls Multipack | `001DFCAC` | Commercial Foods |
| UC BattleMeal Multipack | `0030283E` | Commercial Foods |
| UC BattleMeal | `0029A893` | Commercial Foods |
| Udon | `001EDF0F` | Commercial Foods |
| Udon Minibite | `001EDF10` | Commercial Foods |
| Udon Multipack | `001EDF11` | Commercial Foods |
| Butter | `002C7C0A` | Produce & Ingredients |
| Carrot | `00092B98` | Produce & Ingredients |
| Celery | `00092B99` | Produce & Ingredients |
| Cheese | `001FC9C1` | Produce & Ingredients |
| Grapes | `00092B9A` | Produce & Ingredients |
| Lemon | `0004B1D8` | Produce & Ingredients |
| Lettuce | `00092B9B` | Produce & Ingredients |
| Lime | `0004B1D7` | Produce & Ingredients |
| Milk | `0019121F` | Produce & Ingredients |
| Onion | `00003A1F` | Produce & Ingredients |
| Orange | `00003A22` | Produce & Ingredients |
| Peach | `00003A23` | Produce & Ingredients |
| Pear | `00003A21` | Produce & Ingredients |
| Plum | `00003A27` | Produce & Ingredients |
| Potato | `00003A26` | Produce & Ingredients |
| Red Harvest Lentils | `002C7241` | Produce & Ingredients |
| Red Harvest Naan | `002C723F` | Produce & Ingredients |
| Red Harvest Rice | `0029B013` | Produce & Ingredients |
| Red Harvest Rye | `002C723C` | Produce & Ingredients |
| Red Harvest Spaghetti | `002C7240` | Produce & Ingredients |
| Red Harvest Wheat | `002C723D` | Produce & Ingredients |
| Red Harvest White | `002C723E` | Produce & Ingredients |
| Tomato | `00092B96` | Produce & Ingredients |
| Watermelon | `00092B97` | Produce & Ingredients |
| Yogurt | `002C7C09` | Produce & Ingredients |
| Alien Broth | `0029B046` | Beverages |
| Alien Energy Drink | `0029B047` | Beverages |
| Alien Liquor | `0029B04F` | Beverages |
| Alien Tea | `0029B052` | Beverages |
| Alien Tonic | `0029B048` | Beverages |
| Astral Lounge Special Sangria | `00249C2C` | Beverages |
| Bayu Private Reserve | `00249C2B` | Beverages |
| Beertini | `00249C0D` | Beverages |
| Fully-Loaded Bloody Mary | `0029B03F` | Beverages |
| Blend | `00249C2A` | Beverages |
| Boba Alien Tea | `0029B050` | Beverages |
| Boom Pop! Dynamite | `0029B040` | Beverages |
| Boom Pop! Cherry | `0029A863` | Beverages |
| Boom Pop! Cola | `002C71F5` | Beverages |
| Boom Pop! Black Licorice | `002C71F8` | Beverages |
| Boom Pop! Orange | `002C71F6` | Beverages |
| Boom Pop! Reactor | `003038FE` | Beverages |
| Boom Pop! Rhubarb | `002C71F7` | Beverages |
| Boom Pop! Root Beer | `002C71F4` | Beverages |
| Bourbon | `002C7211` | Beverages |
| Bullet Coffee | `0029B04B` | Beverages |
| Café et thé Prime | `0003D3A8` | Beverages |
| Chandra Cabernet Sauvignon | `002C7202` | Beverages |
| Chandra Chardonnay | `002C7204` | Beverages |
| Chandra Malbec | `002C7203` | Beverages |
| Chandra Merlot | `002C7208` | Beverages |
| Chandra Pinot Noir | `002C7206` | Beverages |
| Chandra Port | `002C7209` | Beverages |
| Chandra Riesling | `002C7205` | Beverages |
| Chandra Sauvignon Blanc | `002C7207` | Beverages |
| Chimera | `00249C28` | Beverages |
| Codos Crater | `00249C1A` | Beverages |
| Colonel's Choice | `0029B04E` | Beverages |
| Dark Lager | `00139E45` | Beverages |
| Departure Time | `00249C0F` | Beverages |
| Disastrous Shipwreck | `0029B042` | Beverages |
| Distilled Water | `0029B053` | Beverages |
| Drink Pack: Beer | `002C7217` | Beverages |
| Drink Pack: Milk | `002C7216` | Beverages |
| Drink Pack: Orange Juice | `002C721A` | Beverages |
| Drink Pack: Red Wine | `002C7215` | Beverages |
| Drink Pack: Vodka | `0029B00E` | Beverages |
| Drink Pack: Water | `002C7218` | Beverages |
| Drink Pack: Whiskey | `002C7219` | Beverages |
| Drink Pack: White Wine | `002C7214` | Beverages |
| Erdebrau Dark Can | `001FF69C` | Beverages |
| Erdebrau Lager Can | `001FF69E` | Beverages |
| Erdebrau Light Can | `001FF6A0` | Beverages |
| Erdebrau Pils Can | `001FF69A` | Beverages |
| Bog's Grog | `002C7210` | Beverages |
| Jake's Stout | `00249C0E` | Beverages |
| Kefir | `002C7213` | Beverages |
| Lumberjack Julep | `0029B04D` | Beverages |
| Chai Latte | `0029B03E` | Beverages |
| New Arrival | `00249C11` | Beverages |
| Orange Juice of Transcendence | `002DFB0B` | Beverages |
| Pale Ale | `00139E44` | Beverages |
| Red Ale | `00139E43` | Beverages |
| Red Harvest Amber Ale | `0001BBAB` | Beverages |
| Red Harvest Double Malt Whiskey | `0003614B` | Beverages |
| Red Harvest Milk Stout | `0001BBAC` | Beverages |
| Red Harvest Pale Ale | `0001BBAA` | Beverages |
| Red Harvest Single Malt Whiskey | `0003614C` | Beverages |
| Runaway Whiskey | `0016EC2D` | Beverages |
| Runner's Rush | `00249C1E` | Beverages |
| Solomon's Reserve | `00249C1B` | Beverages |
| High Gravity Reserve | `0037CEF7` | Beverages |
| Sparkling Wine | `001DFCB4` | Beverages |
| Sparkling Water | `000304CC` | Beverages |
| Sunray Tonic | `0029B04C` | Beverages |
| Supernova | `00243FA5` | Beverages |
| TerraBrew Classic | `00249C50` | Beverages |
| TerraBrew Espresso | `0029A894` | Beverages |
| TerraBrew Latte | `00249C4F` | Beverages |
| TerraBrew Macchiato | `003E3408` | Beverages |
| TerraBrew Cappuccino | `00249C4E` | Beverages |
| TerraBrew Cortado | `003E3407` | Beverages |
| The Top Shelf | `00249C3A` | Beverages |
| Tranquilitea Classic | `00002449` | Beverages |
| Tranquilitea Chamomile | `0009F549` | Beverages |
| Tranquilitea Dynastic | `0010FA08` | Beverages |
| Tranquilitea Earl Grey | `0010FA09` | Beverages |
| Tranquilitea Breakfast | `0010FA0A` | Beverages |
| Tranquilitea Lemon | `0010FA0C` | Beverages |
| Tranquilitea Lotus | `0010FA0F` | Beverages |
| Tranquilitea Easy Sleep | `003B7115` | Beverages |
| Tranquilitea Sunray | `003B7117` | Beverages |
| Velocity Blue | `003BF793` | Beverages |
| Velocity Green | `003BF792` | Beverages |
| Velocity Orange | `00249C26` | Beverages |
| Velocity Red | `00249C27` | Beverages |
| Velocity Violet | `00249C25` | Beverages |
| Velocity Yellow | `001EBE9E` | Beverages |
| Very Heavy Water | `0029B041` | Beverages |
| Viewport Original | `00249C10` | Beverages |
| Yellow Giant Splash | `0029B051` | Beverages |
| Yuko's Coffee | `0014098A` | Beverages |
| Alien Jerky | `002C7C0C` | Prepared Meals |
| Alien Kebabs | `0029B061` | Prepared Meals |
| Alien Pie | `0029B063` | Prepared Meals |
| Alien Sandwich | `0029B062` | Prepared Meals |
| Alien Scramble | `0029B065` | Prepared Meals |
| Alien Stew | `0029B066` | Prepared Meals |
| Alien Stir Fry | `0029B064` | Prepared Meals |
| Astral Sliders | `00249C31` | Prepared Meals |
| Baguette | `002543B9` | Prepared Meals |
| Barbacoa Wrap | `0029B054` | Prepared Meals |
| Bart's Chili | `00249C46` | Prepared Meals |
| Beer Brat Platter | `00249C22` | Prepared Meals |
| Pappardelle Bolognese | `0029B057` | Prepared Meals |
| Spaghetti Carbonara | `0029B058` | Prepared Meals |
| Chapaguri | `002C7C0D` | Prepared Meals |
| Chicken Marsala | `0029B05C` | Prepared Meals |
| Chicken Tikka | `0029B05A` | Prepared Meals |
| Star Cluster Marsala | `00122E95` | Prepared Meals |
| Crawler Bisque | `00249C32` | Prepared Meals |
| Creature Jam | `0029B05E` | Prepared Meals |
| Crispy Alien Nuggets | `0029B060` | Prepared Meals |
| Doro Wat | `0029B059` | Prepared Meals |
| Fried Pickles | `00249C20` | Prepared Meals |
| FullFood Spiced Worms | `000304CE` | Prepared Meals |
| Galaxy Lo Mein | `00122E94` | Prepared Meals |
| Grilled Cheese Sandwich | `0029B05D` | Prepared Meals |
| Ham and Cheese Sandwich | `002C722B` | Prepared Meals |
| Jemison Wellington | `00249C35` | Prepared Meals |
| Kiffles | `00249C14` | Prepared Meals |
| Latkes | `002383E9` | Prepared Meals |
| Dal Makhani | `0029B056` | Prepared Meals |
| Meal Tray | `00240220` | Prepared Meals |
| Meatloaf | `0029B05B` | Prepared Meals |
| Grandpa's Meatloaf | `00165073` | Prepared Meals |
| Melon Caviar | `00249C2E` | Prepared Meals |
| Midnight Special | `00249C44` | Prepared Meals |
| Nebula Wat | `00122E96` | Prepared Meals |
| Panache | `00249C38` | Prepared Meals |
| Patty Melt | `00249C21` | Prepared Meals |
| Pepper Steak Sandwich | `001944E4` | Prepared Meals |
| Pierogis | `00249C13` | Prepared Meals |
| Pit Chops | `00249C45` | Prepared Meals |
| Reuben | `0029B055` | Prepared Meals |
| Sandwich | `002543B7` | Prepared Meals |
| Bitten Sandwich | `002543B8` | Prepared Meals |
| Shepherd's Pie | `00249C23` | Prepared Meals |
| Gazpacho | `00249C33` | Prepared Meals |
| Stellar Kebabs | `00122E98` | Prepared Meals |
| Lounge Special | `00249C2D` | Prepared Meals |
| Dawn's Roost Strip | `00249C30` | Prepared Meals |
| Sweet Rolls | `00137524` | Prepared Meals |
| Liver Pate | `00249C36` | Prepared Meals |
| Ta'ameya Pita | `00249C15` | Prepared Meals |
| The Strip | `00249C3D` | Prepared Meals |
| The Rack | `001F36F2` | Prepared Meals |
| Trilo Bites | `00249C37` | Prepared Meals |
| The Deep | `00249C3C` | Prepared Meals |
| Toast | `001DFCAE` | Prepared Meals |
| Trawl | `00249C3F` | Prepared Meals |
| Veggie Grinder | `00249C1F` | Prepared Meals |
| Xenofresh Paella | `00249C42` | Prepared Meals |
| Xenofresh Ramen | `00249C41` | Prepared Meals |
| Xenowurst | `0029B05F` | Prepared Meals |
| Xenoyaki | `00249C40` | Prepared Meals |

### Throwables (11)

| Item | FormID | Group |
| --- | --- | --- |
| Cryo Mine | `00389F34` | Throwables |
| Frag Grenade | `000115EF` | Throwables |
| Fragmentation Mine | `0004A41A` | Throwables |
| Impact Grenade | `0026D89F` | Throwables |
| Incendiary Grenade | `0026F180` | Throwables |
| Inferno Mine | `00389F33` | Throwables |
| Particle Grenade | `0026D89E` | Throwables |
| Shrapnel Grenade | `0026D89D` | Throwables |
| Stun Mine | `003C23E3` | Throwables |
| Tesla Pylon | `00389F37` | Throwables |
| Toxic Gas Mine | `003C23E4` | Throwables |

### Skill Magazines (105)

| Item | FormID | Group |
| --- | --- | --- |
| CombaTech Catalog 01 | `00212940` | CombaTech Catalog |
| CombaTech Catalog 02 | `0021293E` | CombaTech Catalog |
| CombaTech Catalog 03 | `0021293D` | CombaTech Catalog |
| CombaTech Catalog 04 | `0021293C` | CombaTech Catalog |
| CombaTech Catalog 05 | `0021293B` | CombaTech Catalog |
| Constellation Guide 01 | `00208E91` | Constellation Guide |
| Constellation Guide 02 | `00208E90` | Constellation Guide |
| Constellation Guide 03 | `00208E8F` | Constellation Guide |
| Constellation Guide 04 | `00208E8E` | Constellation Guide |
| Constellation Guide 05 | `00208E8D` | Constellation Guide |
| Cyber Runner's Cipher 01 | `00208D8E` | Cyber Runner's Cipher |
| Cyber Runner's Cipher 02 | `00208D8D` | Cyber Runner's Cipher |
| Cyber Runner's Cipher 03 | `00208D8C` | Cyber Runner's Cipher |
| Cyber Runner's Cipher 04 | `00208D8B` | Cyber Runner's Cipher |
| Cyber Runner's Cipher 05 | `00208D8A` | Cyber Runner's Cipher |
| Freestar Captain's Log 01 | `00201BD7` | Freestar Captain's Log |
| Freestar Captain's Log 02 | `00201BD6` | Freestar Captain's Log |
| Freestar Captain's Log 03 | `00201BD5` | Freestar Captain's Log |
| Freestar Captain's Log 04 | `00201BD4` | Freestar Captain's Log |
| Freestar Captain's Log 05 | `00201BD3` | Freestar Captain's Log |
| GRUNT Issue 01 | `0021D05A` | GRUNT |
| GRUNT Issue 02 | `0021B050` | GRUNT |
| GRUNT Issue 03 | `0021B04F` | GRUNT |
| GRUNT Issue 04 | `0021B04E` | GRUNT |
| GRUNT Issue 05 | `0021B04D` | GRUNT |
| GRUNT Issue 06 | `0021B04C` | GRUNT |
| GRUNT Issue 07 | `0021B04B` | GRUNT |
| GRUNT Issue 08 | `0021B04A` | GRUNT |
| GRUNT Issue 09 | `0021B049` | GRUNT |
| GRUNT Issue 10 | `0021B048` | GRUNT |
| Gunslinger's Guide 01 | `0020BB30` | Gunslinger's Guide |
| Gunslinger's Guide 02 | `0020BB2F` | Gunslinger's Guide |
| Gunslinger's Guide 03 | `0020BB2E` | Gunslinger's Guide |
| Gunslinger's Guide 04 | `0020BB2D` | Gunslinger's Guide |
| Gunslinger's Guide 05 | `0020BB2C` | Gunslinger's Guide |
| Kryx's Journal Entry 01 | `00209093` | Kryx's Journal Entry |
| Kryx's Journal Entry 02 | `00209092` | Kryx's Journal Entry |
| Kryx's Journal Entry 03 | `00209091` | Kryx's Journal Entry |
| Kryx's Journal Entry 04 | `00209090` | Kryx's Journal Entry |
| Kryx's Journal Entry 05 | `0020908F` | Kryx's Journal Entry |
| Mining Monthly Issue 01 | `0020B4B5` | Mining Monthly |
| Mining Monthly Issue 02 | `0020B4B4` | Mining Monthly |
| Mining Monthly Issue 03 | `0020B4B3` | Mining Monthly |
| Mining Monthly Issue 04 | `0020B4B2` | Mining Monthly |
| Mining Monthly Issue 05 | `0020B4B1` | Mining Monthly |
| Mining Monthly Issue 06 | `0020B4B0` | Mining Monthly |
| Mining Monthly Issue 07 | `0020B4AF` | Mining Monthly |
| Mining Monthly Issue 08 | `0020B4AE` | Mining Monthly |
| Mining Monthly Issue 09 | `0020B4AD` | Mining Monthly |
| Mining Monthly Issue 10 | `0020B4AC` | Mining Monthly |
| Neon Nights 01 | `00200A88` | Neon Nights |
| Neon Nights 02 | `00200A87` | Neon Nights |
| Neon Nights 03 | `00200A86` | Neon Nights |
| Neon Nights 04 | `00200A85` | Neon Nights |
| Neon Nights 05 | `00200A84` | Neon Nights |
| Nova Galactic Manual 01 | `002009B6` | Nova Galactic Manual |
| Nova Galactic Manual 02 | `002009B5` | Nova Galactic Manual |
| Nova Galactic Manual 03 | `002009B4` | Nova Galactic Manual |
| Nova Galactic Manual 04 | `002009B3` | Nova Galactic Manual |
| Nova Galactic Manual 05 | `002009B2` | Nova Galactic Manual |
| Nova Galactic Manual 06 | `002009B1` | Nova Galactic Manual |
| Nova Galactic Manual 07 | `002009B0` | Nova Galactic Manual |
| Nova Galactic Manual 08 | `002009AF` | Nova Galactic Manual |
| Nova Galactic Manual 09 | `002009AE` | Nova Galactic Manual |
| Nova Galactic Manual 10 | `002009AD` | Nova Galactic Manual |
| Peak Performance 01 | `00202D9E` | Peak Performance |
| Peak Performance 02 | `00202D9D` | Peak Performance |
| Peak Performance 03 | `00202D9C` | Peak Performance |
| Peak Performance 04 | `00202D9B` | Peak Performance |
| Peak Performance 05 | `00202D9A` | Peak Performance |
| Solomon's Adventures 01 | `00208D89` | Solomon's Adventures |
| Solomon's Adventures 02 | `00208D88` | Solomon's Adventures |
| Solomon's Adventures 03 | `00208D87` | Solomon's Adventures |
| Solomon's Adventures 04 | `00208D86` | Solomon's Adventures |
| Solomon's Adventures 05 | `00208D85` | Solomon's Adventures |
| The New Atlantian 01 | `001FF726` | The New Atlantian |
| The New Atlantian 02 | `001FF725` | The New Atlantian |
| The New Atlantian 03 | `001FF724` | The New Atlantian |
| The New Atlantian 04 | `001FF723` | The New Atlantian |
| The New Atlantian 05 | `001FF722` | The New Atlantian |
| Trackers Primer 01 | `0020909B` | Trackers Primer |
| Trackers Primer 02 | `0020909A` | Trackers Primer |
| Trackers Primer 03 | `00209099` | Trackers Primer |
| Trackers Primer 04 | `00209098` | Trackers Primer |
| Trackers Primer 05 | `00209097` | Trackers Primer |
| UC Defense Manual 01 | `00209FBA` | UC Defense Manual |
| UC Defense Manual 02 | `00209FB9` | UC Defense Manual |
| UC Defense Manual 03 | `00209FB8` | UC Defense Manual |
| UC Defense Manual 04 | `00209FB7` | UC Defense Manual |
| UC Defense Manual 05 | `00209FB6` | UC Defense Manual |
| Va'ruun Scripture 01 | `0020A924` | Va'ruun Scripture |
| Va'ruun Scripture 02 | `0020A923` | Va'ruun Scripture |
| Va'ruun Scripture 03 | `0020A922` | Va'ruun Scripture |
| Va'ruun Scripture 04 | `0020A921` | Va'ruun Scripture |
| Va'ruun Scripture 05 | `0020A920` | Va'ruun Scripture |
| Va'ruun Scripture 06 | `0020A91F` | Va'ruun Scripture |
| Va'ruun Scripture 07 | `0020A91E` | Va'ruun Scripture |
| Va'ruun Scripture 08 | `0020A91D` | Va'ruun Scripture |
| Va'ruun Scripture 09 | `0020A91C` | Va'ruun Scripture |
| Va'ruun Scripture 10 | `0020A91B` | Va'ruun Scripture |
| Vanguard Space Tactics 01 | `002009D8` | Vanguard Space Tactics |
| Vanguard Space Tactics 02 | `002009D7` | Vanguard Space Tactics |
| Vanguard Space Tactics 03 | `002009D6` | Vanguard Space Tactics |
| Vanguard Space Tactics 04 | `002009D5` | Vanguard Space Tactics |
| Vanguard Space Tactics 05 | `002009D4` | Vanguard Space Tactics |

### Currency (2)

| Item | FormID | Group |
| --- | --- | --- |
| Astra | `002EE741` | Currency |
| Credits | `0000000F` | Currency |

### Utility Items (3)

| Item | FormID | Group |
| --- | --- | --- |
| Digipick | `0000000A` | Utility Items |
| Ship Parts | `0003FB19` | Utility Items |
| X-Tech | `02033E3D` | Utility Items |

The first two characters of the X-Tech code depend on your installed DLC. If `02033E3D` adds nothing, try `01033E3D`, or use Advanced Commands, Search Records to find the code in your game, then enter it in the X-Tech code box of the Currency & Utility action.

### Contraband (16)

| Item | FormID | Group |
| --- | --- | --- |
| Aurora | `002C5884` | Individual Items |
| Black Market Antiquities | `00155682` | Individual Items |
| Mech Components | `00155681` | Individual Items |
| Sentient AI Adapters | `00155680` | Individual Items |
| Stolen Artwork | `0015567F` | Individual Items |
| Harvested Organs | `0015567E` | Individual Items |
| Va'ruun Heretic Writings | `0015567D` | Individual Items |
| Xenowarfare Tech | `0015567C` | Individual Items |
| Crate of Aurora | `001B1DCD` | Mission Contraband |
| Crate of Mech Components | `001B170D` | Mission Contraband |
| Crate of Va'ruun Heretic Writings | `001B170C` | Mission Contraband |
| Crate of Harvested Organs | `001B170B` | Mission Contraband |
| Crate of Xenowarfare Tech | `001B170A` | Mission Contraband |
| Crate of Sentient AI Adapters | `001B0682` | Mission Contraband |
| Crate of Black Market Antiquities | `001B0681` | Mission Contraband |
| Crate of Stolen Artwork | `001B0680` | Mission Contraband |

## Appendix B — Weather catalog

| Weather | FormID |
| --- | --- |
| Clear | `0002B07E` |
| Clear - light haze | `0002B085` |
| Clear - light mist | `0002B087` |
| Clear - dense mist | `0002B084` |
| Partly cloudy 1 | `0002B544` |
| Partly cloudy 2 | `0002B554` |
| Partly cloudy 3 | `0002B565` |
| Cloudy 1 | `0002B088` |
| Cloudy 2 | `0002B4FB` |
| Overcast 1 | `0002B53C` |
| Overcast 2 | `0002B540` |
| Light fog | `0002B51F` |
| Medium fog | `0002B523` |
| Heavy fog | `0002B527` |
| Rain | `000C3048` |
| Heavy rain | `000C3049` |
| Thunderstorm | `000C304E` |
| Snow | `000C304C` |
| Heavy snow | `000C304D` |
| Sandstorm | `000E8325` |
| Heavy sandstorm | `000C304B` |
| Clear - frozen climate | `001411C3` |
| Partly cloudy - frozen climate | `001411BF` |
| Overcast - frozen climate | `0028A877` |
| Burning Haze | `000405FB` |
| Sandstorm (alternate) | `000C304A` |

## Appendix C — Travel and crew catalogs

### Destinations

| Destination | Cell EditorID |
| --- | --- |
| New Atlantis - Viewport | `NAViewport` |
| New Atlantis - Lodge | `CityNewAtlantisLodgeInt` |
| New Atlantis - The Well | `CityNewAtlantisWell` |
| Akila City - Coe Plaza | `CityAkilaCityCoePlaza01` |
| Akila City - Midtown Minerals | `CityAkilaCityMidtownMinerals` |
| Akila City - Trade Authority | `CityAkilaCityTradeAuthority` |
| Neon - Core | `CityNeonCore` |
| Cydonia - Central Hub | `CityCydoniaMainLevel` |
| Paradiso - Hotel | `SM008ParadisoHotel` |
| HopeTown | `SettleHopeTown01` |
| Gagarin Landing | `GagarinExt01` |
| The Den - Interior | `StationTheDen` |
| The Key - Interior | `StationTheKeyInterior` |
| Red Mile | `SettleRedMile01` |
| New Atlantis - Spaceport | `NewAtlantisSpaceport` |
| New Atlantis - Commercial District | `NACommercialDistrict` |
| New Atlantis - Residential District | `NAResidentialStart` |
| New Atlantis - MAST Transit | `NAMastStation01` |
| New Atlantis - Centaurian Arsenal | `CityNewAtlantisStoreCentaurianArsenal` |
| New Atlantis - CJ's | `CityNewAtlantisStoreCJs` |
| New Atlantis - Outland | `CityNewAtlantisStoreOutland` |
| New Atlantis - UC Distribution | `CityNewAtlantisStoreUCDistribution` |
| New Atlantis - EIT Clothiers | `CityNewAtlantisStoreEITClothiers` |
| New Atlantis - UC Security Office | `CityNewAtlantisUCSecurityOffice` |
| New Atlantis - Freestar Embassy | `CityNewAtlantisFreestarEmbassy` |
| Akila City - Spaceport | `CityAkilaSpaceport01` |
| Akila City - Laredo Firearms | `CityAkilaCityLaredoFirearms` |
| Akila City - The Rock | `CityAkilaCityTheRock` |
| Akila City - Enhance! | `CityAkilaCityEnhance` |
| Akila City - TerraBrew | `CityAkilaCityTerrabrew` |
| Akila City - Stoneroot Inn | `CityAkilaCityStonerootInn` |
| Akila City - GalBank | `CityAkilaCityGalBank` |
| Akila City - Core Residence | `CityAkilaCityPlayerHouseNice` |
| Akila City - Stretch Apartment | `CityAkilaCityPlayerHousePoor` |
| Neon - Spaceport | `NeonSpaceport` |
| Neon - Sieghart's Outfitters | `CityNeonSieghartsOutfitters` |
| Neon - Stroud-Eklund Showroom | `CityNeonStroudEklund` |
| Neon - Emporium | `CityNeonEmporium` |
| Neon - Astral Lounge | `CityNeonTradeTowerAstralLounge` |
| Neon - Kore Kinetics | `CityNeonTradeTowerKoreKinetics` |
| Neon - Enhance! | `CityNeonEnhance` |
| Neon - Reliant Medical | `CityNeonReliantMedical` |
| Neon - Volii Hotel | `CityNeonVoliiHotel` |
| Neon - Taiyo Astroneering | `SettleTaiyoStore` |
| Neon - Ryujin HQ | `LC044RyujinIndustriesHQ` |
| Neon - Sky Suite | `CityNeonTradeTowerPlayerHousing` |
| Cydonia - Spaceport | `CydoniaSpaceport01` |
| Cydonia - Residential | `CityCydoniaMainLevel02` |
| Cydonia - Exterior | `CydoniaExt01` |
| Paradiso - Exterior | `SettleParadiso` |
| HopeTown - HopeTech | `SettleHopeTech` |
| New Homestead | `SettleNewHomestead01` |
| Eleos Retreat | `SettleEleosRetreat` |
| The Eye - Interior | `ssTheEyeInt` |
| Deimos Staryard | `ssSettleDeimosStaryard` |
| Stroud-Eklund Staryard | `ssSettleStroudEklundStaryard` |
| The Clinic - Interior | `StationTheClinic01` |
| Dazra - Landing Pad (Shattered Space required) | `DazraCityLandingPad01` |
| Dazra - The Keep (Shattered Space required) | `SFBGS001DazraTheKeep` |

### Named crew

| Crew member | Placed reference ID |
| --- | --- |
| Amelia Earhart | `00299F66` |
| Betty Howser | `0020DC69` |
| Erick Von Price | `0022198C` |
| Gideon Aker | `00015064` |
| Hadrian Sanon | `002B17C4` |
| Heller | `0000563C` |
| Marika Boros | `00015062` |
| Rafael Aguerro | `000C4632` |
| Simeon Bankowski | `00015063` |
| Supervisor Lin | `00005639` |
| Vasco | `000057BE` |

## Appendix D — Skill catalog

| Skill | Perk FormID | Category |
| --- | --- | --- |
| Boxing | `002C59DF` | Physical |
| Fitness | `002CE2DD` | Physical |
| Stealth | `002CFCB2` | Physical |
| Weight Lifting | `002C59D9` | Physical |
| Wellness | `002CE2E1` | Physical |
| Energy Weapon Dissipation | `002C59E2` | Physical |
| Environmental Conditioning | `0028AE17` | Physical |
| Gymnastics | `0028AE29` | Physical |
| Nutrition | `002CFCAD` | Physical |
| Pain Tolerance | `002CFCAE` | Physical |
| Cellular Regeneration | `0028AE14` | Physical |
| Decontamination | `002CE2A0` | Physical |
| Martial Arts | `002C5554` | Physical |
| Concealment | `002C555E` | Physical |
| Neurostrikes | `002C53B4` | Physical |
| Rejuvenation | `0028AE13` | Physical |
| Commerce | `002C5A8E` | Social |
| Gastronomy | `002C5A94` | Social |
| Persuasion | `0022EC82` | Social |
| Scavenging | `0028B853` | Social |
| Theft | `002C555B` | Social |
| Deception | `002CFCAF` | Social |
| Diplomacy | `002C59E1` | Social |
| Intimidation | `002C59DE` | Social |
| Isolation | `002C53AE` | Social |
| Negotiation | `002C555F` | Social |
| Instigation | `002C555D` | Social |
| Leadership | `002C890D` | Social |
| Outpost Management | `0023826F` | Social |
| Manipulation | `002C5555` | Social |
| Ship Command | `002C53B3` | Social |
| Xenosociology | `002C53B0` | Social |
| Ballistics | `002CFCAB` | Combat |
| Dueling | `002CFCB0` | Combat |
| Lasers | `002C59DD` | Combat |
| Pistol Certification | `002080FF` | Combat |
| Shotgun Certification | `0027DF97` | Combat |
| Demolitions | `002C5556` | Combat |
| Heavy Weapons Certification | `00147E38` | Combat |
| Incapacitation | `0027DF96` | Combat |
| Particle Beams | `0027BAFD` | Combat |
| Rifle Certification | `002CE2E0` | Combat |
| Marksmanship | `002C890B` | Combat |
| Rapid Reloading | `002C555A` | Combat |
| Sniper Certification | `002C53B1` | Combat |
| Targeting | `002C59DA` | Combat |
| Armor Penetration | `0027DF94` | Combat |
| Crippling | `0027CBBA` | Combat |
| Sharpshooting | `002C53AF` | Combat |
| Astrodynamics | `002C5560` | Science |
| Geology | `002CE29F` | Science |
| Medicine | `002CE2DF` | Science |
| Research Methods | `002C555C` | Science |
| Surveying | `0027CBC1` | Science |
| Botany | `002C5557` | Science |
| Scanning | `002CFCB1` | Science |
| Spacesuit Design | `0027CBC3` | Science |
| Weapon Engineering | `002C890C` | Science |
| Zoology | `002C5552` | Science |
| Astrophysics | `0027CBBB` | Science |
| Chemistry | `002CE2C0` | Science |
| Outpost Engineering | `002C59E0` | Science |
| Aneutronic Fusion | `002C2C5A` | Science |
| Planetary Habitation | `0027CBC2` | Science |
| Special Projects | `0004CE2D` | Science |
| Ballistic Weapon Systems | `002CE2C2` | Tech |
| Boost Pack Training | `00146C2C` | Tech |
| Piloting | `002CFCAC` | Tech |
| Security | `002CE2E2` | Tech |
| Targeting Control Systems | `002C5559` | Tech |
| Energy Weapon Systems | `002C59DB` | Tech |
| Engine Systems | `002CE2DE` | Tech |
| Payloads | `00143B6B` | Tech |
| Shield Systems | `002C2C59` | Tech |
| Missile Weapon Systems | `002C5558` | Tech |
| Particle Beam Weapon Systems | `002C2C5B` | Tech |
| Robotics | `002C5553` | Tech |
| Starship Design | `002C59DC` | Tech |
| Starship Engineering | `002AC953` | Tech |
| Automated Weapon Systems | `0027B9ED` | Tech |
| Boost Assault Training | `0008C3EE` | Tech |
| EM Weapon Systems | `002C53B2` | Tech |

## Appendix E — Starborn power catalog

| Power | Spell FormID | Perk FormID |
| --- | --- | --- |
| Alien Reanimation | `002C538F` | `0025E19D` |
| Anti-Gravity Field | `002BACBA` | `0025E19C` |
| Create Vacuum | `002C5390` | `0025E19B` |
| Creators' Peace | `002C538D` | `0025E19A` |
| Earthbound | `002BACB5` | `0025E199` |
| Elemental Pull | `002C5391` | `0025E198` |
| Eternal Harvest | `002BACB4` | `0025E197` |
| Grav Dash | `002C538C` | `0025E196` |
| Gravity Wave | `002C5A62` | `0025E195` |
| Gravity Well | `002BACB7` | `0025E193` |
| Inner Demon | `002C5399` | `0025E192` |
| Life Forced | `002C538B` | `0025E191` |
| Moon Form | `002C5A4E` | `0025E190` |
| Parallel Self | `002C5A67` | `0025E18E` |
| Particle Beam | `002C5A66` | `0025E18D` |
| Personal Atmosphere | `002C5389` | `0025E18C` |
| Phased Time | `002C5A63` | `0025E18B` |
| Precognition | `002C538A` | `0025E18F` |
| Reactive Shield | `002BACB6` | `0025E19E` |
| Sense Star Stuff | `002C5A54` | `0025E18A` |
| Solar Flare | `002C5A59` | `0025E189` |
| Sunless Space | `002C5388` | `0025E188` |
| Supernova | `002C5387` | `0025E187` |
| Void Form | `002C5A53` | `0025E186` |

## Appendix F — Research catalog

| Project | FormID | Category | Branch |
| --- | --- | --- | --- |
| Performance Enhancement 1 | `00389EEF` | Pharmacology | Performance Enhancement |
| Performance Enhancement 2 | `00389EF0` | Pharmacology | Performance Enhancement |
| Performance Enhancement 3 | `00389EF1` | Pharmacology | Performance Enhancement |
| Performance Enhancement 4 | `00389EF2` | Pharmacology | Performance Enhancement |
| Medical Treatment 1 | `00389EEA` | Pharmacology | Medical Treatment |
| Medical Treatment 2 | `00389EEB` | Pharmacology | Medical Treatment |
| Medical Treatment 3 | `00389EEC` | Pharmacology | Medical Treatment |
| Medical Treatment 4 | `00389EED` | Pharmacology | Medical Treatment |
| Innovative Synthesis 1 | `00389EF4` | Pharmacology | Innovative Synthesis |
| Innovative Synthesis 2 | `00389EF5` | Pharmacology | Innovative Synthesis |
| Innovative Synthesis 3 | `00389EF6` | Pharmacology | Innovative Synthesis |
| Old Earth Cuisine 1 | `00389F01` | Food & Drink | Old Earth Cuisine |
| Old Earth Cuisine 2 | `00389F02` | Food & Drink | Old Earth Cuisine |
| Old Earth Cuisine 3 | `00389F03` | Food & Drink | Old Earth Cuisine |
| Old Earth Cuisine 4 | `00389F04` | Food & Drink | Old Earth Cuisine |
| Exotic Recipes 1 | `00389F05` | Food & Drink | Exotic Recipes |
| Exotic Recipes 2 | `00389F06` | Food & Drink | Exotic Recipes |
| Exotic Recipes 3 | `00389F07` | Food & Drink | Exotic Recipes |
| Exotic Recipes 4 | `00389F08` | Food & Drink | Exotic Recipes |
| Beverage Development 1 | `00389EFD` | Food & Drink | Beverage Development |
| Beverage Development 2 | `00389EFE` | Food & Drink | Beverage Development |
| Beverage Development 3 | `00389EFF` | Food & Drink | Beverage Development |
| Beverage Development 4 | `00389F00` | Food & Drink | Beverage Development |
| Mixology 1 | `00389EF9` | Food & Drink | Mixology |
| Mixology 2 | `00389EFA` | Food & Drink | Mixology |
| Mixology 3 | `00389EFB` | Food & Drink | Mixology |
| Mixology 4 | `00389EFC` | Food & Drink | Mixology |
| Manufacturing 1 | `00389F11` | Outpost Development | Manufacturing |
| Manufacturing 2 | `00389F12` | Outpost Development | Manufacturing |
| Manufacturing 3 | `00389F13` | Outpost Development | Manufacturing |
| Resource Extraction 1 | `00389F0B` | Outpost Development | Resource Extraction |
| Resource Extraction 2 | `00389F0C` | Outpost Development | Resource Extraction |
| Decoration 1 | `00100B8B` | Outpost Development | Decoration |
| Decoration 2 | `00100B8A` | Outpost Development | Decoration |
| Decoration 3 | `00100B8C` | Outpost Development | Decoration |
| Horticulture 1 | `00389F09` | Outpost Development | Horticulture |
| Horticulture 2 | `00389F0A` | Outpost Development | Horticulture |
| Domestication 1 | `003E3D4D` | Outpost Development | Domestication |
| Domestication 2 | `003E3D4E` | Outpost Development | Domestication |
| Power Generation 1 | `00389F14` | Outpost Development | Power Generation |
| Power Generation 2 | `00389F15` | Outpost Development | Power Generation |
| Power Generation 3 | `00389F16` | Outpost Development | Power Generation |
| Power Generation 4 | `00389F17` | Outpost Development | Power Generation |
| Robots 1 | `00389F0F` | Outpost Development | Robots |
| Robots 2 | `00389F10` | Outpost Development | Robots |
| Outpost Defense 1 | `00389F0D` | Outpost Development | Outpost Defense |
| Outpost Defense 2 | `00389F0E` | Outpost Development | Outpost Defense |
| Helmet Mods 1 | `00178D1B` | Equipment | Helmet Mods |
| Helmet Mods 2 | `00178D1C` | Equipment | Helmet Mods |
| Helmet Mods 3 | `00178D1D` | Equipment | Helmet Mods |
| Spacesuit Mods 1 | `001520B9` | Equipment | Spacesuit Mods |
| Spacesuit Mods 2 | `00178D03` | Equipment | Spacesuit Mods |
| Spacesuit Mods 3 | `00178D1A` | Equipment | Spacesuit Mods |
| Pack Mods 1 | `000C11A5` | Equipment | Pack Mods |
| Pack Mods 2 | `000C11A6` | Equipment | Pack Mods |
| Pack Mods 3 | `000C11A7` | Equipment | Pack Mods |
| Barrel Mods 1 | `00389F18` | Weaponry | Barrel Mods |
| Barrel Mods 2 | `00389F19` | Weaponry | Barrel Mods |
| Grip and Stock Mods 1 | `00389F22` | Weaponry | Grip and Stock Mods |
| Grip and Stock Mods 2 | `00389F23` | Weaponry | Grip and Stock Mods |
| Grip and Stock Mods 3 | `00389F24` | Weaponry | Grip and Stock Mods |
| Optic and Laser Mods 1 | `00389F1C` | Weaponry | Optic and Laser Mods |
| Optic and Laser Mods 2 | `00389F1D` | Weaponry | Optic and Laser Mods |
| Optic and Laser Mods 3 | `00389F1E` | Weaponry | Optic and Laser Mods |
| Muzzle Mods 1 | `00389F27` | Weaponry | Muzzle Mods |
| Muzzle Mods 2 | `00389F28` | Weaponry | Muzzle Mods |
| Muzzle Mods 3 | `00389F29` | Weaponry | Muzzle Mods |
| Magazine and Battery Mods 1 | `00389F1A` | Weaponry | Magazine and Battery Mods |
| Magazine and Battery Mods 2 | `00389F1B` | Weaponry | Magazine and Battery Mods |
| Magazine and Battery Mods 3 | `00380C4D` | Weaponry | Magazine and Battery Mods |
| Internal Mods 1 | `00389F1F` | Weaponry | Internal Mods |
| Internal Mods 2 | `00389F20` | Weaponry | Internal Mods |
| Internal Mods 3 | `00389F21` | Weaponry | Internal Mods |
| Receiver Mods 1 | `00389F25` | Weaponry | Receiver Mods |
| Receiver Mods 2 | `00389F26` | Weaponry | Receiver Mods |
| Blade Mods 1 | `002FB457` | Weaponry | Blade Mods |
| Blade Mods 2 | `002FB456` | Weaponry | Blade Mods |
| Handle Mods 1 | `002FB459` | Weaponry | Handle Mods |
| Handle Mods 2 | `002FB458` | Weaponry | Handle Mods |
| Ammunition 1 | `002C0D72` | Weaponry | Ammunition |
| Ammunition 2 | `002C0D73` | Weaponry | Ammunition |
| Ammunition 3 | `002C0D75` | Weaponry | Ammunition |

## Appendix G — Starter quest catalog (spoilers)

| Quest | FormID | Category |
| --- | --- | --- |
| One Small Step | `00003448` | Main quests |
| The Old Neighborhood | `000114CD` | Main quests |
| The Empty Nest | `000114C9` | Main quests |
| Back to Vectera | `0001638D` | Main quests |
| Into the Unknown | `000160A9` | Main quests |
| All That Money Can Buy | `002C1C9B` | Main quests |
| Starborn | `00021BEF` | Main quests |
| Further Into the Unknown | `00017CE8` | Main quests |
| Short Sighted | `001B41D1` | Main quests |
| No Sudden Moves | `00017CE7` | Main quests |
| High Price to Pay | `002C6D74` | Main quests |
| Missed Beyond Measure | `002BACF9` | Main quests |
| Unity | `002583F2` | Main quests |
| In Their Footsteps | `002B1B8E` | Main quests |
| Unearthed | `002A8001` | Main quests |
| Final Glimpses | `00256B02` | Main quests |
| Entangled | `00257DE1` | Main quests |
| Revelation | `0018AE76` | Main quests |
| One Giant Leap | `0024EF9C` | Main quests |
| Mantis | `001CD001` | Side and companion quests |
| First Contact | `00258694` | Side and companion quests |
| Juno's Gambit | `001A03D4` | Side and companion quests |
| Groundpounder | `001F3A36` | Side and companion quests |
| Operation Starseed | `0029A00C` | Side and companion quests |
| In Memoriam | `002C7C11` | Side and companion quests |
| Divided Loyalties | `0021ECD0` | Side and companion quests |
| Matters of the Hart | `00263262` | Side and companion quests |
| Breach of Contract | `000369AB` | Side and companion quests |
| Overdesigned | `00299E79` | Side and companion quests |
| Alternating Currents | `00270716` | Side and companion quests |
| Tapping the Grid | `0027071C` | Side and companion quests |

## Legal notice

Console Commander for Starfield is an independent third-party utility and is not affiliated with or endorsed by Bethesda Softworks or ZeniMax Media. Starfield is a trademark of its respective owner and is used to identify game compatibility.

Support: commandfoundrysupport@gmail.com | https://commandfoundrysupport.github.io/console-commander-starfield/

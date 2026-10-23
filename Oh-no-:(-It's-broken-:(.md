# Troubleshooting and limits

Use one small asset to isolate a problem before retrying a large batch. Check
the first specific error: later missing models or textures can follow from the
same mount, mapping, or decompression failure.

## Setup and asset lists

| Symptom | Checks |
| --- | --- |
| No Talisman menu | Confirm the add-on is enabled and the installable ZIP was used. Check for a registration error and conflicting old FF7R add-ons. |
| A dedicated game's menu items are disabled | Fill in that game's install folder in preferences. |
| Missing bridge executable or DLL error | Check that the full packaged `addon/bridge` contents were installed together. Source-only copies and partial updates can omit dependencies. |
| Bridge asks to install or update .NET | The current bridge requires the .NET 10 x64 runtime. Check that the matching runtime is installed; the SDK is not required. |
| Oodle/decompression error | Verify the shared Oodle setting points to a compatible real `oo2core_*.dll`, rather than a bundled wrapper DLL. |
| Empty asset list | Check the selected folder, profile/version, mappings, key, search terms, and asset type. Clear the filter and refresh where available. |
| `Zero readable packages. The usmap file might be missing or invalid.` | Files were found but none could be read. Check mappings first, then profile/version, encryption, and decompression errors. This message alone does not prove which setting is wrong. |
| A generic profile test succeeds but an asset fails | The test found one readable skeletal mesh. Other assets can use unsupported formats or shader/animation features. |

A `.usmap` that parses is not necessarily compatible with the game's current
build. For games using unversioned properties, use mappings matching that build.
After changing a generic profile, rerun its test and reopen/refresh the importer.

## Geometry, rigs, and animation

| Symptom | Checks |
| --- | --- |
| Imported object seems absent | Find it in the Outliner, check visibility, and frame it. Maps and actors can be far from the origin. |
| Scale or facing differs between imports | Compare Scale and Face Forward settings; keep related imports consistent. |
| Bone tails or local axes look different | Check Keep original UE axis ordering. Display orientation can change while bone heads and geometry remain aligned. |
| A mesh binds incorrectly to an existing rig | Use a matching source skeleton and compatible construction settings. Binding is not retargeting. |
| No compatible animations appear | Select the package-imported armature, use the matching game/profile, clear restrictive filters, and verify its source Skeleton metadata. |
| An imported clip is not playing | Check the active Action, Action Editor/NLA state, start frame, and scene playback range. Batch clips are separate Actions. |
| KDI stops working after reopening a file | Keep Talisman enabled so its custom driver functions are restored. |
| IK or mouth generation is skipped | Read the warning: required bones may be absent or arranged differently. Mouth generation also requires single-user armature data. |
| Nanite result has low detail | Auto may have fallen back. Read the console or `ue_nanite_fallback_reason`; review the triangle limit and decoder compatibility. |

## Materials, maps, and cutscenes

| Symptom | Checks |
| --- | --- |
| Generic material has texture nodes but no shading | Configure the profile's PBR Slot Mapping or connect the retained textures manually. |
| Texture node has no image | Check its source reference and preceding texture/decompression errors. Some texture types cannot be decoded. |
| Roughness, metalness, or opacity looks wrong | Check the parameter name, mapping priority, and per-entry R/G/B/A channel. |
| Lower texture settings do not reduce memory | Existing high-resolution images are retained. Compare using a fresh file. |
| Map is incomplete | Try streaming recursion, inspect warnings, and distinguish unsupported/runtime components from missing sublevels. |
| Map import is too large | Reduce the batch, disable recursion, lower texture quality, use a lower MEC LoD, or limit native Nanite detail. |
| Lights differ from the game | Review light exposure, attenuation, shadows, emitter dimensions, and Blender rendering settings. Unreal photometry and effects are not reproduced exactly. |
| Cutscene has missing actors or tracks | For generic LevelSequences, read the Text Editor report and inspect binding overrides/Load Missing Bound Actors. Unsupported tracks are reported. |
| Existing actor did not receive a generic cutscene track | It may already have animation. Check the report and Replace Existing Animation setting. |

## Finding diagnostic information

On Windows, **Window > Toggle System Console** exposes detailed Blender output.
Blender's **Info** editor also shows operator reports. Generic sequence imports
write a Text Editor datablock named **UE Sequence Report | collection name**;
the collection's `ue_import_report` custom property identifies it.

Source paths and other custom properties on imported objects, meshes, images,
and collections help identify the exact asset involved. For a material issue,
capture the Shader Editor as well as the rendered symptom.

## Information to include in a bug report

- Talisman version and Blender version.
- Game, relevant game build, and dedicated importer or generic profile/version.
- Exact virtual package path and asset type; include the master sequence path for a cinematic issue.
- Import settings that affect the issue— include a screenshot if possible.
- Full relevant error/report text and the smallest repeatable steps. Window->System Console can provide additional useful information
- Whether the same setup can read other, similar assets.

Replace private install paths or keys before sharing logs. Describe the mapping file/build and key status without including secrets or game packages.

## Boundaries to keep in mind

Generic import depends on the bundled CUE4Parse decoder and correct profile.
Custom cooked layouts can remain unreadable. Importers reconstruct supported authored data; they do not run gameplay, Blueprint scripts, physics solvers, or arbitrary procedural animation. Materials, effects, audio, and unsupported sequence tracks can require manual work. Consult the relevant guide for the specific route rather than assuming every importer has identical capabilities.

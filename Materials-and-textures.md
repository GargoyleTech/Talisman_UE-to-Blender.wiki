Material results depend on the importer and the source shader. Unreal Engine materials are cooked as shader code that cannot be reversed universally into Blender material nodes. Guesses have to be made, and every game is going to have its textures structured differently. Use Blender's Shader Editor to inspect the retained parameters and textures.

## Dedicated game materials

| Route | Material approach |
| --- | --- |
| Rebirth package meshes and package-backed map StaticMeshes | Reconstructs supported RMI_Surface variants, assigns available texture parameters, and represents color/vector parameters with RGB constants. Other shader families can need manual work. |
| Rebirth Massive Environment | Uses its separate MEC material path and supported texture references. |
| Remake | Builds a basic Principled material from supported Color, Metallic/Roughness/Variant, Normal, emissive, and occlusion parameters. Texture decoding is best-effort. |
| Crisis Core Reunion | Uses a title-specific Principled reconstruction for common character/environment parameters, including supported base/detail normals and packed channels. |
| Kingdom Hearts III / 0.2 | Uses its title-specific material adapter; inspect unsupported shader behavior manually. |

Remake's combined Metallic/Roughness/Variant texture uses red for Metallic and
green for Roughness; the Variant component is not yet adequately implemented, as it's a wildcard slot that means different things for different shader types. Crisis Core's supported RMA textures use red for roughness, green for metallic,
and blue for occlusion. These conventions are title-specific.

## Generic materials and PBR mappings

Generic imports preserve discovered texture parameters as labelled Image
Texture nodes, including references found through parent/material-function
packages. Without applicable PBR mappings, the material can have an unconnected
Material Output and unlinked texture nodes. Missing or unsupported images
remain labelled empty nodes for later inspection.

To connect common textures automatically:

1. Open **Edit Generic Unreal CUE4Parse Profiles** in Talisman's preferences.
2. Select the profile and find **PBR Slot Mapping**.
3. Add parameter-name matches for Albedo, Normal, Metalness, Roughness, and Alpha
   as needed. Inspect an imported material to learn its actual parameter names.
4. Order alternatives with the arrows. The first configured matching entry wins.
5. Choose an **R/G/B/A** channel for each Metalness, Roughness, or Alpha entry.
6. Import a small example and inspect the resulting **Profile PBR** graph.

Matches ignore case. `*` matches zero or more characters, and the pattern must
match the whole parameter name. Other characters are literal. For example,
`BaseColor*` matches names beginning with BaseColor and `*Normal*` matches names
containing Normal. If one pattern matches several discovered parameters,
material inventory order decides which is used.

The following is an example for a material known to use an ORM texture, not a
universal Unreal mapping:

| Blender slot | Example parameter | Source |
| --- | --- | --- |
| Albedo | `BaseColor*` | RGB color |
| Normal | `Normal*` | Normal Map node |
| Metalness | `ORM*` | B |
| Roughness | `ORM*` | G |
| Alpha | `Opacity*` | R, if opacity is stored there |

Profile mappings make a basic Principled material. They do not reconstruct
layered landscape blends, virtual textures, or arbitrary game shaders.
The generic Normal slot does not automatically apply a DirectX green-channel
inversion; check the source convention if relief appears inverted.

## Texture storage and quality

Supported package textures are packed into Blender image datablocks, avoiding
a separate extracted texture library. Compressed BC/DXT payloads can stay DDS;
ordinary decoded images can use PNG or HDR. Loose texture imports instead
resolve files using their configured texture root.

Map import dialogs provide **Texture Memory** controls:

- **Max Texture Resolution** limits the longest edge of new textures. `0`
  permits the original readable resolution.
- **Texture Mip Offset** selects smaller stored mip levels: `-1` generally
  halves each dimension, `-2` quarters it, and so on.

Both controls apply; the smaller result wins. Selection uses available mip
dimensions. If no stored mip meets the cap, the loader can resize the smallest
available image.

Existing higher-resolution images are retained. A later higher-quality import
can upgrade shared images in place; a lower-quality import does not downgrade
them. To measure a smaller texture setting, begin in a fresh Blender file rather
than relying on reimport to reduce existing images.

## Checking a material

Use Material Preview or Rendered view, then inspect the active material's nodes.
Check whether a shader is connected to Material Output, whether image nodes
contain images, whether packed-map channels match the game's convention, and
whether transparency is connected and enabled appropriately.

A labelled empty texture node can mean an unresolved reference or an unsupported
texture payload. A complete texture inventory can still need a custom shader.
Preserving the source data makes those manual corrections easier.
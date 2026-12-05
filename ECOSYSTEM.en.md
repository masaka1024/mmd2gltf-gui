# The mmd2gltf ecosystem at a glance

[日本語](ECOSYSTEM.md)

This page shows how the mmd2gltf repositories fit together. The table at the top of each README is a quick
guide; this page is the canonical place for the data flow, how the physics engine is ported, which schema
version each repository supports, and how each port is checked.

## Data flow

```mermaid
flowchart LR
  src["PMX / VMD"] -->|convert| gui["mmd2gltf-gui<br/>Python, GUI / CLI"]
  src -->|convert + physics bake| cs["mmd2gltf-cs<br/>C#"]
  gui --> glb[".glb + extras.mmd"]
  cs --> glb
  glb --> unity["Unity<br/>mmd2gltf-unity-physics-importer"]
  glb --> ue5["UE5<br/>mmd2gltf-ue5-physics-importer"]
  glb --> blender["Blender<br/>mmd2gltf-blender-physics-importer"]
  glb --> facet["FacetGL<br/>viewer"]
```

You convert once. MMD-specific data that glTF cannot express (rigid bodies, joints, toon, sphere and so on)
is kept under `extras.mmd` as the original values, and each importer reads it to rebuild the model.
The canonical `extras.mmd` specification is [extrasMmd_schema.en.md](mmd2gltf/extrasMmd_schema.en.md).

## Physics engine lineage

```mermaid
flowchart TD
  core["mmd2gltf-cs-physics<br/>C# · Bullet 2.75-compatible · canonical"]
  core -->|submodule| cs["mmd2gltf-cs<br/>used for baking"]
  core -->|source copy| unity["Unity<br/>Assets/MMD_Scripts/MmdPhysics"]
  core -->|ported to C++| ue5["UE5<br/>MmdPhysicsCore"]
  ue5 -->|bundled unmodified| blender["Blender<br/>native/vendor/MmdPhysicsCore"]
  core -->|ported to TypeScript| facet["FacetGL<br/>src/physics/engine"]
```

To change the engine, change mmd2gltf-cs-physics first, then carry the change downstream.

| Downstream | Form | How it is checked |
|---|---|---|
| mmd2gltf-cs | submodule | Update the submodule reference |
| Unity | source copy | SyncGuard (compares the code with comments and whitespace removed). Runs daily in cs-physics CI, and in Unity CI when the copy changes |
| UE5 | C++ port | Automated test: every rigid body matches the C# engine bit for bit after 300 frames (needs a model, so it runs locally) |
| Blender | UE5 core, bundled unmodified | `sync_check.py` compares it with UE5. When the core changes, UE5 CI builds and tests the Blender side on Windows / macOS |
| FacetGL | TypeScript port | `npm run parity` compares bit for bit with the C# engine (needs a model, so it runs locally) |

Blender's in-house engine is available only on Windows x64 and macOS arm64. Elsewhere Blender falls back
to its built-in Bullet mode, whose motion is close but not identical.

## Repositories

| Repository | Role | `extras.mmd` version | Physics |
|---|---|---|---|
| [mmd2gltf-gui](https://github.com/masaka1024/mmd2gltf-gui) | Converter (Python, Windows EXE available). Holds the canonical spec | writes V1.3.0 | simple bake (experimental) |
| [mmd2gltf-cs](https://github.com/masaka1024/mmd2gltf-cs) | Converter (C#) | writes [V1.3.0](https://github.com/masaka1024/mmd2gltf-gui/blob/V1.3.0/mmd2gltf/extrasMmd_schema.md) | bakes with cs-physics |
| [mmd2gltf-unity-physics-importer](https://github.com/masaka1024/mmd2gltf-unity-physics-importer) | Import into Unity | reads [V1.2.0](https://github.com/masaka1024/mmd2gltf-gui/blob/V1.2.0/mmd2gltf/extrasMmd_schema.md) (V1.3.0 output also loads) | copy of cs-physics |
| [mmd2gltf-ue5-physics-importer](https://github.com/masaka1024/mmd2gltf-ue5-physics-importer) | Import into UE5 | reads [V1.3.0](https://github.com/masaka1024/mmd2gltf-gui/blob/V1.3.0/mmd2gltf/extrasMmd_schema.md) | C++ port |
| [mmd2gltf-blender-physics-importer](https://github.com/masaka1024/mmd2gltf-blender-physics-importer) | Import into Blender | reads [V1.2.0](https://github.com/masaka1024/mmd2gltf-gui/blob/V1.2.0/mmd2gltf/extrasMmd_schema.md) (V1.3.0 output also loads) | bundles the UE5 C++ core / Blender's built-in Bullet |
| [FacetGL](https://github.com/masaka1024/facetgl) | Viewer (web version available) | reads [V1.3.0](https://github.com/masaka1024/mmd2gltf-gui/blob/V1.3.0/mmd2gltf/extrasMmd_schema.md) | TypeScript port (experimental) |
| [mmd2gltf-cs-physics](https://github.com/masaka1024/mmd2gltf-cs-physics) | The physics engine itself (not used directly) | — | canonical |

Schema versions are the release tags of mmd2gltf-gui. Changes per version are listed under
"Spec versions" in [extrasMmd_schema.en.md](mmd2gltf/extrasMmd_schema.en.md).

When you change this page, also check that the table at the top of each README still agrees with it.

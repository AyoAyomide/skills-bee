---
name: unity-fbx-animation-cleanup
description: Use when cleaning up FBX animation imports in Unity — removing T-Pose clips, baking root motion into pose, or configuring humanoid animation import settings via script
---

# Unity FBX Animation Cleanup

## Overview

Batch-clean FBX animation import settings in Unity: remove unwanted clips (T-Pose), bake root motion into pose, and configure humanoid animation overrides programmatically via `execute_code` or C# editor scripts.

## When to Use

- FBX files contain T-Pose or reference poses that need removal
- Root motion needs to be baked into the animation pose
- Animator Controller states reference clips with wrong import settings
- Batch-processing multiple FBX files with the same settings

## Key Concepts

### Two Different Clip Getters

| Getter | Returns | Use For |
|--------|---------|---------|
| `importer.defaultClipAnimations` | Auto-detected clips from FBX source | Reading what Unity found |
| `importer.clipAnimations` | Your override clips | Reading/writing persisted settings |

**Critical:** `defaultClipAnimations` returns source data. Setting `importer.clipAnimations` creates overrides. After `SaveAndReimport()`, only `clipAnimations` reflects your changes.

### Bake Into Pose Properties

Unity's "Bake Into Pose" inspector settings map to these `ModelImporterClipAnimation` properties:

| Inspector Setting | Property | Effect |
|-------------------|----------|--------|
| Bake Into Pose (Rotation) | `lockRootRotation` | Bakes root rotation into animation |
| Bake Into Pose (Y) | `lockRootHeightY` | Bakes root Y position into animation |
| Bake Into Pose (XZ) | `lockRootPositionXZ` | Bakes root XZ position into animation |

**Do NOT confuse with:**
- `keepOriginalOrientation` — different setting (controls orientation preservation)
- `keepOriginalPositionY` — different setting (controls Y position preservation)
- `keepOriginalPositionXZ` — different setting (controls XZ position preservation)

### Animation Frame Rate (Mobile Optimization)

Default FBX animations import at 60fps — overkill for mobile. Lowering to 30fps halves keyframe count with negligible visual impact.

**Frame rate lives on the AnimationClip, not the ModelImporter:**

```csharp
var subAssets = AssetDatabase.LoadAllAssetsAtPath(fbxPath);
var clips = subAssets.OfType<AnimationClip>()
    .Where(c => !c.name.StartsWith("__preview__") && c.name != "0_T-Pose")
    .ToArray();

foreach (var clip in clips)
{
    clip.frameRate = 30f;
    EditorUtility.SetDirty(clip);
}
AssetDatabase.SaveAssets();
```

**Key points:**
- `clip.frameRate` is writable and persists after `SaveAndReimport()`
- Filter out `__preview__` clips and T-Pose clips
- This is separate from `ModelImporter.clipAnimations` — it modifies the imported clip asset directly
- 30fps is standard for mobile; 60fps only needed for high-fidelity cinematics

## Core Pattern

### Reading Clip Settings

```csharp
var path = "Assets/Path/To/File.fbx";
var importer = AssetImporter.GetAtPath(path) as ModelImporter;

// Read overrides (what's actually applied)
var clips = importer.clipAnimations;
foreach (var clip in clips)
{
    Debug.Log($"{clip.name}: lockRootRotation={clip.lockRootRotation}");
}

// Read auto-detected source (what Unity found in FBX)
var defaults = importer.defaultClipAnimations;
```

### Removing Unwanted Clips and Setting Bake Settings

```csharp
var path = "Assets/Path/To/File.fbx";
var importer = AssetImporter.GetAtPath(path) as ModelImporter;

// Get auto-detected clips, filter out T-Pose
var defaults = importer.defaultClipAnimations;
var animClips = defaults.Where(c => c.name != "0_T-Pose").ToArray();

// Apply bake-into-pose settings
foreach (var clip in animClips)
{
    clip.lockRootRotation = true;
    clip.lockRootHeightY = true;
    clip.lockRootPositionXZ = true;
}

// Persist as overrides
importer.clipAnimations = animClips;
importer.SaveAndReimport();
```

### Batch Processing Multiple Files

```csharp
var basePath = "Assets/Path/To/Animations/";
var files = new[] { "Anim1.fbx", "Anim2.fbx", "Anim3.fbx" };

foreach (var file in files)
{
    var path = basePath + file;
    var importer = AssetImporter.GetAtPath(path) as ModelImporter;

    var defaults = importer.defaultClipAnimations;
    var animClips = defaults.Where(c => c.name != "0_T-Pose").ToArray();

    foreach (var clip in animClips)
    {
        clip.lockRootRotation = true;
        clip.lockRootHeightY = true;
        clip.lockRootPositionXZ = true;
    }

    importer.clipAnimations = animClips;
    importer.SaveAndReimport();
}
```

### Using SerializedObject (Alternative)

For modifying existing overrides without re-reading defaults:

```csharp
var serialized = new SerializedObject(importer);
var clipsProp = serialized.FindProperty("m_ClipAnimations");

for (int i = 0; i < clipsProp.arraySize; i++)
{
    var clip = clipsProp.GetArrayElementAtIndex(i);
    clip.FindPropertyRelative("lockRootRotation").boolValue = true;
    clip.FindPropertyRelative("lockRootHeightY").boolValue = true;
    clip.FindPropertyRelative("lockRootPositionXZ").boolValue = true;
}

serialized.ApplyModifiedProperties();
importer.SaveAndReimport();
```

## Common Mistakes

### Wrong Property Names

| Mistake | Correct |
|---------|---------|
| `keepOriginalPositionY` for bake | `lockRootHeightY` |
| `keepOriginalPositionXZ` for bake | `lockRootPositionXZ` |
| `keepOriginalOrientation` for bake | `lockRootRotation` |

### Reading Wrong Getter After Save

```csharp
importer.clipAnimations = animClips;
importer.SaveAndReimport();

// WRONG - returns stale source data
var check = importer.defaultClipAnimations;

// CORRECT - returns your overrides
var check = importer.clipAnimations;
```

### NullReferenceException in Loop

`SaveAndReimport()` can trigger a domain reload. Don't reuse the importer reference after calling it in a loop. Process each file completely before moving to the next, or re-fetch the importer:

```csharp
// WRONG - may fail after SaveAndReimport
foreach (var file in files)
{
    var importer = AssetImporter.GetAtPath(path) as ModelImporter;
    // ... modify ...
    importer.SaveAndReimport();
    // importer may be stale here
}

// CORRECT - re-fetch after each save
foreach (var file in files)
{
    var importer = AssetImporter.GetAtPath(path) as ModelImporter;
    // ... modify ...
    importer.SaveAndReimport();
    importer = AssetImporter.GetAtPath(path) as ModelImporter; // re-fetch
}
```

### Trying to Read SerializedObject After Domain Reload

After `SaveAndReimport()`, `SerializedObject` references may be invalid. Use `importer.clipAnimations` instead for verification.

## Quick Reference

| Task | Code |
|------|------|
| Get override clips | `importer.clipAnimations` |
| Get source clips | `importer.defaultClipAnimations` |
| Remove clip by name | `defaults.Where(c => c.name != "T-Pose").ToArray()` |
| Bake rotation | `clip.lockRootRotation = true` |
| Bake Y position | `clip.lockRootHeightY = true` |
| Bake XZ position | `clip.lockRootPositionXZ = true` |
| Set frame rate (mobile) | `clip.frameRate = 30f; EditorUtility.SetDirty(clip);` |
| Save changes | `importer.clipAnimations = clips; importer.SaveAndReimport();` |
| Verify overrides | `importer.clipAnimations` (NOT `defaultClipAnimations`) |

## Complete Cleanup Workflow

1. Read `importer.defaultClipAnimations` to see what Unity detected
2. Filter out unwanted clips (T-Pose, reference poses)
3. Set `lockRoot*` properties on remaining clips
4. Assign to `importer.clipAnimations`
5. Call `importer.SaveAndReimport()`
6. Verify with `importer.clipAnimations` (re-fetch importer if needed)
7. Lower frame rate: load `AnimationClip` assets, set `clip.frameRate = 30f`, `EditorUtility.SetDirty(clip)`, `AssetDatabase.SaveAssets()`

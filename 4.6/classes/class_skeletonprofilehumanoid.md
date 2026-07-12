::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#skeletonprofilehumanoid .section}
[]{#class-skeletonprofilehumanoid}

# SkeletonProfileHumanoid

**Inherits:** :ref:\`SkeletonProfile\<class_SkeletonProfile\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A humanoid :ref:\`SkeletonProfile\<class_SkeletonProfile\>\` preset.

::: {#description .classref-introduction-group .section}
## Description

A :ref:\`SkeletonProfile\<class_SkeletonProfile\>\` as a preset that is
optimized for the human form. This exists for standardization, so all
parameters are read-only.

A humanoid skeleton profile contains 56 bones divided into 4 groups:
`"Body"`{.docutils .literal}, `"Face"`{.docutils .literal},
`"LeftHand"`{.docutils .literal}, and `"RightHand"`{.docutils .literal}.
It is structured as follows:

``` {.code .text .literal-block}

Root
└─ Hips
    ├─ LeftUpperLeg
    │  └─ LeftLowerLeg
    │     └─ LeftFoot
    │        └─ LeftToes
    ├─ RightUpperLeg
    │  └─ RightLowerLeg
    │     └─ RightFoot
    │        └─ RightToes
    └─ Spine
        └─ Chest
            └─ UpperChest
                ├─ Neck
                │   └─ Head
                │       ├─ Jaw
                │       ├─ LeftEye
                │       └─ RightEye
                ├─ LeftShoulder
                │  └─ LeftUpperArm
                │     └─ LeftLowerArm
                │        └─ LeftHand
                │           ├─ LeftThumbMetacarpal
                │           │  └─ LeftThumbProximal
                │           │    └─ LeftThumbDistal
                │           ├─ LeftIndexProximal
                │           │  └─ LeftIndexIntermediate
                │           │    └─ LeftIndexDistal
                │           ├─ LeftMiddleProximal
                │           │  └─ LeftMiddleIntermediate
                │           │    └─ LeftMiddleDistal
                │           ├─ LeftRingProximal
                │           │  └─ LeftRingIntermediate
                │           │    └─ LeftRingDistal
                │           └─ LeftLittleProximal
                │              └─ LeftLittleIntermediate
                │                └─ LeftLittleDistal
                └─ RightShoulder
                   └─ RightUpperArm
                      └─ RightLowerArm
                         └─ RightHand
                            ├─ RightThumbMetacarpal
                            │  └─ RightThumbProximal
                            │     └─ RightThumbDistal
                            ├─ RightIndexProximal
                            │  └─ RightIndexIntermediate
                            │     └─ RightIndexDistal
                            ├─ RightMiddleProximal
                            │  └─ RightMiddleIntermediate
                            │     └─ RightMiddleDistal
                            ├─ RightRingProximal
                            │  └─ RightRingIntermediate
                            │     └─ RightRingDistal
                            └─ RightLittleProximal
                               └─ RightLittleIntermediate
                                 └─ RightLittleDistal
```
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Retargeting 3D Skeletons
  \<../tutorials/assets_pipeline/retargeting_3d_skeletons\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------- ----------------- ----------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                 bone_size         `56`{.docutils .literal} (overrides :ref:\`SkeletonProfile\<class_SkeletonProfile_property_bone_size\>\`)
  :ref:\`int\<class_int\>\`                 group_size        `4`{.docutils .literal} (overrides :ref:\`SkeletonProfile\<class_SkeletonProfile_property_group_size\>\`)
  :ref:\`StringName\<class_StringName\>\`   root_bone         `&"Root"`{.docutils .literal} (overrides :ref:\`SkeletonProfile\<class_SkeletonProfile_property_root_bone\>\`)
  :ref:\`StringName\<class_StringName\>\`   scale_base_bone   `&"Hips"`{.docutils .literal} (overrides :ref:\`SkeletonProfile\<class_SkeletonProfile_property_scale_base_bone\>\`)
  ----------------------------------------- ----------------- ----------------------------------------------------------------------------------------------------------------------
:::
::::::
:::::::

::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#xrfacetracker .section}
[]{#class-xrfacetracker}

# XRFaceTracker

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`XRTracker\<class_XRTracker\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A tracked face.

::: {#description .classref-introduction-group .section}
## Description

An instance of this object represents a tracked face and its
corresponding blend shapes. The blend shapes come from the [Unified
Expressions](https://docs.vrcft.io/docs/tutorial-avatars/tutorial-avatars-extras/unified-blendshapes){.reference
.external} standard, and contain extended details and visuals for each
blend shape. Additionally the [Tracking Standard
Comparison](https://docs.vrcft.io/docs/tutorial-avatars/tutorial-avatars-extras/compatibility/overview){.reference
.external} page documents the relationship between Unified Expressions
and other standards.

As face trackers are turned on they are registered with the
:ref:\`XRServer\<class_XRServer\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- -------------------------------------------------------------------- ------------------------------------------------------------------------------------------
  :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`   :ref:\`blend_shapes\<class_XRFaceTracker_property_blend_shapes\>\`   `PackedFloat32Array()`{.docutils .literal}
  :ref:\`TrackerType\<enum_XRServer_TrackerType\>\`         type                                                                 `64`{.docutils .literal} (overrides :ref:\`XRTracker\<class_XRTracker_property_type\>\`)
  --------------------------------------------------------- -------------------------------------------------------------------- ------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`get_blend_shape\<class_XRFaceTracker_method_get_blend_shape\>\`(blend_shape: :ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`) \|const\|
  \|void\|                        :ref:\`set_blend_shape\<class_XRFaceTracker_method_set_blend_shape\>\`(blend_shape: :ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`, weight: :ref:\`float\<class_float\>\`)
  ------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **BlendShapeEntry**:
:ref:\`🔗\<enum_XRFaceTracker_BlendShapeEntry\>\`

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_LOOK_OUT_RIGHT** = `0`{.docutils .literal}

Right eye looks outwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_LOOK_IN_RIGHT** = `1`{.docutils .literal}

Right eye looks inwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_LOOK_UP_RIGHT** = `2`{.docutils .literal}

Right eye looks upwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_LOOK_DOWN_RIGHT** = `3`{.docutils .literal}

Right eye looks downwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_LOOK_OUT_LEFT** = `4`{.docutils .literal}

Left eye looks outwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_LOOK_IN_LEFT** = `5`{.docutils .literal}

Left eye looks inwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_LOOK_UP_LEFT** = `6`{.docutils .literal}

Left eye looks upwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_LOOK_DOWN_LEFT** = `7`{.docutils .literal}

Left eye looks downwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_CLOSED_RIGHT** = `8`{.docutils .literal}

Closes the right eyelid.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_CLOSED_LEFT** = `9`{.docutils .literal}

Closes the left eyelid.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_SQUINT_RIGHT** = `10`{.docutils .literal}

Squeezes the right eye socket muscles.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_SQUINT_LEFT** = `11`{.docutils .literal}

Squeezes the left eye socket muscles.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_WIDE_RIGHT** = `12`{.docutils .literal}

Right eyelid widens beyond relaxed.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_WIDE_LEFT** = `13`{.docutils .literal}

Left eyelid widens beyond relaxed.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_DILATION_RIGHT** = `14`{.docutils .literal}

Dilates the right eye pupil.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_DILATION_LEFT** = `15`{.docutils .literal}

Dilates the left eye pupil.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_CONSTRICT_RIGHT** = `16`{.docutils .literal}

Constricts the right eye pupil.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_CONSTRICT_LEFT** = `17`{.docutils .literal}

Constricts the left eye pupil.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_PINCH_RIGHT** = `18`{.docutils .literal}

Right eyebrow pinches in.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_PINCH_LEFT** = `19`{.docutils .literal}

Left eyebrow pinches in.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_LOWERER_RIGHT** = `20`{.docutils .literal}

Outer right eyebrow pulls down.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_LOWERER_LEFT** = `21`{.docutils .literal}

Outer left eyebrow pulls down.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_INNER_UP_RIGHT** = `22`{.docutils .literal}

Inner right eyebrow pulls up.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_INNER_UP_LEFT** = `23`{.docutils .literal}

Inner left eyebrow pulls up.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_OUTER_UP_RIGHT** = `24`{.docutils .literal}

Outer right eyebrow pulls up.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_OUTER_UP_LEFT** = `25`{.docutils .literal}

Outer left eyebrow pulls up.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_NOSE_SNEER_RIGHT** = `26`{.docutils .literal}

Right side face sneers.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_NOSE_SNEER_LEFT** = `27`{.docutils .literal}

Left side face sneers.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_NASAL_DILATION_RIGHT** = `28`{.docutils .literal}

Right side nose canal dilates.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_NASAL_DILATION_LEFT** = `29`{.docutils .literal}

Left side nose canal dilates.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_NASAL_CONSTRICT_RIGHT** = `30`{.docutils .literal}

Right side nose canal constricts.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_NASAL_CONSTRICT_LEFT** = `31`{.docutils .literal}

Left side nose canal constricts.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_CHEEK_SQUINT_RIGHT** = `32`{.docutils .literal}

Raises the right side cheek.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_CHEEK_SQUINT_LEFT** = `33`{.docutils .literal}

Raises the left side cheek.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_CHEEK_PUFF_RIGHT** = `34`{.docutils .literal}

Puffs the right side cheek.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_CHEEK_PUFF_LEFT** = `35`{.docutils .literal}

Puffs the left side cheek.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_CHEEK_SUCK_RIGHT** = `36`{.docutils .literal}

Sucks in the right side cheek.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_CHEEK_SUCK_LEFT** = `37`{.docutils .literal}

Sucks in the left side cheek.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_JAW_OPEN** = `38`{.docutils .literal}

Opens jawbone.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_CLOSED** = `39`{.docutils .literal}

Closes the mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_JAW_RIGHT** = `40`{.docutils .literal}

Pushes jawbone right.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_JAW_LEFT** = `41`{.docutils .literal}

Pushes jawbone left.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_JAW_FORWARD** = `42`{.docutils .literal}

Pushes jawbone forward.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_JAW_BACKWARD** = `43`{.docutils .literal}

Pushes jawbone backward.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_JAW_CLENCH** = `44`{.docutils .literal}

Flexes jaw muscles.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_JAW_MANDIBLE_RAISE** = `45`{.docutils .literal}

Raises the jawbone.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_SUCK_UPPER_RIGHT** = `46`{.docutils .literal}

Upper right lip part tucks in the mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_SUCK_UPPER_LEFT** = `47`{.docutils .literal}

Upper left lip part tucks in the mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_SUCK_LOWER_RIGHT** = `48`{.docutils .literal}

Lower right lip part tucks in the mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_SUCK_LOWER_LEFT** = `49`{.docutils .literal}

Lower left lip part tucks in the mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_SUCK_CORNER_RIGHT** = `50`{.docutils .literal}

Right lip corner folds into the mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_SUCK_CORNER_LEFT** = `51`{.docutils .literal}

Left lip corner folds into the mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_FUNNEL_UPPER_RIGHT** = `52`{.docutils .literal}

Upper right lip part pushes into a funnel.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_FUNNEL_UPPER_LEFT** = `53`{.docutils .literal}

Upper left lip part pushes into a funnel.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_FUNNEL_LOWER_RIGHT** = `54`{.docutils .literal}

Lower right lip part pushes into a funnel.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_FUNNEL_LOWER_LEFT** = `55`{.docutils .literal}

Lower left lip part pushes into a funnel.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_PUCKER_UPPER_RIGHT** = `56`{.docutils .literal}

Upper right lip part pushes outwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_PUCKER_UPPER_LEFT** = `57`{.docutils .literal}

Upper left lip part pushes outwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_PUCKER_LOWER_RIGHT** = `58`{.docutils .literal}

Lower right lip part pushes outwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_PUCKER_LOWER_LEFT** = `59`{.docutils .literal}

Lower left lip part pushes outwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_UPPER_UP_RIGHT** = `60`{.docutils .literal}

Upper right part of the lip pulls up.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_UPPER_UP_LEFT** = `61`{.docutils .literal}

Upper left part of the lip pulls up.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_LOWER_DOWN_RIGHT** = `62`{.docutils .literal}

Lower right part of the lip pulls up.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_LOWER_DOWN_LEFT** = `63`{.docutils .literal}

Lower left part of the lip pulls up.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_UPPER_DEEPEN_RIGHT** = `64`{.docutils .literal}

Upper right lip part pushes in the cheek.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_UPPER_DEEPEN_LEFT** = `65`{.docutils .literal}

Upper left lip part pushes in the cheek.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_UPPER_RIGHT** = `66`{.docutils .literal}

Moves upper lip right.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_UPPER_LEFT** = `67`{.docutils .literal}

Moves upper lip left.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_LOWER_RIGHT** = `68`{.docutils .literal}

Moves lower lip right.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_LOWER_LEFT** = `69`{.docutils .literal}

Moves lower lip left.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_CORNER_PULL_RIGHT** = `70`{.docutils .literal}

Right lip corner pulls diagonally up and out.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_CORNER_PULL_LEFT** = `71`{.docutils .literal}

Left lip corner pulls diagonally up and out.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_CORNER_SLANT_RIGHT** = `72`{.docutils .literal}

Right corner lip slants up.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_CORNER_SLANT_LEFT** = `73`{.docutils .literal}

Left corner lip slants up.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_FROWN_RIGHT** = `74`{.docutils .literal}

Right corner lip pulls down.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_FROWN_LEFT** = `75`{.docutils .literal}

Left corner lip pulls down.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_STRETCH_RIGHT** = `76`{.docutils .literal}

Mouth corner lip pulls out and down.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_STRETCH_LEFT** = `77`{.docutils .literal}

Mouth corner lip pulls out and down.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_DIMPLE_RIGHT** = `78`{.docutils .literal}

Right lip corner is pushed backwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_DIMPLE_LEFT** = `79`{.docutils .literal}

Left lip corner is pushed backwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_RAISER_UPPER** = `80`{.docutils .literal}

Raises and slightly pushes out the upper mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_RAISER_LOWER** = `81`{.docutils .literal}

Raises and slightly pushes out the lower mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_PRESS_RIGHT** = `82`{.docutils .literal}

Right side lips press and flatten together vertically.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_PRESS_LEFT** = `83`{.docutils .literal}

Left side lips press and flatten together vertically.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_TIGHTENER_RIGHT** = `84`{.docutils .literal}

Right side lips squeeze together horizontally.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_TIGHTENER_LEFT** = `85`{.docutils .literal}

Left side lips squeeze together horizontally.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_OUT** = `86`{.docutils .literal}

Tongue visibly sticks out of the mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_UP** = `87`{.docutils .literal}

Tongue points upwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_DOWN** = `88`{.docutils .literal}

Tongue points downwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_RIGHT** = `89`{.docutils .literal}

Tongue points right.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_LEFT** = `90`{.docutils .literal}

Tongue points left.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_ROLL** = `91`{.docutils .literal}

Sides of the tongue funnel, creating a roll.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_BLEND_DOWN** = `92`{.docutils .literal}

Tongue arches up then down inside the mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_CURL_UP** = `93`{.docutils .literal}

Tongue arches down then up inside the mouth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_SQUISH** = `94`{.docutils .literal}

Tongue squishes together and thickens.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_FLAT** = `95`{.docutils .literal}

Tongue flattens and thins out.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_TWIST_RIGHT** = `96`{.docutils .literal}

Tongue tip rotates clockwise, with the rest following gradually.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_TONGUE_TWIST_LEFT** = `97`{.docutils .literal}

Tongue tip rotates counter-clockwise, with the rest following gradually.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_SOFT_PALATE_CLOSE** = `98`{.docutils .literal}

Inner mouth throat closes.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_THROAT_SWALLOW** = `99`{.docutils .literal}

The Adam\'s apple visibly swallows.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_NECK_FLEX_RIGHT** = `100`{.docutils .literal}

Right side neck visibly flexes.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_NECK_FLEX_LEFT** = `101`{.docutils .literal}

Left side neck visibly flexes.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_CLOSED** = `102`{.docutils .literal}

Closes both eye lids.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_WIDE** = `103`{.docutils .literal}

Widens both eye lids.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_SQUINT** = `104`{.docutils .literal}

Squints both eye lids.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_DILATION** = `105`{.docutils .literal}

Dilates both pupils.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_EYE_CONSTRICT** = `106`{.docutils .literal}

Constricts both pupils.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_DOWN_RIGHT** = `107`{.docutils .literal}

Pulls the right eyebrow down and in.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_DOWN_LEFT** = `108`{.docutils .literal}

Pulls the left eyebrow down and in.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_DOWN** = `109`{.docutils .literal}

Pulls both eyebrows down and in.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_UP_RIGHT** = `110`{.docutils .literal}

Right brow appears worried.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_UP_LEFT** = `111`{.docutils .literal}

Left brow appears worried.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_BROW_UP** = `112`{.docutils .literal}

Both brows appear worried.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_NOSE_SNEER** = `113`{.docutils .literal}

Entire face sneers.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_NASAL_DILATION** = `114`{.docutils .literal}

Both nose canals dilate.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_NASAL_CONSTRICT** = `115`{.docutils .literal}

Both nose canals constrict.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_CHEEK_PUFF** = `116`{.docutils .literal}

Puffs both cheeks.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_CHEEK_SUCK** = `117`{.docutils .literal}

Sucks in both cheeks.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_CHEEK_SQUINT** = `118`{.docutils .literal}

Raises both cheeks.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_SUCK_UPPER** = `119`{.docutils .literal}

Tucks in the upper lips.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_SUCK_LOWER** = `120`{.docutils .literal}

Tucks in the lower lips.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_SUCK** = `121`{.docutils .literal}

Tucks in both lips.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_FUNNEL_UPPER** = `122`{.docutils .literal}

Funnels in the upper lips.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_FUNNEL_LOWER** = `123`{.docutils .literal}

Funnels in the lower lips.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_FUNNEL** = `124`{.docutils .literal}

Funnels in both lips.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_PUCKER_UPPER** = `125`{.docutils .literal}

Upper lip part pushes outwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_PUCKER_LOWER** = `126`{.docutils .literal}

Lower lip part pushes outwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_LIP_PUCKER** = `127`{.docutils .literal}

Lips push outwards.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_UPPER_UP** = `128`{.docutils .literal}

Raises the upper lips.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_LOWER_DOWN** = `129`{.docutils .literal}

Lowers the lower lips.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_OPEN** = `130`{.docutils .literal}

Mouth opens, revealing teeth.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_RIGHT** = `131`{.docutils .literal}

Moves mouth right.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_LEFT** = `132`{.docutils .literal}

Moves mouth left.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_SMILE_RIGHT** = `133`{.docutils .literal}

Right side of the mouth smiles.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_SMILE_LEFT** = `134`{.docutils .literal}

Left side of the mouth smiles.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_SMILE** = `135`{.docutils .literal}

Mouth expresses a smile.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_SAD_RIGHT** = `136`{.docutils .literal}

Right side of the mouth expresses sadness.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_SAD_LEFT** = `137`{.docutils .literal}

Left side of the mouth expresses sadness.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_SAD** = `138`{.docutils .literal}

Mouth expresses sadness.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_STRETCH** = `139`{.docutils .literal}

Mouth stretches.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_DIMPLE** = `140`{.docutils .literal}

Lip corners dimple.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_TIGHTENER** = `141`{.docutils .literal}

Mouth tightens.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MOUTH_PRESS** = `142`{.docutils .literal}

Mouth presses together.

:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`
**FT_MAX** = `143`{.docutils .literal}

Represents the size of the
:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` **blend_shapes**
= `PackedFloat32Array()`{.docutils .literal}
:ref:\`🔗\<class_XRFaceTracker_property_blend_shapes\>\`

- \|void\| **set_blend_shapes**(value:
  :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`)
- :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`
  **get_blend_shapes**()

The array of face blend shape weights with indices corresponding to the
:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\` enum.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` for more
details.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_blend_shape**(blend_shape:
:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`)
\|const\| :ref:\`🔗\<class_XRFaceTracker_method_get_blend_shape\>\`

Returns the requested face blend shape weight.

------------------------------------------------------------------------

\|void\| **set_blend_shape**(blend_shape:
:ref:\`BlendShapeEntry\<enum_XRFaceTracker_BlendShapeEntry\>\`, weight:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_XRFaceTracker_method_set_blend_shape\>\`

Sets a face blend shape weight.
:::
::::::::::
:::::::::::

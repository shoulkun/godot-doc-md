::::::::::::::::::::::::::::::::::::::::::: {#openxr-settings .document}
[]{#doc-openxr-settings}

# OpenXR Settings {#openxr-settings .title}

OpenXR has its own set of settings that are applied when OpenXR starts.
While it is possible for OpenXR extensions implemented through Godot
plugins to add additional settings, we will only discuss the settings in
the core of Godot here.

![](../tutorials/img/openxr_settings.webp)

:::::::::::::::::::::::::::: {#general-settings .section}
# General settings

::: {#enabled .section}
## Enabled

This setting enables the OpenXR module when Godot starts. This is
required when the Vulkan backend is used. For other backends you can
enable OpenXR at any time by calling `initialize`{.docutils .literal} on
the :ref:\`OpenXRInterface \<class_openxrinterface\>\`.

This also needs to be enabled to get access to the action map editor.

You can use the [`--xr-mode`{.docutils .literal}](.pre)` on`{.docutils
.literal} command line switch to force this to on.
:::

::: {#default-action-map .section}
## Default Action Map

This specifies the path of the action map file that OpenXR will load and
communicate to the XR Runtime.
:::

::: {#form-factor .section}
## Form Factor

This specifies whether your game is designed for:

- `Head Mounted`{.docutils .literal} devices such as a Meta Quest, Valve
  Index, or Magic Leap,
- `Handheld`{.docutils .literal} devices such as phones.

If the device on which you run your game does not match the selection
here, OpenXR will fail to initialise.
:::

:::: {#view-configuration .section}
## View Configuration

This specifies the view configuration your game is designed for:

- `Mono`{.docutils .literal}, your game provides a single image output.
  E.g. phone based AR;
- `Stereo`{.docutils .literal}, your game provides stereo image output.
  E.g. head mounted devices.

If the device on which you run your game does not match the selection
here, OpenXR will fail to initialise.

::: {.admonition .note}
Note

OpenXR has additional view configurations for very specific devices that
Godot doesn\'t support yet. For instance, Varjo headsets have a quad
view configuration that outputs two sets of stereo images. These may be
supported in the near future.
:::
::::

:::::::::::: {#reference-space .section}
## Reference Space

Within XR all elements like the player\'s head and hands are tracked
within a tracking volume. At the base of this tracking volume is our
origin point, which maps our virtual space to the real space. There are
however different scenarios that place this point in different
locations, depending on the XR system used. In OpenXR these scenarios
are well defined and selected by setting a reference space.

::::: {#local .section}
### Local

The local reference space places our origin point at the player\'s head
by default. Some XR runtimes will do this each time your game starts,
others will make the position persist over sessions.

This reference space however does not prevent the user from walking away
so you will need to detect if the user does so if you wish to prevent
the user from leaving the vehicle they are controlling, which could
potentially be game breaking.

This reference space is the best option for games like flight simulators
or racing simulators where we want to place the :ref:\`XROrigin3D
\<class_xrorigin3d\>\` node where the player\'s head should be.

When the user enacts the recenter option on their headset, the method of
which is different per XR runtime, the XR runtime will move the
:ref:\`XRCamera3D \<class_xrcamera3d\>\` to the :ref:\`XROrigin3D
\<class_xrorigin3d\>\` node. The :ref:\`OpenXRInterface
\<class_openxrinterface\>\` will also emit the
`pose_recentered`{.docutils .literal} signal so your game can react
accordingly.

::: {.admonition .note}
Note

Any other XR tracked elements such as controllers or anchors will also
be adjusted accordingly.
:::

::: {.admonition .warning}
Warning

You should **not** call `center_on_hmd`{.docutils .literal} when using
this reference space.
:::
:::::

:::: {#stage .section}
### Stage

The stage reference space is our default reference space and places our
origin point at the center of our play space. For XR runtimes that allow
you to draw out a guardian boundary this location and its orientation is
often set by the user. Other XR runtimes may decide on the placement of
this point by other means. It is however a stationary point in the real
world.

This reference space is the best option for room scale games where the
user is expected to walk around a larger space, or for games where there
is a need to switch between game modes. See :ref:\`Room Scale
\<doc_xr_room_scale\>\` for more information.

When the user enacts the recenter option on their headset, the method of
which is different per XR runtime, the XR runtime will not change the
origin point. The :ref:\`OpenXRInterface \<class_openxrinterface\>\`
will emit the `pose_recentered`{.docutils .literal} signal and it is up
to the game to react appropriately. Not doing so will prevent your game
from being accepted on various stores.

In Godot you can do this by calling the `center_on_hmd`{.docutils
.literal} function on the :ref:\`XRServer \<class_xrserver\>\`:

- Calling
  `XRServer.center_on_hmd(XRServer.RESET_BUT_KEEP_TILT, false)`{.docutils
  .literal} will move the :ref:\`XRCamera3D \<class_xrcamera3d\>\` node
  to the :ref:\`XROrigin3D \<class_xrorigin3d\>\` node similar to the
  `Local`{.docutils .literal} reference space.
- Calling
  `XRServer.center_on_hmd(XRServer.RESET_BUT_KEEP_TILT, true)`{.docutils
  .literal} will move the :ref:\`XRCamera3D \<class_xrcamera3d\>\` node
  above the :ref:\`XROrigin3D \<class_xrorigin3d\>\` node keeping the
  player\'s height, similar to the `Local Floor`{.docutils .literal}
  reference space.

::: {.admonition .note}
Note

Any other XR tracked elements such as controllers or anchors will also
be adjusted accordingly.
:::
::::

:::::: {#local-floor .section}
### Local Floor

The local floor reference space is similar to the local reference space
as it positions the origin point where the player is. In this mode
however the height of the player is kept. Same as with the local
reference space, some XR runtimes will persist this location over
sessions.

It is thus not guaranteed the player will be standing on the origin
point, the only guarantee is that they were standing there when the user
last recentered. The player is thus also free to walk away.

This reference space is the best option of games where the user is
expected to stand in the same location or for AR type games where the
user\'s interface elements are bound to the origin node and are quickly
placed at the player\'s location on recenter.

When the user enacts the recenter option on their headset, the method of
which is different per XR runtime, the XR runtime will move the
:ref:\`XRCamera3D \<class_xrcamera3d\>\` above the :ref:\`XROrigin3D
\<class_xrorigin3d\>\` node but keeping the player\'s height. The
:ref:\`OpenXRInterface \<class_openxrinterface\>\` will also emit the
`pose_recentered`{.docutils .literal} signal so your game can react
accordingly.

::: {.admonition .warning}
Warning

Be careful using this mode in combination with virtual movement of the
player. The user recentering in this scenario can be unpredictable
unless you counter the move when handling the recenter signal. This can
even be game breaking as the effect in this scenario would be the player
teleporting to whatever abstract location the origin point was placed at
during virtual movement, including the ability for players teleporting
into locations that should be off limits. It is better to use the Stage
mode in this scenario and limit resetting to orientation only when a
`pose_recentered`{.docutils .literal} signal is received.
:::

::: {.admonition .note}
Note

Any other XR tracked elements such as controllers or anchors will also
be adjusted accordingly.
:::

::: {.admonition .warning}
Warning

You should **not** call `center_on_hmd`{.docutils .literal} when using
this reference space.
:::
::::::
::::::::::::

:::: {#environment-blend-mode .section}
## Environment Blend Mode

The environment blend mode defines how our rendered output is blended
into \"the real world\" provided this is supported by the headset.

- `Opaque`{.docutils .literal} means our output obscures the real world,
  we are in VR mode.
- `Additive`{.docutils .literal} means our output is added to the real
  world, this is an AR mode where optics do not allow us to fully
  obscure the real world (e.g. Hololens),
- `Alpha`{.docutils .literal} means our output is blended with the real
  world using the alpha output (viewport should have transparent
  background enabled), this is an AR mode where optics can fully obscure
  the real world (Magic Leap, all pass through devices, etc.).

If a mode is selected that is not supported by the headset, the first
available mode will be selected.

::: {.admonition .note}
Note

Some OpenXR devices have separate systems for enabling/disabling
passthrough. From Godot 4.3 onwards selecting the alpha blend mode will
also perform these extra steps. This does require the latest vendor
plugin to be installed.
:::
::::

::::: {#foveation-level .section}
[]{#doc-openxr-settings-foveation-level}

## Foveation Level

Sets the foveation level used when rendering provided this feature is
supported by the hardware used. Foveation is a technique where the
further away from the center of the viewport we render content, the
lower resolution we render at. Most XR runtimes only support fixed
foveation, but some will take eye tracking into account and use the
focal point for this effect.

The higher the level, the better the performance gains, but also the
more reduction in quality there is in the user\'s peripheral vision.

::: {.admonition .note}
Note

**Compatibility renderer only**, for Mobile and Forward+ renderer, set
the `vrs_mode`{.docutils .literal} property on :ref:\`Viewport
\<class_viewport\>\` to `VRS_XR`{.docutils .literal}.
:::

::: {.admonition .warning}
Warning

This feature is disabled if post effects are used such as glow, bloom,
or DOF.
:::
:::::

:::: {#foveation-dynamic .section}
## Foveation Dynamic

When enabled the foveation level will be adjusted automatically
depending on current GPU load. It will be adjusted between low and the
select foveation level in the previous setting. It is therefore best to
combine this setting with foveation level set to high.

::: {.admonition .note}
Note

**Compatibility renderer only**
:::
::::

:::: {#submit-depth-buffer .section}
## Submit Depth Buffer

If enabled an OpenXR supplied depth buffer will be used while rendering
which is submitted alongside the rendered image. The XR runtime can use
this for improved reprojection.

::: {.admonition .note}
Note

Enabling this feature will disable stencil support during rendering. Not
many XR runtimes make use of this, it is advised to leave this setting
off unless it provides noticeable benefits for your use case.
:::
::::

::: {#startup-alert .section}
## Startup Alert

If enabled, this will result in an alert message presented to the user
if OpenXR fails to start. We don\'t always receive feedback from the XR
system as to why starting fails. If we do, we log this to the console.
Common failure reasons are:

- No OpenXR runtime is installed on the host system.
- Microsoft\'s WMR OpenXR runtime is currently active, this only
  supports DirectX and will fail if OpenGL or Vulkan is used.
- SteamVR is used but no headset is connected/turned on.

Disable this if you support a fallback mode in your game so it can be
played in desktop mode when no VR headset is connected, or if you\'re
handling the failure condition yourself by checking
`OpenXRInterface.is_initialized()`{.docutils .literal}.
:::
::::::::::::::::::::::::::::

::::::::::::: {#extensions .section}
# Extensions

This subsection allows you to enable to various optional OpenXR
extensions. Keep in mind that the extensions will only work if the
OpenXR runtime (SteamVR, Oculus, etc) the project is ran with supports
them.

::: {#debug-utils .section}
## Debug Utils

Enabling this will log debug messages from the XR runtime.
:::

::: {#debug-message-types .section}
## Debug Message Types

This allows you to choose which debug messages are logged.
:::

::: {#frame-synthesis .section}
## Frame Synthesis

When enabled, provided it\'s supported by the XR runtime, lower
resolution motion vector and depth buffers are rendered and provided to
the XR runtime. The XR runtime can now inject reprojection frames and
compensate for lower framerates.

It currently has the following limitations:

- Does NOT work in the Forward+ renderer.
- Only works with stereo rendering.
:::

::: {#hand-tracking .section}
## Hand Tracking

This enables the hand tracking extension when supported by the device
used. This is on by default for legacy reasons. The hand tracking
extension provides access to data that allows you to visualise the
user\'s hands with correct finger positions. Depending on platform
capabilities the hand tracking data can be inferred from controller
inputs, come from data gloves, come from optical hand tracking sensors
or any other applicable source.

If your game only supports controllers this should be turned off.

See the page on :ref:\`hand tracking \<doc_openxr_hand_tracking\>\` for
additional details.
:::

::: {#hand-tracking-unobstructed-data-source .section}
## Hand Tracking Unobstructed Data Source

Enabling this means hand tracking may use the exact position of fingers,
usually what a headset camera sees.
:::

::: {#hand-tracking-controller-data-source .section}
## Hand Tracking Controller Data Source

Enabling this means hand tracking may use the controller itself, and
infer where fingers are based on controller input or sensors on the
controller.
:::

::: {#hand-interaction-profile .section}
## Hand Interaction Profile

Enabling this extension allows the use of two new hand tracking poses.
Pinch pose which is the location between the thumb and index finger
pointing forward, and poke pose which is at the tip of the index finger.

This also allows 3 more gesture based inputs. Pinch, when the user
pinches their thumb and index finger together. Aim activation, when the
index finger is fully extended. And Grasps, when the user makes a fist.

When a hand interaction profile and controller interaction profile are
supplied, the runtime will switch between profiles depending on if
optical tracking is used or if the user is holding a controller.

If only a hand interaction profile is supplied any runtime should use
hand interaction even if a controller is being held.
:::

::: {#spatial-entities .section}
## Spatial Entities

This extension and its settings are used to obtain and interact with
information about the user\'s real world environment. You can find more
detailed information on how it works on the :ref:\`spatial entities page
\<doc_openxr_spatial_entities\>\`.
:::

::: {#eye-gaze-interaction .section}
## Eye Gaze Interaction

This enables the eye gaze interaction extension when supported by the
device used. When enabled we will get feedback from eye tracking through
a pose situated between the user\'s eyes orientated in the direction the
user is looking. This will be a unified orientation.

In order to use this functionality you need to edit your action map and
add a new pose action, say `eye_pose`{.docutils .literal}. Now add a new
interaction profile for the eye gaze interaction and map the
`eye_pose`{.docutils .literal}:

![](../tutorials/img/openxr_eye_gaze_interaction.webp)

Don\'t forget to save!

Next add a new :ref:\`XRController3D \<class_xrcontroller3d\>\` node to
your origin node and set its `tracker`{.docutils .literal} property to
`/user/eyes_ext`{.docutils .literal} and set its `pose`{.docutils
.literal} property to `eye_pose`{.docutils .literal}.

Now you can add things to this controller node such as a raycast, and
control things with your eyes.
:::

::: {#render-models .section}
## Render Models

This extension is used to query the XR runtime for 3D assets of the
hardware being used, usually a controller, as well as the position of
that hardware. You can find a detailed guide on how to use it
:ref:\`here \<doc_openxr_render_models\>\`.
:::
:::::::::::::

::::: {#binding-modifiers .section}
# Binding Modifiers

These control whether or not binding modifiers can be used. Binding
modifiers are used to apply thresholds or offset values. You can find
information on how to use and set them up on the XR action map page
:ref:\`here \<doc_binding_modifiers\>\`.

::: {#analog-threshold .section}
## Analog Threshold

Allow analog threshold binding modifiers.
:::

::: {#dpad-binding .section}
## Dpad Binding

Allow D-pad binding modifiers.
:::
:::::
:::::::::::::::::::::::::::::::::::::::::::

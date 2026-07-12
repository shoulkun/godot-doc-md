::::::::::::::::: {#overview-of-renderers .document}
[]{#doc-renderers}

# Overview of renderers {#overview-of-renderers .title}

::::: {#introduction .section}
# Introduction

Godot 4 includes three renderers:

- **Forward+**. The most advanced renderer, suited for desktop platforms
  only. Used by default on desktop platforms. This renderer uses
  **Vulkan**, **Direct3D 12**, or **Metal** as the rendering driver, and
  it uses the **RenderingDevice** backend.
- **Mobile**. Fewer features, but renders simple scenes faster. Suited
  for mobile and desktop platforms. Used by default on mobile platforms.
  This renderer uses **Vulkan**, **Direct3D 12**, or **Metal** as the
  rendering driver, and it uses the **RenderingDevice** backend.
- **Compatibility**, sometimes called **GL Compatibility**. The least
  advanced renderer, suited for low-end desktop and mobile platforms.
  Used by default on the web platform. This renderer uses **OpenGL** as
  the rendering driver.

:::: {#renderers-rendering-drivers-and-renderingdevice .section}
## Renderers, rendering drivers, and RenderingDevice

::: {.figure .align-center}
![Diagram of rendering layers. The Compatibility renderer runs on the
OpenGL driver. The Forward+ and Mobile renderers run on RenderingDevice,
which can use Vulkan, Direct3D 12, or Metal as a rendering
driver.](../tutorials/img/renderers_rendering_layers.webp)

Godot\'s rendering abstraction layers.
:::

The *renderer*, or *rendering method*, determines which features are
available. Most of the time, this is the only thing you need to think
about. Godot\'s renderers are **Forward+**, **Mobile**, and
**Compatibility**.

The *rendering driver* tells the GPU what to do, using a graphics API.
Godot can use the **OpenGL**, **Vulkan**, **Direct3D 12**, and **Metal**
rendering drivers. Not every GPU supports every rendering driver, and
therefore not every GPU supports all renderers. Vulkan, Direct3D 12, and
Metal are modern, low-level graphics APIs, and requires newer hardware.
OpenGL is an older graphics API that runs on most hardware.

RenderingDevice is a *rendering backend*, an abstraction layer between
the renderer and the rendering driver. It is used by the Forward+ and
Mobile renderers, and these renderers are sometimes called
\"RenderingDevice-based renderers\".
::::
:::::

:::: {#choosing-a-renderer .section}
# Choosing a renderer

Choosing a renderer is a complex question, and depends on your hardware
and the which platforms you are developing for. As a starting point:

Choose **Forward+** if:

> - You are developing for desktop.
> - You have relatively new hardware which supports Vulkan, Direct3D 12,
>   or Metal.
> - You are developing a 3D game.
> - You want to use the most advanced rendering features.

Choose **Mobile** if:

> - You are developing for newer mobile devices, desktop XR, or desktop.
> - You have relatively new hardware which supports Vulkan, Direct3D 12,
>   or Metal.
> - You are developing a 3D game.
> - You want to use advanced rendering features, subject to the
>   limitations of mobile hardware.

Choose **Compatibility** if:

> - You are developing for older mobile devices, older desktop devices,
>   or standalone XR. The Compatibility renderer supports the widest
>   range of hardware.
> - You are developing for web. In this case, Compatibility is the only
>   choice.
> - You have older hardware which does not support Vulkan. In this case,
>   Compatibility is the only choice.
> - You are developing a 2D game, or a 3D game which does not need
>   advanced rendering features.
> - You want the best performance possible on all devices and don\'t
>   need advanced rendering features.

Keep in mind every game is unique, and this is only a starting point.
For example, you might choose to use the Compatibility renderer even
though you have the latest GPU, so you can support the widest range of
hardware. Or you might want to use the Forward+ renderer for a 2D game,
so you can use advanced features like compute shaders.

::: {#switching-between-renderers .section}
## Switching between renderers

In the editor, you can always switch between renderers by clicking on
the renderer name in the upper-right corner of the editor.

Switching between renderers may require some manual tweaks to your
scene, lighting, and environment, since each renderer is different. In
general, switching between the Mobile and Forward+ renderers will
require fewer adjustments than switching between the Compatibility
renderer and the Forward+ or Mobile renderers.

Since Godot 4.4, when using Forward+ or Mobile, if Vulkan is not
supported, the engine will fall back to Direct3D 12 and vice versa. If
the attempted fallback driver is not supported either, the engine will
then fall back to Compatibility when the RenderingDevice backend is not
supported. This allows the project to run anyway, but it may look
different than the intended appearance due to the more limited renderer.
This behavior can be disabled in the project settings by unchecking
:ref:\`Rendering \> Rendering Device \> Fallback to OpenGL
3\<class_ProjectSettings_property_rendering/rendering_device/fallback_to_opengl3\>\`.
:::
::::

::::::::::: {#feature-comparison .section}
# Feature comparison

This is not a complete list of the features of each renderer. If a
feature is not listed here, it is available in all renderers, though it
may be much faster on some renderers. For a list of *all* features in
Godot, see :ref:\`doc_list_of_features\`.

Hardware with RenderingDevice support is hardware which can run Vulkan,
Direct3D 12, or Metal.

::: {#overall-comparison .section}
## Overall comparison

  --------------------------------------------------------------------------
  Feature           Compatibility      Mobile             Forward+
  ----------------- ------------------ ------------------ ------------------
  **Required**      Older or low-end.  Newer or high-end. Newer or high-end.
  **hardware**                         Requires Vulkan,   Requires Vulkan,
                                       Direct3D 12, or    Direct3D 12, or
                                       Metal support.     Metal support.

  Runs on new       ✔️ Yes.            ✔️ Yes.            ✔️ Yes.
  hardware                                                

  Runs on old and   ✔️ Yes.            ✔️ Yes, but slower ✔️ Yes, but
  low-end hardware                     than               slowest of all
                                       Compatibility.     renderers.

  Runs on hardware  ✔️ Yes.            ❌ No.             ❌ No.
  without                                                 
  RenderingDevice                                         
  support                                                 

  **Target          Mobile, low-end    Mobile, desktop.   Desktop.
  platforms**       desktop, web.                         

  Desktop           ✔️ Yes.            ✔️ Yes.            ✔️ Yes.

  Mobile            ✔️ Yes (low-end).  ✔️ Yes (high-end). ⚠️ Supported, but
                                                          poorly optimized.
                                                          Use Mobile or
                                                          Compatibility
                                                          instead.

  XR                ✔️ Yes.            ✔️ Yes.            ⚠️ Supported, but
                    Recommended for    Recommended for    poorly optimized.
                    standalone         desktop headsets.  Use Mobile or
                    headsets.                             Compatibility
                                                          instead.

  Web               ✔️ Yes.            ❌ No.             ❌ No.

  2D Games          ✔️ Yes.            ✔️ Yes, but        ✔️ Yes, but
                                       Compatibility is   Compatibility is
                                       usually good       usually good
                                       enough for 2D.     enough for 2D.

  3D Games          ✔️ Yes.            ✔️ Yes.            ✔️ Yes.

  **Feature set**   2D and core 3D     Most rendering     All rendering
                    features.          features.          features.

  2D rendering      ✔️ Yes.            ✔️ Yes.            ✔️ Yes.
  features                                                

  Core 3D rendering ✔️ Yes.            ✔️ Yes.            ✔️ Yes.
  features                                                

  Advanced          ❌ No.             ⚠️ Yes, limited by ✔️ Yes. All
  rendering                            mobile hardware.   rendering features
  features                                                are supported.

  New features      ⚠️ Some new        ✔️ Most new        ✔️ All new
                    rendering features rendering features features are added
                    are added to       are added to       to Forward+. As
                    Compatibility.     Mobile. Mobile     the focus of new
                    Features are added usually gets new   development,
                    after Mobile and   features as        Forward+ gets
                    Forward+.          Forward+ does.     features first.

  Rendering cost    Low base cost, but Medium base cost,  Highest base cost,
                    high scaling cost. and medium scaling and low scaling
                                       cost.              cost.

  Rendering driver  OpenGL.            Vulkan, Direct3D   Vulkan, Direct3D
                                       12, or Metal.      12, or Metal.
  --------------------------------------------------------------------------
:::

::: {#lights-and-shadows .section}
## Lights and shadows

See :ref:\`doc_lights_and_shadows\` for more information.

  -------------------------------------------------------------------------
  Feature             Compatibility     Mobile            Forward+
  ------------------- ----------------- ----------------- -----------------
  Lighting approach   Forward           Forward           Clustered Forward

  Maximum OmniLights  8 per mesh. Can   8 per mesh, 256   512 per cluster.
                      be increased.     per view.         Can be increased.

  Maximum SpotLights  8 per mesh. Can   8 per mesh, 256   512 per cluster.
                      be increased.     per view.         Can be increased.

  Maximum             8                 8                 8
  DirectionalLights                                       

  PCSS for OmniLight  ❌ Not supported. ✔️ Supported.     ✔️ Supported.
  and SpotLight                                           

  PCSS for            ❌ Not supported. ❌ Not supported. ✔️ Supported.
  DirectionalLight                                        

  Light projector     ❌ Not supported. ✔️ Supported.     ✔️ Supported.
  textures                                                
  -------------------------------------------------------------------------
:::

::: {#global-illumination .section}
## Global Illumination

See :ref:\`doc_introduction_to_global_illumination\` for more
information.

  -----------------------------------------------------------------------
  Feature           Compatibility     Mobile            Forward+
  ----------------- ----------------- ----------------- -----------------
  ReflectionProbe   ✔️ Supported, 2   ✔️ Supported, 8   ✔️ Supported,
                    per mesh.         per mesh.         unlimited.

  LightmapGI        ⚠️ Rendering of   ✔️ Supported.     ✔️ Supported.
                    baked lightmaps                     
                    is supported.                       
                    Baking requires                     
                    hardware with                       
                    RenderingDevice                     
                    support.                            

  VoxelGI           ❌ Not supported. ❌ Not supported. ✔️ Supported.

  Screen-Space      ❌ Not supported. ❌ Not supported. ✔️ Supported.
  Indirect Lighting                                     
  (SSIL)                                                

  Signed Distance   ❌ Not supported. ❌ Not supported. ✔️ Supported.
  Field Global                                          
  Illumination                                          
  (SDFGI)                                               
  -----------------------------------------------------------------------
:::

::: {#environment-and-post-processing .section}
## Environment and post-processing

See :ref:\`doc_environment_and_post_processing\` for more information.

  -------------------------------------------------------------------------
  Feature             Compatibility     Mobile            Forward+
  ------------------- ----------------- ----------------- -----------------
  Fog (Depth and      ✔️ Supported.     ✔️ Supported.     ✔️ Supported.
  Height)                                                 

  Volumetric Fog      ❌ Not supported. ❌ Not supported. ✔️ Supported.

  Tonemapping         ✔️ Supported.     ✔️ Supported.     ✔️ Supported.

  Screen-Space        ❌ Not supported. ❌ Not supported. ✔️ Supported.
  Reflections                                             

  Screen-Space        ✔️ Supported.     ❌ Not supported. ✔️ Supported.
  Ambient Occlusion                                       
  (SSAO)                                                  

  Screen-Space        ❌ Not supported. ❌ Not supported. ✔️ Supported.
  Indirect Lighting                                       
  (SSIL)                                                  

  Signed Distance     ❌ Not supported. ❌ Not supported. ✔️ Supported.
  Field Global                                            
  Illumination                                            
  (SDFGI)                                                 

  Glow                ✔️ Supported.     ✔️ Supported.     ✔️ Supported.

  Adjustments         ✔️ Supported.     ✔️ Supported.     ✔️ Supported.

  Custom              ✔️ Supported.     ✔️ Supported.     ✔️ Supported.
  post-processing                                         
  with fullscreen                                         
  quad                                                    

  Custom              ❌ Not supported. ✔️ Supported.     ✔️ Supported.
  post-processing                                         
  with                                                    
  CompositorEffects                                       
  -------------------------------------------------------------------------
:::

::: {#antialiasing .section}
## Antialiasing

See :ref:\`doc_3d_antialiasing\` for more information.

  --------------------------------------------------------------------------
  Feature        Compatibility       Mobile              Forward+
  -------------- ------------------- ------------------- -------------------
  MSAA 3D        ✔️ Supported.       ✔️ Supported.       ✔️ Supported.

  MSAA 2D        ❌ Not supported.   ✔️ Supported.       ✔️ Supported.

  TAA            ❌ Not supported.   ❌ Not supported.   ✔️ Supported.

  FSR2           ❌ Not supported.   ❌ Not supported.   ✔️ Supported.

  FXAA           ❌ Not supported.   ✔️ Supported.       ✔️ Supported.

  SSAA           ✔️ Supported.       ✔️ Supported.       ✔️ Supported.

  Screen-space   ❌ Not supported.   ✔️ Supported.       ✔️ Supported.
  roughness                                              
  limiter                                                
  --------------------------------------------------------------------------
:::

::: {#standardmaterial-features .section}
## StandardMaterial features

See :ref:\`doc_standard_material_3d\` for more information.

  -----------------------------------------------------------------------
  Feature           Compatibility     Mobile            Forward+
  ----------------- ----------------- ----------------- -----------------
  Sub-surface       ❌ Not supported. ❌ Not supported. ✔️ Supported.
  scattering                                            

  -----------------------------------------------------------------------
:::

::: {#shader-features .section}
## Shader features

See :ref:\`doc_shading_reference\` for more information.

  ------------------------------------------------------------------------
  Feature            Compatibility     Mobile            Forward+
  ------------------ ----------------- ----------------- -----------------
  Screen texture     ✔️ Supported.     ✔️ Supported.     ✔️ Supported.

  Depth texture      ✔️ Supported.     ✔️ Supported.     ✔️ Supported.

  Normal/Roughness   ❌ Not supported. ❌ Not supported. ✔️ Supported.
  buffer                                                 

  Compute shaders    ❌ Not supported. ⚠️ Supported, but ✔️ Supported.
                                       comes with a      
                                       performance       
                                       penalty on older  
                                       devices.          
  ------------------------------------------------------------------------
:::

::: {#other-features .section}
## Other features

  -----------------------------------------------------------------------
  Feature           Compatibility     Mobile            Forward+
  ----------------- ----------------- ----------------- -----------------
  Variable rate     ❌ Not supported. ✔️ Supported.     ✔️ Supported.
  shading                                               

  Decals            ❌ Not supported. ✔️ Supported.     ✔️ Supported.

  Particle trails   ❌ Not supported. ✔️ Supported.     ✔️ Supported.

  Particle SDF      ❌ Not supported. ✔️ Supported.     ✔️ Supported.
  collision                                             

  Depth of field    ❌ Not supported. ✔️ Supported.     ✔️ Supported.
  blur                                                  

  Adaptive and      ❌ Not supported. ✔️ Supported.     ✔️ Supported.
  Mailbox VSync                                         
  modes                                                 

  2D HDR Viewport   ❌ Not supported. ✔️ Supported.     ✔️ Supported.

  RenderingDevice   ❌ Not supported. ✔️ Supported.     ✔️ Supported.
  access                                                
  -----------------------------------------------------------------------
:::
:::::::::::
:::::::::::::::::

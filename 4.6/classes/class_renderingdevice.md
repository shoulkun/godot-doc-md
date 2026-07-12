:::::::::::::::::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::::::::::::::::::: {#renderingdevice .section}
[]{#class-renderingdevice}

# RenderingDevice

**Inherits:** :ref:\`Object\<class_Object\>\`

Abstraction for working with modern low-level graphics APIs.

::: {#description .classref-introduction-group .section}
## Description

**RenderingDevice** is an abstraction for working with modern low-level
graphics APIs such as Vulkan. Compared to
:ref:\`RenderingServer\<class_RenderingServer\>\` (which works with
Godot\'s own rendering subsystems), **RenderingDevice** is much
lower-level and allows working more directly with the underlying
graphics APIs. **RenderingDevice** is used in Godot to provide support
for several modern low-level graphics APIs while reducing the amount of
code duplication required. **RenderingDevice** can also be used in your
own projects to perform things that are not exposed by
:ref:\`RenderingServer\<class_RenderingServer\>\` or high-level nodes,
such as using compute shaders.

On startup, Godot creates a global **RenderingDevice** which can be
retrieved using
:ref:\`RenderingServer.get_rendering_device()\<class_RenderingServer_method_get_rendering_device\>\`.
This global **RenderingDevice** performs drawing to the screen.

**Local RenderingDevices:** Using
:ref:\`RenderingServer.create_local_rendering_device()\<class_RenderingServer_method_create_local_rendering_device\>\`,
you can create \"secondary\" rendering devices to perform drawing and
GPU compute operations on separate threads.

**Note:** **RenderingDevice** assumes intermediate knowledge of modern
graphics APIs such as Vulkan, Direct3D 12, Metal or WebGPU. These
graphics APIs are lower-level than OpenGL or Direct3D 11, requiring you
to perform what was previously done by the graphics driver itself. If
you have difficulty understanding the concepts used in this class,
follow the [Vulkan Tutorial](https://vulkan-tutorial.com/){.reference
.external} or [Vulkan Guide](https://vkguide.dev/){.reference
.external}. It\'s recommended to have existing modern OpenGL or Direct3D
11 knowledge before attempting to learn a low-level graphics API.

**Note:** **RenderingDevice** is not available when running in headless
mode or when using the Compatibility rendering method.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using compute shaders
  \<../tutorials/shaders/compute_shaders\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                         :ref:\`barrier\<class_RenderingDevice_method_barrier\>\`(from: \|bitfield\|\[:ref:\`BarrierMask\<enum_RenderingDevice_BarrierMask\>\`\] = 32767, to: \|bitfield\|\[:ref:\`BarrierMask\<enum_RenderingDevice_BarrierMask\>\`\] = 32767)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                       :ref:\`buffer_clear\<class_RenderingDevice_method_buffer_clear\>\`(buffer: :ref:\`RID\<class_RID\>\`, offset: :ref:\`int\<class_int\>\`, size_bytes: :ref:\`int\<class_int\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                       :ref:\`buffer_copy\<class_RenderingDevice_method_buffer_copy\>\`(src_buffer: :ref:\`RID\<class_RID\>\`, dst_buffer: :ref:\`RID\<class_RID\>\`, src_offset: :ref:\`int\<class_int\>\`, dst_offset: :ref:\`int\<class_int\>\`, size: :ref:\`int\<class_int\>\`)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`                :ref:\`buffer_get_data\<class_RenderingDevice_method_buffer_get_data\>\`(buffer: :ref:\`RID\<class_RID\>\`, offset_bytes: :ref:\`int\<class_int\>\` = 0, size_bytes: :ref:\`int\<class_int\>\` = 0)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                       :ref:\`buffer_get_data_async\<class_RenderingDevice_method_buffer_get_data_async\>\`(buffer: :ref:\`RID\<class_RID\>\`, callback: :ref:\`Callable\<class_Callable\>\`, offset_bytes: :ref:\`int\<class_int\>\` = 0, size_bytes: :ref:\`int\<class_int\>\` = 0)
  :ref:\`int\<class_int\>\`                                        :ref:\`buffer_get_device_address\<class_RenderingDevice_method_buffer_get_device_address\>\`(buffer: :ref:\`RID\<class_RID\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                       :ref:\`buffer_update\<class_RenderingDevice_method_buffer_update\>\`(buffer: :ref:\`RID\<class_RID\>\`, offset: :ref:\`int\<class_int\>\`, size_bytes: :ref:\`int\<class_int\>\`, data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  \|void\|                                                         :ref:\`capture_timestamp\<class_RenderingDevice_method_capture_timestamp\>\`(name: :ref:\`String\<class_String\>\`)
  \|void\|                                                         :ref:\`compute_list_add_barrier\<class_RenderingDevice_method_compute_list_add_barrier\>\`(compute_list: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                        :ref:\`compute_list_begin\<class_RenderingDevice_method_compute_list_begin\>\`()
  \|void\|                                                         :ref:\`compute_list_bind_compute_pipeline\<class_RenderingDevice_method_compute_list_bind_compute_pipeline\>\`(compute_list: :ref:\`int\<class_int\>\`, compute_pipeline: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                         :ref:\`compute_list_bind_uniform_set\<class_RenderingDevice_method_compute_list_bind_uniform_set\>\`(compute_list: :ref:\`int\<class_int\>\`, uniform_set: :ref:\`RID\<class_RID\>\`, set_index: :ref:\`int\<class_int\>\`)
  \|void\|                                                         :ref:\`compute_list_dispatch\<class_RenderingDevice_method_compute_list_dispatch\>\`(compute_list: :ref:\`int\<class_int\>\`, x_groups: :ref:\`int\<class_int\>\`, y_groups: :ref:\`int\<class_int\>\`, z_groups: :ref:\`int\<class_int\>\`)
  \|void\|                                                         :ref:\`compute_list_dispatch_indirect\<class_RenderingDevice_method_compute_list_dispatch_indirect\>\`(compute_list: :ref:\`int\<class_int\>\`, buffer: :ref:\`RID\<class_RID\>\`, offset: :ref:\`int\<class_int\>\`)
  \|void\|                                                         :ref:\`compute_list_end\<class_RenderingDevice_method_compute_list_end\>\`()
  \|void\|                                                         :ref:\`compute_list_set_push_constant\<class_RenderingDevice_method_compute_list_set_push_constant\>\`(compute_list: :ref:\`int\<class_int\>\`, buffer: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, size_bytes: :ref:\`int\<class_int\>\`)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`compute_pipeline_create\<class_RenderingDevice_method_compute_pipeline_create\>\`(shader: :ref:\`RID\<class_RID\>\`, specialization_constants: :ref:\`Array\<class_Array\>\`\[:ref:\`RDPipelineSpecializationConstant\<class_RDPipelineSpecializationConstant\>\`\] = \[\])
  :ref:\`bool\<class_bool\>\`                                      :ref:\`compute_pipeline_is_valid\<class_RenderingDevice_method_compute_pipeline_is_valid\>\`(compute_pipeline: :ref:\`RID\<class_RID\>\`)
  :ref:\`RenderingDevice\<class_RenderingDevice\>\`                :ref:\`create_local_device\<class_RenderingDevice_method_create_local_device\>\`()
  \|void\|                                                         :ref:\`draw_command_begin_label\<class_RenderingDevice_method_draw_command_begin_label\>\`(name: :ref:\`String\<class_String\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                         :ref:\`draw_command_end_label\<class_RenderingDevice_method_draw_command_end_label\>\`()
  \|void\|                                                         :ref:\`draw_command_insert_label\<class_RenderingDevice_method_draw_command_insert_label\>\`(name: :ref:\`String\<class_String\>\`, color: :ref:\`Color\<class_Color\>\`)
  :ref:\`int\<class_int\>\`                                        :ref:\`draw_list_begin\<class_RenderingDevice_method_draw_list_begin\>\`(framebuffer: :ref:\`RID\<class_RID\>\`, draw_flags: \|bitfield\|\[:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`\] = 0, clear_color_values: :ref:\`PackedColorArray\<class_PackedColorArray\>\` = PackedColorArray(), clear_depth_value: :ref:\`float\<class_float\>\` = 1.0, clear_stencil_value: :ref:\`int\<class_int\>\` = 0, region: :ref:\`Rect2\<class_Rect2\>\` = Rect2(0, 0, 0, 0), breadcrumb: :ref:\`int\<class_int\>\` = 0)
  :ref:\`int\<class_int\>\`                                        :ref:\`draw_list_begin_for_screen\<class_RenderingDevice_method_draw_list_begin_for_screen\>\`(screen: :ref:\`int\<class_int\>\` = 0, clear_color: :ref:\`Color\<class_Color\>\` = Color(0, 0, 0, 1))
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`              :ref:\`draw_list_begin_split\<class_RenderingDevice_method_draw_list_begin_split\>\`(framebuffer: :ref:\`RID\<class_RID\>\`, splits: :ref:\`int\<class_int\>\`, initial_color_action: :ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`, final_color_action: :ref:\`FinalAction\<enum_RenderingDevice_FinalAction\>\`, initial_depth_action: :ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`, final_depth_action: :ref:\`FinalAction\<enum_RenderingDevice_FinalAction\>\`, clear_color_values: :ref:\`PackedColorArray\<class_PackedColorArray\>\` = PackedColorArray(), clear_depth: :ref:\`float\<class_float\>\` = 1.0, clear_stencil: :ref:\`int\<class_int\>\` = 0, region: :ref:\`Rect2\<class_Rect2\>\` = Rect2(0, 0, 0, 0), storage_textures: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] = \[\])
  \|void\|                                                         :ref:\`draw_list_bind_index_array\<class_RenderingDevice_method_draw_list_bind_index_array\>\`(draw_list: :ref:\`int\<class_int\>\`, index_array: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                         :ref:\`draw_list_bind_render_pipeline\<class_RenderingDevice_method_draw_list_bind_render_pipeline\>\`(draw_list: :ref:\`int\<class_int\>\`, render_pipeline: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                         :ref:\`draw_list_bind_uniform_set\<class_RenderingDevice_method_draw_list_bind_uniform_set\>\`(draw_list: :ref:\`int\<class_int\>\`, uniform_set: :ref:\`RID\<class_RID\>\`, set_index: :ref:\`int\<class_int\>\`)
  \|void\|                                                         :ref:\`draw_list_bind_vertex_array\<class_RenderingDevice_method_draw_list_bind_vertex_array\>\`(draw_list: :ref:\`int\<class_int\>\`, vertex_array: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                         :ref:\`draw_list_bind_vertex_buffers_format\<class_RenderingDevice_method_draw_list_bind_vertex_buffers_format\>\`(draw_list: :ref:\`int\<class_int\>\`, vertex_format: :ref:\`int\<class_int\>\`, vertex_count: :ref:\`int\<class_int\>\`, vertex_buffers: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], offsets: :ref:\`PackedInt64Array\<class_PackedInt64Array\>\` = PackedInt64Array())
  \|void\|                                                         :ref:\`draw_list_disable_scissor\<class_RenderingDevice_method_draw_list_disable_scissor\>\`(draw_list: :ref:\`int\<class_int\>\`)
  \|void\|                                                         :ref:\`draw_list_draw\<class_RenderingDevice_method_draw_list_draw\>\`(draw_list: :ref:\`int\<class_int\>\`, use_indices: :ref:\`bool\<class_bool\>\`, instances: :ref:\`int\<class_int\>\`, procedural_vertex_count: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                         :ref:\`draw_list_draw_indirect\<class_RenderingDevice_method_draw_list_draw_indirect\>\`(draw_list: :ref:\`int\<class_int\>\`, use_indices: :ref:\`bool\<class_bool\>\`, buffer: :ref:\`RID\<class_RID\>\`, offset: :ref:\`int\<class_int\>\` = 0, draw_count: :ref:\`int\<class_int\>\` = 1, stride: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                         :ref:\`draw_list_enable_scissor\<class_RenderingDevice_method_draw_list_enable_scissor\>\`(draw_list: :ref:\`int\<class_int\>\`, rect: :ref:\`Rect2\<class_Rect2\>\` = Rect2(0, 0, 0, 0))
  \|void\|                                                         :ref:\`draw_list_end\<class_RenderingDevice_method_draw_list_end\>\`()
  \|void\|                                                         :ref:\`draw_list_set_blend_constants\<class_RenderingDevice_method_draw_list_set_blend_constants\>\`(draw_list: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                         :ref:\`draw_list_set_push_constant\<class_RenderingDevice_method_draw_list_set_push_constant\>\`(draw_list: :ref:\`int\<class_int\>\`, buffer: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, size_bytes: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                        :ref:\`draw_list_switch_to_next_pass\<class_RenderingDevice_method_draw_list_switch_to_next_pass\>\`()
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`              :ref:\`draw_list_switch_to_next_pass_split\<class_RenderingDevice_method_draw_list_switch_to_next_pass_split\>\`(splits: :ref:\`int\<class_int\>\`)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`framebuffer_create\<class_RenderingDevice_method_framebuffer_create\>\`(textures: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], validate_with_format: :ref:\`int\<class_int\>\` = -1, view_count: :ref:\`int\<class_int\>\` = 1)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`framebuffer_create_empty\<class_RenderingDevice_method_framebuffer_create_empty\>\`(size: :ref:\`Vector2i\<class_Vector2i\>\`, samples: :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\` = 0, validate_with_format: :ref:\`int\<class_int\>\` = -1)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`framebuffer_create_multipass\<class_RenderingDevice_method_framebuffer_create_multipass\>\`(textures: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], passes: :ref:\`Array\<class_Array\>\`\[:ref:\`RDFramebufferPass\<class_RDFramebufferPass\>\`\], validate_with_format: :ref:\`int\<class_int\>\` = -1, view_count: :ref:\`int\<class_int\>\` = 1)
  :ref:\`int\<class_int\>\`                                        :ref:\`framebuffer_format_create\<class_RenderingDevice_method_framebuffer_format_create\>\`(attachments: :ref:\`Array\<class_Array\>\`\[:ref:\`RDAttachmentFormat\<class_RDAttachmentFormat\>\`\], view_count: :ref:\`int\<class_int\>\` = 1)
  :ref:\`int\<class_int\>\`                                        :ref:\`framebuffer_format_create_empty\<class_RenderingDevice_method_framebuffer_format_create_empty\>\`(samples: :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\` = 0)
  :ref:\`int\<class_int\>\`                                        :ref:\`framebuffer_format_create_multipass\<class_RenderingDevice_method_framebuffer_format_create_multipass\>\`(attachments: :ref:\`Array\<class_Array\>\`\[:ref:\`RDAttachmentFormat\<class_RDAttachmentFormat\>\`\], passes: :ref:\`Array\<class_Array\>\`\[:ref:\`RDFramebufferPass\<class_RDFramebufferPass\>\`\], view_count: :ref:\`int\<class_int\>\` = 1)
  :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`   :ref:\`framebuffer_format_get_texture_samples\<class_RenderingDevice_method_framebuffer_format_get_texture_samples\>\`(format: :ref:\`int\<class_int\>\`, render_pass: :ref:\`int\<class_int\>\` = 0)
  :ref:\`int\<class_int\>\`                                        :ref:\`framebuffer_get_format\<class_RenderingDevice_method_framebuffer_get_format\>\`(framebuffer: :ref:\`RID\<class_RID\>\`)
  :ref:\`bool\<class_bool\>\`                                      :ref:\`framebuffer_is_valid\<class_RenderingDevice_method_framebuffer_is_valid\>\`(framebuffer: :ref:\`RID\<class_RID\>\`) \|const\|
  \|void\|                                                         :ref:\`free_rid\<class_RenderingDevice_method_free_rid\>\`(rid: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                         :ref:\`full_barrier\<class_RenderingDevice_method_full_barrier\>\`()
  :ref:\`int\<class_int\>\`                                        :ref:\`get_captured_timestamp_cpu_time\<class_RenderingDevice_method_get_captured_timestamp_cpu_time\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_captured_timestamp_gpu_time\<class_RenderingDevice_method_get_captured_timestamp_gpu_time\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                  :ref:\`get_captured_timestamp_name\<class_RenderingDevice_method_get_captured_timestamp_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_captured_timestamps_count\<class_RenderingDevice_method_get_captured_timestamps_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_captured_timestamps_frame\<class_RenderingDevice_method_get_captured_timestamps_frame\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_device_allocation_count\<class_RenderingDevice_method_get_device_allocation_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_device_allocs_by_object_type\<class_RenderingDevice_method_get_device_allocs_by_object_type\>\`(type: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_device_memory_by_object_type\<class_RenderingDevice_method_get_device_memory_by_object_type\>\`(type: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                  :ref:\`get_device_name\<class_RenderingDevice_method_get_device_name\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                  :ref:\`get_device_pipeline_cache_uuid\<class_RenderingDevice_method_get_device_pipeline_cache_uuid\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_device_total_memory\<class_RenderingDevice_method_get_device_total_memory\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                  :ref:\`get_device_vendor_name\<class_RenderingDevice_method_get_device_vendor_name\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_driver_allocation_count\<class_RenderingDevice_method_get_driver_allocation_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_driver_allocs_by_object_type\<class_RenderingDevice_method_get_driver_allocs_by_object_type\>\`(type: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                  :ref:\`get_driver_and_device_memory_report\<class_RenderingDevice_method_get_driver_and_device_memory_report\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_driver_memory_by_object_type\<class_RenderingDevice_method_get_driver_memory_by_object_type\>\`(type: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_driver_resource\<class_RenderingDevice_method_get_driver_resource\>\`(resource: :ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`, rid: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                        :ref:\`get_driver_total_memory\<class_RenderingDevice_method_get_driver_total_memory\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_frame_delay\<class_RenderingDevice_method_get_frame_delay\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_memory_usage\<class_RenderingDevice_method_get_memory_usage\>\`(type: :ref:\`MemoryType\<enum_RenderingDevice_MemoryType\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                  :ref:\`get_perf_report\<class_RenderingDevice_method_get_perf_report\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                  :ref:\`get_tracked_object_name\<class_RenderingDevice_method_get_tracked_object_name\>\`(type_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_tracked_object_type_count\<class_RenderingDevice_method_get_tracked_object_type_count\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                      :ref:\`has_feature\<class_RenderingDevice_method_has_feature\>\`(feature: :ref:\`Features\<enum_RenderingDevice_Features\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                        :ref:\`index_array_create\<class_RenderingDevice_method_index_array_create\>\`(index_buffer: :ref:\`RID\<class_RID\>\`, index_offset: :ref:\`int\<class_int\>\`, index_count: :ref:\`int\<class_int\>\`)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`index_buffer_create\<class_RenderingDevice_method_index_buffer_create\>\`(size_indices: :ref:\`int\<class_int\>\`, format: :ref:\`IndexBufferFormat\<enum_RenderingDevice_IndexBufferFormat\>\`, data: :ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray(), use_restart_indices: :ref:\`bool\<class_bool\>\` = false, creation_bits: \|bitfield\|\[:ref:\`BufferCreationBits\<enum_RenderingDevice_BufferCreationBits\>\`\] = 0)
  :ref:\`int\<class_int\>\`                                        :ref:\`limit_get\<class_RenderingDevice_method_limit_get\>\`(limit: :ref:\`Limit\<enum_RenderingDevice_Limit\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                        :ref:\`render_pipeline_create\<class_RenderingDevice_method_render_pipeline_create\>\`(shader: :ref:\`RID\<class_RID\>\`, framebuffer_format: :ref:\`int\<class_int\>\`, vertex_format: :ref:\`int\<class_int\>\`, primitive: :ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`, rasterization_state: :ref:\`RDPipelineRasterizationState\<class_RDPipelineRasterizationState\>\`, multisample_state: :ref:\`RDPipelineMultisampleState\<class_RDPipelineMultisampleState\>\`, stencil_state: :ref:\`RDPipelineDepthStencilState\<class_RDPipelineDepthStencilState\>\`, color_blend_state: :ref:\`RDPipelineColorBlendState\<class_RDPipelineColorBlendState\>\`, dynamic_state_flags: \|bitfield\|\[:ref:\`PipelineDynamicStateFlags\<enum_RenderingDevice_PipelineDynamicStateFlags\>\`\] = 0, for_render_pass: :ref:\`int\<class_int\>\` = 0, specialization_constants: :ref:\`Array\<class_Array\>\`\[:ref:\`RDPipelineSpecializationConstant\<class_RDPipelineSpecializationConstant\>\`\] = \[\])
  :ref:\`bool\<class_bool\>\`                                      :ref:\`render_pipeline_is_valid\<class_RenderingDevice_method_render_pipeline_is_valid\>\`(render_pipeline: :ref:\`RID\<class_RID\>\`)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`sampler_create\<class_RenderingDevice_method_sampler_create\>\`(state: :ref:\`RDSamplerState\<class_RDSamplerState\>\`)
  :ref:\`bool\<class_bool\>\`                                      :ref:\`sampler_is_format_supported_for_filter\<class_RenderingDevice_method_sampler_is_format_supported_for_filter\>\`(format: :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`, sampler_filter: :ref:\`SamplerFilter\<enum_RenderingDevice_SamplerFilter\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`screen_get_framebuffer_format\<class_RenderingDevice_method_screen_get_framebuffer_format\>\`(screen: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`screen_get_height\<class_RenderingDevice_method_screen_get_height\>\`(screen: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`screen_get_width\<class_RenderingDevice_method_screen_get_width\>\`(screen: :ref:\`int\<class_int\>\` = 0) \|const\|
  \|void\|                                                         :ref:\`set_resource_name\<class_RenderingDevice_method_set_resource_name\>\`(id: :ref:\`RID\<class_RID\>\`, name: :ref:\`String\<class_String\>\`)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`                :ref:\`shader_compile_binary_from_spirv\<class_RenderingDevice_method_shader_compile_binary_from_spirv\>\`(spirv_data: :ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\`, name: :ref:\`String\<class_String\>\` = \"\")
  :ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\`                    :ref:\`shader_compile_spirv_from_source\<class_RenderingDevice_method_shader_compile_spirv_from_source\>\`(shader_source: :ref:\`RDShaderSource\<class_RDShaderSource\>\`, allow_cache: :ref:\`bool\<class_bool\>\` = true)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`shader_create_from_bytecode\<class_RenderingDevice_method_shader_create_from_bytecode\>\`(binary_data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, placeholder_rid: :ref:\`RID\<class_RID\>\` = RID())
  :ref:\`RID\<class_RID\>\`                                        :ref:\`shader_create_from_spirv\<class_RenderingDevice_method_shader_create_from_spirv\>\`(spirv_data: :ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\`, name: :ref:\`String\<class_String\>\` = \"\")
  :ref:\`RID\<class_RID\>\`                                        :ref:\`shader_create_placeholder\<class_RenderingDevice_method_shader_create_placeholder\>\`()
  :ref:\`int\<class_int\>\`                                        :ref:\`shader_get_vertex_input_attribute_mask\<class_RenderingDevice_method_shader_get_vertex_input_attribute_mask\>\`(shader: :ref:\`RID\<class_RID\>\`)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`storage_buffer_create\<class_RenderingDevice_method_storage_buffer_create\>\`(size_bytes: :ref:\`int\<class_int\>\`, data: :ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray(), usage: \|bitfield\|\[:ref:\`StorageBufferUsage\<enum_RenderingDevice_StorageBufferUsage\>\`\] = 0, creation_bits: \|bitfield\|\[:ref:\`BufferCreationBits\<enum_RenderingDevice_BufferCreationBits\>\`\] = 0)
  \|void\|                                                         :ref:\`submit\<class_RenderingDevice_method_submit\>\`()
  \|void\|                                                         :ref:\`sync\<class_RenderingDevice_method_sync\>\`()
  :ref:\`RID\<class_RID\>\`                                        :ref:\`texture_buffer_create\<class_RenderingDevice_method_texture_buffer_create\>\`(size_bytes: :ref:\`int\<class_int\>\`, format: :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`, data: :ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray())
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                       :ref:\`texture_clear\<class_RenderingDevice_method_texture_clear\>\`(texture: :ref:\`RID\<class_RID\>\`, color: :ref:\`Color\<class_Color\>\`, base_mipmap: :ref:\`int\<class_int\>\`, mipmap_count: :ref:\`int\<class_int\>\`, base_layer: :ref:\`int\<class_int\>\`, layer_count: :ref:\`int\<class_int\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                       :ref:\`texture_copy\<class_RenderingDevice_method_texture_copy\>\`(from_texture: :ref:\`RID\<class_RID\>\`, to_texture: :ref:\`RID\<class_RID\>\`, from_pos: :ref:\`Vector3\<class_Vector3\>\`, to_pos: :ref:\`Vector3\<class_Vector3\>\`, size: :ref:\`Vector3\<class_Vector3\>\`, src_mipmap: :ref:\`int\<class_int\>\`, dst_mipmap: :ref:\`int\<class_int\>\`, src_layer: :ref:\`int\<class_int\>\`, dst_layer: :ref:\`int\<class_int\>\`)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`texture_create\<class_RenderingDevice_method_texture_create\>\`(format: :ref:\`RDTextureFormat\<class_RDTextureFormat\>\`, view: :ref:\`RDTextureView\<class_RDTextureView\>\`, data: :ref:\`Array\<class_Array\>\`\[:ref:\`PackedByteArray\<class_PackedByteArray\>\`\] = \[\])
  :ref:\`RID\<class_RID\>\`                                        :ref:\`texture_create_from_extension\<class_RenderingDevice_method_texture_create_from_extension\>\`(type: :ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`, format: :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`, samples: :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`, usage_flags: \|bitfield\|\[:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`\], image: :ref:\`int\<class_int\>\`, width: :ref:\`int\<class_int\>\`, height: :ref:\`int\<class_int\>\`, depth: :ref:\`int\<class_int\>\`, layers: :ref:\`int\<class_int\>\`, mipmaps: :ref:\`int\<class_int\>\` = 1)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`texture_create_shared\<class_RenderingDevice_method_texture_create_shared\>\`(view: :ref:\`RDTextureView\<class_RDTextureView\>\`, with_texture: :ref:\`RID\<class_RID\>\`)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`texture_create_shared_from_slice\<class_RenderingDevice_method_texture_create_shared_from_slice\>\`(view: :ref:\`RDTextureView\<class_RDTextureView\>\`, with_texture: :ref:\`RID\<class_RID\>\`, layer: :ref:\`int\<class_int\>\`, mipmap: :ref:\`int\<class_int\>\`, mipmaps: :ref:\`int\<class_int\>\` = 1, slice_type: :ref:\`TextureSliceType\<enum_RenderingDevice_TextureSliceType\>\` = 0)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`                :ref:\`texture_get_data\<class_RenderingDevice_method_texture_get_data\>\`(texture: :ref:\`RID\<class_RID\>\`, layer: :ref:\`int\<class_int\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                       :ref:\`texture_get_data_async\<class_RenderingDevice_method_texture_get_data_async\>\`(texture: :ref:\`RID\<class_RID\>\`, layer: :ref:\`int\<class_int\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  :ref:\`RDTextureFormat\<class_RDTextureFormat\>\`                :ref:\`texture_get_format\<class_RenderingDevice_method_texture_get_format\>\`(texture: :ref:\`RID\<class_RID\>\`)
  :ref:\`int\<class_int\>\`                                        :ref:\`texture_get_native_handle\<class_RenderingDevice_method_texture_get_native_handle\>\`(texture: :ref:\`RID\<class_RID\>\`)
  :ref:\`bool\<class_bool\>\`                                      :ref:\`texture_is_discardable\<class_RenderingDevice_method_texture_is_discardable\>\`(texture: :ref:\`RID\<class_RID\>\`)
  :ref:\`bool\<class_bool\>\`                                      :ref:\`texture_is_format_supported_for_usage\<class_RenderingDevice_method_texture_is_format_supported_for_usage\>\`(format: :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`, usage_flags: \|bitfield\|\[:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`\]) \|const\|
  :ref:\`bool\<class_bool\>\`                                      :ref:\`texture_is_shared\<class_RenderingDevice_method_texture_is_shared\>\`(texture: :ref:\`RID\<class_RID\>\`)
  :ref:\`bool\<class_bool\>\`                                      :ref:\`texture_is_valid\<class_RenderingDevice_method_texture_is_valid\>\`(texture: :ref:\`RID\<class_RID\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                       :ref:\`texture_resolve_multisample\<class_RenderingDevice_method_texture_resolve_multisample\>\`(from_texture: :ref:\`RID\<class_RID\>\`, to_texture: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                         :ref:\`texture_set_discardable\<class_RenderingDevice_method_texture_set_discardable\>\`(texture: :ref:\`RID\<class_RID\>\`, discardable: :ref:\`bool\<class_bool\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                       :ref:\`texture_update\<class_RenderingDevice_method_texture_update\>\`(texture: :ref:\`RID\<class_RID\>\`, layer: :ref:\`int\<class_int\>\`, data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`uniform_buffer_create\<class_RenderingDevice_method_uniform_buffer_create\>\`(size_bytes: :ref:\`int\<class_int\>\`, data: :ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray(), creation_bits: \|bitfield\|\[:ref:\`BufferCreationBits\<enum_RenderingDevice_BufferCreationBits\>\`\] = 0)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`uniform_set_create\<class_RenderingDevice_method_uniform_set_create\>\`(uniforms: :ref:\`Array\<class_Array\>\`\[:ref:\`RDUniform\<class_RDUniform\>\`\], shader: :ref:\`RID\<class_RID\>\`, shader_set: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                                      :ref:\`uniform_set_is_valid\<class_RenderingDevice_method_uniform_set_is_valid\>\`(uniform_set: :ref:\`RID\<class_RID\>\`)
  :ref:\`RID\<class_RID\>\`                                        :ref:\`vertex_array_create\<class_RenderingDevice_method_vertex_array_create\>\`(vertex_count: :ref:\`int\<class_int\>\`, vertex_format: :ref:\`int\<class_int\>\`, src_buffers: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], offsets: :ref:\`PackedInt64Array\<class_PackedInt64Array\>\` = PackedInt64Array())
  :ref:\`RID\<class_RID\>\`                                        :ref:\`vertex_buffer_create\<class_RenderingDevice_method_vertex_buffer_create\>\`(size_bytes: :ref:\`int\<class_int\>\`, data: :ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray(), creation_bits: \|bitfield\|\[:ref:\`BufferCreationBits\<enum_RenderingDevice_BufferCreationBits\>\`\] = 0)
  :ref:\`int\<class_int\>\`                                        :ref:\`vertex_format_create\<class_RenderingDevice_method_vertex_format_create\>\`(vertex_descriptions: :ref:\`Array\<class_Array\>\`\[:ref:\`RDVertexAttribute\<class_RDVertexAttribute\>\`\])
  ---------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::::::::::::::::::::::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **DeviceType**: :ref:\`🔗\<enum_RenderingDevice_DeviceType\>\`

:ref:\`DeviceType\<enum_RenderingDevice_DeviceType\>\`
**DEVICE_TYPE_OTHER** = `0`{.docutils .literal}

Rendering device type does not match any of the other enum values or is
unknown.

:ref:\`DeviceType\<enum_RenderingDevice_DeviceType\>\`
**DEVICE_TYPE_INTEGRATED_GPU** = `1`{.docutils .literal}

Rendering device is an integrated GPU, which is typically *(but not
always)* slower than dedicated GPUs
(:ref:\`DEVICE_TYPE_DISCRETE_GPU\<class_RenderingDevice_constant_DEVICE_TYPE_DISCRETE_GPU\>\`).
On Android and iOS, the rendering device type is always considered to be
:ref:\`DEVICE_TYPE_INTEGRATED_GPU\<class_RenderingDevice_constant_DEVICE_TYPE_INTEGRATED_GPU\>\`.

:ref:\`DeviceType\<enum_RenderingDevice_DeviceType\>\`
**DEVICE_TYPE_DISCRETE_GPU** = `2`{.docutils .literal}

Rendering device is a dedicated GPU, which is typically *(but not
always)* faster than integrated GPUs
(:ref:\`DEVICE_TYPE_INTEGRATED_GPU\<class_RenderingDevice_constant_DEVICE_TYPE_INTEGRATED_GPU\>\`).

:ref:\`DeviceType\<enum_RenderingDevice_DeviceType\>\`
**DEVICE_TYPE_VIRTUAL_GPU** = `3`{.docutils .literal}

Rendering device is an emulated GPU in a virtual environment. This is
typically much slower than the host GPU, which means the expected
performance level on a dedicated GPU will be roughly equivalent to
:ref:\`DEVICE_TYPE_INTEGRATED_GPU\<class_RenderingDevice_constant_DEVICE_TYPE_INTEGRATED_GPU\>\`.
Virtual machine GPU passthrough (such as VFIO) will not report the
device type as
:ref:\`DEVICE_TYPE_VIRTUAL_GPU\<class_RenderingDevice_constant_DEVICE_TYPE_VIRTUAL_GPU\>\`.
Instead, the host GPU\'s device type will be reported as if the GPU was
not emulated.

:ref:\`DeviceType\<enum_RenderingDevice_DeviceType\>\`
**DEVICE_TYPE_CPU** = `4`{.docutils .literal}

Rendering device is provided by software emulation (such as Lavapipe or
[SwiftShader](https://github.com/google/swiftshader){.reference
.external}). This is the slowest kind of rendering device available;
it\'s typically much slower than
:ref:\`DEVICE_TYPE_INTEGRATED_GPU\<class_RenderingDevice_constant_DEVICE_TYPE_INTEGRATED_GPU\>\`.

:ref:\`DeviceType\<enum_RenderingDevice_DeviceType\>\`
**DEVICE_TYPE_MAX** = `5`{.docutils .literal}

Represents the size of the
:ref:\`DeviceType\<enum_RenderingDevice_DeviceType\>\` enum.

------------------------------------------------------------------------

enum **DriverResource**:
:ref:\`🔗\<enum_RenderingDevice_DriverResource\>\`

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_LOGICAL_DEVICE** = `0`{.docutils .literal}

Specific device object based on a physical device (`rid`{.docutils
.literal} parameter is ignored).

- Vulkan: Vulkan device driver resource (`VkDevice`{.docutils
  .literal}).
- D3D12: D3D12 device driver resource (`ID3D12Device`{.docutils
  .literal}).
- Metal: Metal device driver resource (`MTLDevice`{.docutils .literal}).

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_PHYSICAL_DEVICE** = `1`{.docutils .literal}

Physical device the specific logical device is based on (`rid`{.docutils
.literal} parameter is ignored).

- Vulkan: `VkPhysicalDevice`{.docutils .literal}.
- D3D12: `IDXGIAdapter`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_TOPMOST_OBJECT** = `2`{.docutils .literal}

Top-most graphics API entry object (`rid`{.docutils .literal} parameter
is ignored).

- Vulkan: `VkInstance`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_COMMAND_QUEUE** = `3`{.docutils .literal}

The main graphics-compute command queue (`rid`{.docutils .literal}
parameter is ignored).

- Vulkan: `VkQueue`{.docutils .literal}.
- D3D12: `ID3D12CommandQueue`{.docutils .literal}.
- Metal: `MTLCommandQueue`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_QUEUE_FAMILY** = `4`{.docutils .literal}

The specific family the main queue belongs to (`rid`{.docutils .literal}
parameter is ignored).

- Vulkan: The queue family index, a `uint32_t`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_TEXTURE** = `5`{.docutils .literal}

- Vulkan: `VkImage`{.docutils .literal}.
- D3D12: `ID3D12Resource`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_TEXTURE_VIEW** = `6`{.docutils .literal}

The view of an owned or shared texture.

- Vulkan: `VkImageView`{.docutils .literal}.
- D3D12: `ID3D12Resource`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_TEXTURE_DATA_FORMAT** = `7`{.docutils .literal}

The native id of the data format of the texture.

- Vulkan: `VkFormat`{.docutils .literal}.
- D3D12: `DXGI_FORMAT`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_SAMPLER** = `8`{.docutils .literal}

- Vulkan: `VkSampler`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_UNIFORM_SET** = `9`{.docutils .literal}

- Vulkan: `VkDescriptorSet`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_BUFFER** = `10`{.docutils .literal}

Buffer of any kind of (storage, vertex, etc.).

- Vulkan: `VkBuffer`{.docutils .literal}.
- D3D12: `ID3D12Resource`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_COMPUTE_PIPELINE** = `11`{.docutils .literal}

- Vulkan: `VkPipeline`{.docutils .literal}.
- Metal: `MTLComputePipelineState`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_RENDER_PIPELINE** = `12`{.docutils .literal}

- Vulkan: `VkPipeline`{.docutils .literal}.
- Metal: `MTLRenderPipelineState`{.docutils .literal}.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_DEVICE** = `0`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_LOGICAL_DEVICE\<class_RenderingDevice_constant_DRIVER_RESOURCE_LOGICAL_DEVICE\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_PHYSICAL_DEVICE** = `1`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_PHYSICAL_DEVICE\<class_RenderingDevice_constant_DRIVER_RESOURCE_PHYSICAL_DEVICE\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_INSTANCE** = `2`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_TOPMOST_OBJECT\<class_RenderingDevice_constant_DRIVER_RESOURCE_TOPMOST_OBJECT\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_QUEUE** = `3`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_COMMAND_QUEUE\<class_RenderingDevice_constant_DRIVER_RESOURCE_COMMAND_QUEUE\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_QUEUE_FAMILY_INDEX** = `4`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_QUEUE_FAMILY\<class_RenderingDevice_constant_DRIVER_RESOURCE_QUEUE_FAMILY\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_IMAGE** = `5`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_TEXTURE\<class_RenderingDevice_constant_DRIVER_RESOURCE_TEXTURE\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_IMAGE_VIEW** = `6`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_TEXTURE_VIEW\<class_RenderingDevice_constant_DRIVER_RESOURCE_TEXTURE_VIEW\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_IMAGE_NATIVE_TEXTURE_FORMAT** = `7`{.docutils
.literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_TEXTURE_DATA_FORMAT\<class_RenderingDevice_constant_DRIVER_RESOURCE_TEXTURE_DATA_FORMAT\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_SAMPLER** = `8`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_SAMPLER\<class_RenderingDevice_constant_DRIVER_RESOURCE_SAMPLER\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_DESCRIPTOR_SET** = `9`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_UNIFORM_SET\<class_RenderingDevice_constant_DRIVER_RESOURCE_UNIFORM_SET\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_BUFFER** = `10`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_BUFFER\<class_RenderingDevice_constant_DRIVER_RESOURCE_BUFFER\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_COMPUTE_PIPELINE** = `11`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_COMPUTE_PIPELINE\<class_RenderingDevice_constant_DRIVER_RESOURCE_COMPUTE_PIPELINE\>\`
instead.

:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`
**DRIVER_RESOURCE_VULKAN_RENDER_PIPELINE** = `12`{.docutils .literal}

**Deprecated:** Use
:ref:\`DRIVER_RESOURCE_RENDER_PIPELINE\<class_RenderingDevice_constant_DRIVER_RESOURCE_RENDER_PIPELINE\>\`
instead.

------------------------------------------------------------------------

enum **DataFormat**: :ref:\`🔗\<enum_RenderingDevice_DataFormat\>\`

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R4G4_UNORM_PACK8** = `0`{.docutils .literal}

4-bit-per-channel red/green channel data format, packed into 8 bits.
Values are in the `[0.0, 1.0]`{.docutils .literal} range.

**Note:** More information on all data formats can be found on the
[Identification of
formats](https://registry.khronos.org/vulkan/specs/1.1/html/vkspec.html#_identification_of_formats){.reference
.external} section of the Vulkan specification, as well as the
[VkFormat](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkFormat.html){.reference
.external} enum.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R4G4B4A4_UNORM_PACK16** = `1`{.docutils .literal}

4-bit-per-channel red/green/blue/alpha channel data format, packed into
16 bits. Values are in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B4G4R4A4_UNORM_PACK16** = `2`{.docutils .literal}

4-bit-per-channel blue/green/red/alpha channel data format, packed into
16 bits. Values are in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R5G6B5_UNORM_PACK16** = `3`{.docutils .literal}

Red/green/blue channel data format with 5 bits of red, 6 bits of green
and 5 bits of blue, packed into 16 bits. Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B5G6R5_UNORM_PACK16** = `4`{.docutils .literal}

Blue/green/red channel data format with 5 bits of blue, 6 bits of green
and 5 bits of red, packed into 16 bits. Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R5G5B5A1_UNORM_PACK16** = `5`{.docutils .literal}

Red/green/blue/alpha channel data format with 5 bits of red, 6 bits of
green, 5 bits of blue and 1 bit of alpha, packed into 16 bits. Values
are in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B5G5R5A1_UNORM_PACK16** = `6`{.docutils .literal}

Blue/green/red/alpha channel data format with 5 bits of blue, 6 bits of
green, 5 bits of red and 1 bit of alpha, packed into 16 bits. Values are
in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A1R5G5B5_UNORM_PACK16** = `7`{.docutils .literal}

Alpha/red/green/blue channel data format with 1 bit of alpha, 5 bits of
red, 6 bits of green and 5 bits of blue, packed into 16 bits. Values are
in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8_UNORM** = `8`{.docutils .literal}

8-bit-per-channel unsigned floating-point red channel data format with
normalized value. Values are in the `[0.0, 1.0]`{.docutils .literal}
range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8_SNORM** = `9`{.docutils .literal}

8-bit-per-channel signed floating-point red channel data format with
normalized value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8_USCALED** = `10`{.docutils .literal}

8-bit-per-channel unsigned floating-point red channel data format with
scaled value (value is converted from integer to float). Values are in
the `[0.0, 255.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8_SSCALED** = `11`{.docutils .literal}

8-bit-per-channel signed floating-point red channel data format with
scaled value (value is converted from integer to float). Values are in
the [`[-127.0,`{.docutils .literal}](.pre)` 127.0]`{.docutils .literal}
range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8_UINT** = `12`{.docutils .literal}

8-bit-per-channel unsigned integer red channel data format. Values are
in the `[0, 255]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8_SINT** = `13`{.docutils .literal}

8-bit-per-channel signed integer red channel data format. Values are in
the [`[-127,`{.docutils .literal}](.pre)` 127]`{.docutils .literal}
range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8_SRGB** = `14`{.docutils .literal}

8-bit-per-channel unsigned floating-point red channel data format with
normalized value and nonlinear sRGB encoding. Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8_UNORM** = `15`{.docutils .literal}

8-bit-per-channel unsigned floating-point red/green channel data format
with normalized value. Values are in the `[0.0, 1.0]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8_SNORM** = `16`{.docutils .literal}

8-bit-per-channel signed floating-point red/green channel data format
with normalized value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8_USCALED** = `17`{.docutils .literal}

8-bit-per-channel unsigned floating-point red/green channel data format
with scaled value (value is converted from integer to float). Values are
in the `[0.0, 255.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8_SSCALED** = `18`{.docutils .literal}

8-bit-per-channel signed floating-point red/green channel data format
with scaled value (value is converted from integer to float). Values are
in the [`[-127.0,`{.docutils .literal}](.pre)` 127.0]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8_UINT** = `19`{.docutils .literal}

8-bit-per-channel unsigned integer red/green channel data format. Values
are in the `[0, 255]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8_SINT** = `20`{.docutils .literal}

8-bit-per-channel signed integer red/green channel data format. Values
are in the [`[-127,`{.docutils .literal}](.pre)` 127]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8_SRGB** = `21`{.docutils .literal}

8-bit-per-channel unsigned floating-point red/green channel data format
with normalized value and nonlinear sRGB encoding. Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8_UNORM** = `22`{.docutils .literal}

8-bit-per-channel unsigned floating-point red/green/blue channel data
format with normalized value. Values are in the `[0.0, 1.0]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8_SNORM** = `23`{.docutils .literal}

8-bit-per-channel signed floating-point red/green/blue channel data
format with normalized value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8_USCALED** = `24`{.docutils .literal}

8-bit-per-channel unsigned floating-point red/green/blue channel data
format with scaled value (value is converted from integer to float).
Values are in the `[0.0, 255.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8_SSCALED** = `25`{.docutils .literal}

8-bit-per-channel signed floating-point red/green/blue channel data
format with scaled value (value is converted from integer to float).
Values are in the [`[-127.0,`{.docutils
.literal}](.pre)` 127.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8_UINT** = `26`{.docutils .literal}

8-bit-per-channel unsigned integer red/green/blue channel data format.
Values are in the `[0, 255]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8_SINT** = `27`{.docutils .literal}

8-bit-per-channel signed integer red/green/blue channel data format.
Values are in the [`[-127,`{.docutils .literal}](.pre)` 127]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8_SRGB** = `28`{.docutils .literal}

8-bit-per-channel unsigned floating-point red/green/blue channel data
format with normalized value and nonlinear sRGB encoding. Values are in
the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8_UNORM** = `29`{.docutils .literal}

8-bit-per-channel unsigned floating-point blue/green/red channel data
format with normalized value. Values are in the `[0.0, 1.0]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8_SNORM** = `30`{.docutils .literal}

8-bit-per-channel signed floating-point blue/green/red channel data
format with normalized value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8_USCALED** = `31`{.docutils .literal}

8-bit-per-channel unsigned floating-point blue/green/red channel data
format with scaled value (value is converted from integer to float).
Values are in the `[0.0, 255.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8_SSCALED** = `32`{.docutils .literal}

8-bit-per-channel signed floating-point blue/green/red channel data
format with scaled value (value is converted from integer to float).
Values are in the [`[-127.0,`{.docutils
.literal}](.pre)` 127.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8_UINT** = `33`{.docutils .literal}

8-bit-per-channel unsigned integer blue/green/red channel data format.
Values are in the `[0, 255]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8_SINT** = `34`{.docutils .literal}

8-bit-per-channel signed integer blue/green/red channel data format.
Values are in the [`[-127,`{.docutils .literal}](.pre)` 127]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8_SRGB** = `35`{.docutils .literal}

8-bit-per-channel unsigned floating-point blue/green/red data format
with normalized value and nonlinear sRGB encoding. Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8A8_UNORM** = `36`{.docutils .literal}

8-bit-per-channel unsigned floating-point red/green/blue/alpha channel
data format with normalized value. Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8A8_SNORM** = `37`{.docutils .literal}

8-bit-per-channel signed floating-point red/green/blue/alpha channel
data format with normalized value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8A8_USCALED** = `38`{.docutils .literal}

8-bit-per-channel unsigned floating-point red/green/blue/alpha channel
data format with scaled value (value is converted from integer to
float). Values are in the `[0.0, 255.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8A8_SSCALED** = `39`{.docutils .literal}

8-bit-per-channel signed floating-point red/green/blue/alpha channel
data format with scaled value (value is converted from integer to
float). Values are in the [`[-127.0,`{.docutils
.literal}](.pre)` 127.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8A8_UINT** = `40`{.docutils .literal}

8-bit-per-channel unsigned integer red/green/blue/alpha channel data
format. Values are in the `[0, 255]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8A8_SINT** = `41`{.docutils .literal}

8-bit-per-channel signed integer red/green/blue/alpha channel data
format. Values are in the [`[-127,`{.docutils
.literal}](.pre)` 127]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R8G8B8A8_SRGB** = `42`{.docutils .literal}

8-bit-per-channel unsigned floating-point red/green/blue/alpha channel
data format with normalized value and nonlinear sRGB encoding. Values
are in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8A8_UNORM** = `43`{.docutils .literal}

8-bit-per-channel unsigned floating-point blue/green/red/alpha channel
data format with normalized value. Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8A8_SNORM** = `44`{.docutils .literal}

8-bit-per-channel signed floating-point blue/green/red/alpha channel
data format with normalized value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8A8_USCALED** = `45`{.docutils .literal}

8-bit-per-channel unsigned floating-point blue/green/red/alpha channel
data format with scaled value (value is converted from integer to
float). Values are in the `[0.0, 255.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8A8_SSCALED** = `46`{.docutils .literal}

8-bit-per-channel signed floating-point blue/green/red/alpha channel
data format with scaled value (value is converted from integer to
float). Values are in the [`[-127.0,`{.docutils
.literal}](.pre)` 127.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8A8_UINT** = `47`{.docutils .literal}

8-bit-per-channel unsigned integer blue/green/red/alpha channel data
format. Values are in the `[0, 255]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8A8_SINT** = `48`{.docutils .literal}

8-bit-per-channel signed integer blue/green/red/alpha channel data
format. Values are in the [`[-127,`{.docutils
.literal}](.pre)` 127]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8A8_SRGB** = `49`{.docutils .literal}

8-bit-per-channel unsigned floating-point blue/green/red/alpha channel
data format with normalized value and nonlinear sRGB encoding. Values
are in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A8B8G8R8_UNORM_PACK32** = `50`{.docutils .literal}

8-bit-per-channel unsigned floating-point alpha/red/green/blue channel
data format with normalized value, packed in 32 bits. Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A8B8G8R8_SNORM_PACK32** = `51`{.docutils .literal}

8-bit-per-channel signed floating-point alpha/red/green/blue channel
data format with normalized value, packed in 32 bits. Values are in the
[`[-1.0,`{.docutils .literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A8B8G8R8_USCALED_PACK32** = `52`{.docutils .literal}

8-bit-per-channel unsigned floating-point alpha/red/green/blue channel
data format with scaled value (value is converted from integer to
float), packed in 32 bits. Values are in the `[0.0, 255.0]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A8B8G8R8_SSCALED_PACK32** = `53`{.docutils .literal}

8-bit-per-channel signed floating-point alpha/red/green/blue channel
data format with scaled value (value is converted from integer to
float), packed in 32 bits. Values are in the [`[-127.0,`{.docutils
.literal}](.pre)` 127.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A8B8G8R8_UINT_PACK32** = `54`{.docutils .literal}

8-bit-per-channel unsigned integer alpha/red/green/blue channel data
format, packed in 32 bits. Values are in the `[0, 255]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A8B8G8R8_SINT_PACK32** = `55`{.docutils .literal}

8-bit-per-channel signed integer alpha/red/green/blue channel data
format, packed in 32 bits. Values are in the [`[-127,`{.docutils
.literal}](.pre)` 127]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A8B8G8R8_SRGB_PACK32** = `56`{.docutils .literal}

8-bit-per-channel unsigned floating-point alpha/red/green/blue channel
data format with normalized value and nonlinear sRGB encoding, packed in
32 bits. Values are in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2R10G10B10_UNORM_PACK32** = `57`{.docutils .literal}

Unsigned floating-point alpha/red/green/blue channel data format with
normalized value, packed in 32 bits. Format contains 2 bits of alpha, 10
bits of red, 10 bits of green and 10 bits of blue. Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2R10G10B10_SNORM_PACK32** = `58`{.docutils .literal}

Signed floating-point alpha/red/green/blue channel data format with
normalized value, packed in 32 bits. Format contains 2 bits of alpha, 10
bits of red, 10 bits of green and 10 bits of blue. Values are in the
[`[-1.0,`{.docutils .literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2R10G10B10_USCALED_PACK32** = `59`{.docutils .literal}

Unsigned floating-point alpha/red/green/blue channel data format with
normalized value, packed in 32 bits. Format contains 2 bits of alpha, 10
bits of red, 10 bits of green and 10 bits of blue. Values are in the
`[0.0, 1023.0]`{.docutils .literal} range for red/green/blue and
`[0.0, 3.0]`{.docutils .literal} for alpha.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2R10G10B10_SSCALED_PACK32** = `60`{.docutils .literal}

Signed floating-point alpha/red/green/blue channel data format with
normalized value, packed in 32 bits. Format contains 2 bits of alpha, 10
bits of red, 10 bits of green and 10 bits of blue. Values are in the
[`[-511.0,`{.docutils .literal}](.pre)` 511.0]`{.docutils .literal}
range for red/green/blue and [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} for alpha.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2R10G10B10_UINT_PACK32** = `61`{.docutils .literal}

Unsigned integer alpha/red/green/blue channel data format with
normalized value, packed in 32 bits. Format contains 2 bits of alpha, 10
bits of red, 10 bits of green and 10 bits of blue. Values are in the
`[0, 1023]`{.docutils .literal} range for red/green/blue and
`[0, 3]`{.docutils .literal} for alpha.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2R10G10B10_SINT_PACK32** = `62`{.docutils .literal}

Signed integer alpha/red/green/blue channel data format with normalized
value, packed in 32 bits. Format contains 2 bits of alpha, 10 bits of
red, 10 bits of green and 10 bits of blue. Values are in the
[`[-511,`{.docutils .literal}](.pre)` 511]`{.docutils .literal} range
for red/green/blue and [`[-1,`{.docutils .literal}](.pre)` 1]`{.docutils
.literal} for alpha.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2B10G10R10_UNORM_PACK32** = `63`{.docutils .literal}

Unsigned floating-point alpha/blue/green/red channel data format with
normalized value, packed in 32 bits. Format contains 2 bits of alpha, 10
bits of blue, 10 bits of green and 10 bits of red. Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2B10G10R10_SNORM_PACK32** = `64`{.docutils .literal}

Signed floating-point alpha/blue/green/red channel data format with
normalized value, packed in 32 bits. Format contains 2 bits of alpha, 10
bits of blue, 10 bits of green and 10 bits of red. Values are in the
[`[-1.0,`{.docutils .literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2B10G10R10_USCALED_PACK32** = `65`{.docutils .literal}

Unsigned floating-point alpha/blue/green/red channel data format with
normalized value, packed in 32 bits. Format contains 2 bits of alpha, 10
bits of blue, 10 bits of green and 10 bits of red. Values are in the
`[0.0, 1023.0]`{.docutils .literal} range for blue/green/red and
`[0.0, 3.0]`{.docutils .literal} for alpha.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2B10G10R10_SSCALED_PACK32** = `66`{.docutils .literal}

Signed floating-point alpha/blue/green/red channel data format with
normalized value, packed in 32 bits. Format contains 2 bits of alpha, 10
bits of blue, 10 bits of green and 10 bits of red. Values are in the
[`[-511.0,`{.docutils .literal}](.pre)` 511.0]`{.docutils .literal}
range for blue/green/red and [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} for alpha.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2B10G10R10_UINT_PACK32** = `67`{.docutils .literal}

Unsigned integer alpha/blue/green/red channel data format with
normalized value, packed in 32 bits. Format contains 2 bits of alpha, 10
bits of blue, 10 bits of green and 10 bits of red. Values are in the
`[0, 1023]`{.docutils .literal} range for blue/green/red and
`[0, 3]`{.docutils .literal} for alpha.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_A2B10G10R10_SINT_PACK32** = `68`{.docutils .literal}

Signed integer alpha/blue/green/red channel data format with normalized
value, packed in 32 bits. Format contains 2 bits of alpha, 10 bits of
blue, 10 bits of green and 10 bits of red. Values are in the
[`[-511,`{.docutils .literal}](.pre)` 511]`{.docutils .literal} range
for blue/green/red and [`[-1,`{.docutils .literal}](.pre)` 1]`{.docutils
.literal} for alpha.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16_UNORM** = `69`{.docutils .literal}

16-bit-per-channel unsigned floating-point red channel data format with
normalized value. Values are in the `[0.0, 1.0]`{.docutils .literal}
range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16_SNORM** = `70`{.docutils .literal}

16-bit-per-channel signed floating-point red channel data format with
normalized value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16_USCALED** = `71`{.docutils .literal}

16-bit-per-channel unsigned floating-point red channel data format with
scaled value (value is converted from integer to float). Values are in
the `[0.0, 65535.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16_SSCALED** = `72`{.docutils .literal}

16-bit-per-channel signed floating-point red channel data format with
scaled value (value is converted from integer to float). Values are in
the [`[-32767.0,`{.docutils .literal}](.pre)` 32767.0]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16_UINT** = `73`{.docutils .literal}

16-bit-per-channel unsigned integer red channel data format. Values are
in the `[0.0, 65535]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16_SINT** = `74`{.docutils .literal}

16-bit-per-channel signed integer red channel data format. Values are in
the [`[-32767,`{.docutils .literal}](.pre)` 32767]`{.docutils .literal}
range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16_SFLOAT** = `75`{.docutils .literal}

16-bit-per-channel signed floating-point red channel data format with
the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16_UNORM** = `76`{.docutils .literal}

16-bit-per-channel unsigned floating-point red/green channel data format
with normalized value. Values are in the `[0.0, 1.0]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16_SNORM** = `77`{.docutils .literal}

16-bit-per-channel signed floating-point red/green channel data format
with normalized value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16_USCALED** = `78`{.docutils .literal}

16-bit-per-channel unsigned floating-point red/green channel data format
with scaled value (value is converted from integer to float). Values are
in the `[0.0, 65535.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16_SSCALED** = `79`{.docutils .literal}

16-bit-per-channel signed floating-point red/green channel data format
with scaled value (value is converted from integer to float). Values are
in the [`[-32767.0,`{.docutils .literal}](.pre)` 32767.0]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16_UINT** = `80`{.docutils .literal}

16-bit-per-channel unsigned integer red/green channel data format.
Values are in the `[0.0, 65535]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16_SINT** = `81`{.docutils .literal}

16-bit-per-channel signed integer red/green channel data format. Values
are in the [`[-32767,`{.docutils .literal}](.pre)` 32767]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16_SFLOAT** = `82`{.docutils .literal}

16-bit-per-channel signed floating-point red/green channel data format
with the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16_UNORM** = `83`{.docutils .literal}

16-bit-per-channel unsigned floating-point red/green/blue channel data
format with normalized value. Values are in the `[0.0, 1.0]`{.docutils
.literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16_SNORM** = `84`{.docutils .literal}

16-bit-per-channel signed floating-point red/green/blue channel data
format with normalized value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16_USCALED** = `85`{.docutils .literal}

16-bit-per-channel unsigned floating-point red/green/blue channel data
format with scaled value (value is converted from integer to float).
Values are in the `[0.0, 65535.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16_SSCALED** = `86`{.docutils .literal}

16-bit-per-channel signed floating-point red/green/blue channel data
format with scaled value (value is converted from integer to float).
Values are in the [`[-32767.0,`{.docutils
.literal}](.pre)` 32767.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16_UINT** = `87`{.docutils .literal}

16-bit-per-channel unsigned integer red/green/blue channel data format.
Values are in the `[0.0, 65535]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16_SINT** = `88`{.docutils .literal}

16-bit-per-channel signed integer red/green/blue channel data format.
Values are in the [`[-32767,`{.docutils
.literal}](.pre)` 32767]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16_SFLOAT** = `89`{.docutils .literal}

16-bit-per-channel signed floating-point red/green/blue channel data
format with the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16A16_UNORM** = `90`{.docutils .literal}

16-bit-per-channel unsigned floating-point red/green/blue/alpha channel
data format with normalized value. Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16A16_SNORM** = `91`{.docutils .literal}

16-bit-per-channel signed floating-point red/green/blue/alpha channel
data format with normalized value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16A16_USCALED** = `92`{.docutils .literal}

16-bit-per-channel unsigned floating-point red/green/blue/alpha channel
data format with scaled value (value is converted from integer to
float). Values are in the `[0.0, 65535.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16A16_SSCALED** = `93`{.docutils .literal}

16-bit-per-channel signed floating-point red/green/blue/alpha channel
data format with scaled value (value is converted from integer to
float). Values are in the [`[-32767.0,`{.docutils
.literal}](.pre)` 32767.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16A16_UINT** = `94`{.docutils .literal}

16-bit-per-channel unsigned integer red/green/blue/alpha channel data
format. Values are in the `[0.0, 65535]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16A16_SINT** = `95`{.docutils .literal}

16-bit-per-channel signed integer red/green/blue/alpha channel data
format. Values are in the [`[-32767,`{.docutils
.literal}](.pre)` 32767]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R16G16B16A16_SFLOAT** = `96`{.docutils .literal}

16-bit-per-channel signed floating-point red/green/blue/alpha channel
data format with the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32_UINT** = `97`{.docutils .literal}

32-bit-per-channel unsigned integer red channel data format. Values are
in the `[0, 2^32 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32_SINT** = `98`{.docutils .literal}

32-bit-per-channel signed integer red channel data format. Values are in
the `[2^31 + 1, 2^31 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32_SFLOAT** = `99`{.docutils .literal}

32-bit-per-channel signed floating-point red channel data format with
the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32G32_UINT** = `100`{.docutils .literal}

32-bit-per-channel unsigned integer red/green channel data format.
Values are in the `[0, 2^32 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32G32_SINT** = `101`{.docutils .literal}

32-bit-per-channel signed integer red/green channel data format. Values
are in the `[2^31 + 1, 2^31 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32G32_SFLOAT** = `102`{.docutils .literal}

32-bit-per-channel signed floating-point red/green channel data format
with the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32G32B32_UINT** = `103`{.docutils .literal}

32-bit-per-channel unsigned integer red/green/blue channel data format.
Values are in the `[0, 2^32 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32G32B32_SINT** = `104`{.docutils .literal}

32-bit-per-channel signed integer red/green/blue channel data format.
Values are in the `[2^31 + 1, 2^31 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32G32B32_SFLOAT** = `105`{.docutils .literal}

32-bit-per-channel signed floating-point red/green/blue channel data
format with the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32G32B32A32_UINT** = `106`{.docutils .literal}

32-bit-per-channel unsigned integer red/green/blue/alpha channel data
format. Values are in the `[0, 2^32 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32G32B32A32_SINT** = `107`{.docutils .literal}

32-bit-per-channel signed integer red/green/blue/alpha channel data
format. Values are in the `[2^31 + 1, 2^31 - 1]`{.docutils .literal}
range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R32G32B32A32_SFLOAT** = `108`{.docutils .literal}

32-bit-per-channel signed floating-point red/green/blue/alpha channel
data format with the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64_UINT** = `109`{.docutils .literal}

64-bit-per-channel unsigned integer red channel data format. Values are
in the `[0, 2^64 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64_SINT** = `110`{.docutils .literal}

64-bit-per-channel signed integer red channel data format. Values are in
the `[2^63 + 1, 2^63 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64_SFLOAT** = `111`{.docutils .literal}

64-bit-per-channel signed floating-point red channel data format with
the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64G64_UINT** = `112`{.docutils .literal}

64-bit-per-channel unsigned integer red/green channel data format.
Values are in the `[0, 2^64 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64G64_SINT** = `113`{.docutils .literal}

64-bit-per-channel signed integer red/green channel data format. Values
are in the `[2^63 + 1, 2^63 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64G64_SFLOAT** = `114`{.docutils .literal}

64-bit-per-channel signed floating-point red/green channel data format
with the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64G64B64_UINT** = `115`{.docutils .literal}

64-bit-per-channel unsigned integer red/green/blue channel data format.
Values are in the `[0, 2^64 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64G64B64_SINT** = `116`{.docutils .literal}

64-bit-per-channel signed integer red/green/blue channel data format.
Values are in the `[2^63 + 1, 2^63 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64G64B64_SFLOAT** = `117`{.docutils .literal}

64-bit-per-channel signed floating-point red/green/blue channel data
format with the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64G64B64A64_UINT** = `118`{.docutils .literal}

64-bit-per-channel unsigned integer red/green/blue/alpha channel data
format. Values are in the `[0, 2^64 - 1]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64G64B64A64_SINT** = `119`{.docutils .literal}

64-bit-per-channel signed integer red/green/blue/alpha channel data
format. Values are in the `[2^63 + 1, 2^63 - 1]`{.docutils .literal}
range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R64G64B64A64_SFLOAT** = `120`{.docutils .literal}

64-bit-per-channel signed floating-point red/green/blue/alpha channel
data format with the value stored as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B10G11R11_UFLOAT_PACK32** = `121`{.docutils .literal}

Unsigned floating-point blue/green/red data format with the value stored
as-is, packed in 32 bits. The format\'s precision is 10 bits of blue
channel, 11 bits of green channel and 11 bits of red channel.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_E5B9G9R9_UFLOAT_PACK32** = `122`{.docutils .literal}

Unsigned floating-point exposure/blue/green/red data format with the
value stored as-is, packed in 32 bits. The format\'s precision is 5 bits
of exposure, 9 bits of blue channel, 9 bits of green channel and 9 bits
of red channel.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_D16_UNORM** = `123`{.docutils .literal}

16-bit unsigned floating-point depth data format with normalized value.
Values are in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_X8_D24_UNORM_PACK32** = `124`{.docutils .literal}

24-bit unsigned floating-point depth data format with normalized value,
plus 8 unused bits, packed in 32 bits. Values for depth are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_D32_SFLOAT** = `125`{.docutils .literal}

32-bit signed floating-point depth data format with the value stored
as-is.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_S8_UINT** = `126`{.docutils .literal}

8-bit unsigned integer stencil data format.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_D16_UNORM_S8_UINT** = `127`{.docutils .literal}

16-bit unsigned floating-point depth data format with normalized value,
plus 8 bits of stencil in unsigned integer format. Values for depth are
in the `[0.0, 1.0]`{.docutils .literal} range. Values for stencil are in
the `[0, 255]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_D24_UNORM_S8_UINT** = `128`{.docutils .literal}

24-bit unsigned floating-point depth data format with normalized value,
plus 8 bits of stencil in unsigned integer format. Values for depth are
in the `[0.0, 1.0]`{.docutils .literal} range. Values for stencil are in
the `[0, 255]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_D32_SFLOAT_S8_UINT** = `129`{.docutils .literal}

32-bit signed floating-point depth data format with the value stored
as-is, plus 8 bits of stencil in unsigned integer format. Values for
stencil are in the `[0, 255]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC1_RGB_UNORM_BLOCK** = `130`{.docutils .literal}

VRAM-compressed unsigned red/green/blue channel data format with
normalized value. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. The format\'s precision is 5 bits of red channel, 6 bits of green
channel and 5 bits of blue channel. Using BC1 texture compression (also
known as S3TC DXT1).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC1_RGB_SRGB_BLOCK** = `131`{.docutils .literal}

VRAM-compressed unsigned red/green/blue channel data format with
normalized value and nonlinear sRGB encoding. Values are in the
`[0.0, 1.0]`{.docutils .literal} range. The format\'s precision is 5
bits of red channel, 6 bits of green channel, and 5 bits of blue
channel. Using BC1 texture compression (also known as S3TC DXT1).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC1_RGBA_UNORM_BLOCK** = `132`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. The format\'s precision is 5 bits of red channel, 6 bits of green
channel, 5 bits of blue channel and 1 bit of alpha channel. Using BC1
texture compression (also known as S3TC DXT1).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC1_RGBA_SRGB_BLOCK** = `133`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value and nonlinear sRGB encoding. Values are in the
`[0.0, 1.0]`{.docutils .literal} range. The format\'s precision is 5
bits of red channel, 6 bits of green channel, 5 bits of blue channel,
and 1 bit of alpha channel. Using BC1 texture compression (also known as
S3TC DXT1).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC2_UNORM_BLOCK** = `134`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. The format\'s precision is 5 bits of red channel, 6 bits of green
channel, 5 bits of blue channel and 4 bits of alpha channel. Using BC2
texture compression (also known as S3TC DXT3).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC2_SRGB_BLOCK** = `135`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value and nonlinear sRGB encoding. Values are in the
`[0.0, 1.0]`{.docutils .literal} range. The format\'s precision is 5
bits of red channel, 6 bits of green channel, 5 bits of blue channel,
and 4 bits of alpha channel. Using BC2 texture compression (also known
as S3TC DXT3).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC3_UNORM_BLOCK** = `136`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. The format\'s precision is 5 bits of red channel, 6 bits of green
channel, 5 bits of blue channel and 8 bits of alpha channel. Using BC3
texture compression (also known as S3TC DXT5).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC3_SRGB_BLOCK** = `137`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value and nonlinear sRGB encoding. Values are in the
`[0.0, 1.0]`{.docutils .literal} range. The format\'s precision is 5
bits of red channel, 6 bits of green channel, 5 bits of blue channel,
and 8 bits of alpha channel. Using BC3 texture compression (also known
as S3TC DXT5).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC4_UNORM_BLOCK** = `138`{.docutils .literal}

VRAM-compressed unsigned red channel data format with normalized value.
Values are in the `[0.0, 1.0]`{.docutils .literal} range. The format\'s
precision is 8 bits of red channel. Using BC4 texture compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC4_SNORM_BLOCK** = `139`{.docutils .literal}

VRAM-compressed signed red channel data format with normalized value.
Values are in the [`[-1.0,`{.docutils .literal}](.pre)` 1.0]`{.docutils
.literal} range. The format\'s precision is 8 bits of red channel. Using
BC4 texture compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC5_UNORM_BLOCK** = `140`{.docutils .literal}

VRAM-compressed unsigned red/green channel data format with normalized
value. Values are in the `[0.0, 1.0]`{.docutils .literal} range. The
format\'s precision is 8 bits of red channel and 8 bits of green
channel. Using BC5 texture compression (also known as S3TC RGTC).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC5_SNORM_BLOCK** = `141`{.docutils .literal}

VRAM-compressed signed red/green channel data format with normalized
value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range. The format\'s
precision is 8 bits of red channel and 8 bits of green channel. Using
BC5 texture compression (also known as S3TC RGTC).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC6H_UFLOAT_BLOCK** = `142`{.docutils .literal}

VRAM-compressed unsigned red/green/blue channel data format with the
floating-point value stored as-is. The format\'s precision is between 10
and 13 bits for the red/green/blue channels. Using BC6H texture
compression (also known as BPTC HDR).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC6H_SFLOAT_BLOCK** = `143`{.docutils .literal}

VRAM-compressed signed red/green/blue channel data format with the
floating-point value stored as-is. The format\'s precision is between 10
and 13 bits for the red/green/blue channels. Using BC6H texture
compression (also known as BPTC HDR).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC7_UNORM_BLOCK** = `144`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. The format\'s precision is between 4 and 7 bits for the
red/green/blue channels and between 0 and 8 bits for the alpha channel.
Also known as BPTC LDR.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_BC7_SRGB_BLOCK** = `145`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value and nonlinear sRGB encoding. Values are in the
`[0.0, 1.0]`{.docutils .literal} range. The format\'s precision is
between 4 and 7 bits for the red/green/blue channels and between 0 and 8
bits for the alpha channel. Also known as BPTC LDR.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ETC2_R8G8B8_UNORM_BLOCK** = `146`{.docutils .literal}

VRAM-compressed unsigned red/green/blue channel data format with
normalized value. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. Using ETC2 texture compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ETC2_R8G8B8_SRGB_BLOCK** = `147`{.docutils .literal}

VRAM-compressed unsigned red/green/blue channel data format with
normalized value and nonlinear sRGB encoding. Values are in the
`[0.0, 1.0]`{.docutils .literal} range. Using ETC2 texture compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ETC2_R8G8B8A1_UNORM_BLOCK** = `148`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. Red/green/blue use 8 bit of precision each, with alpha using 1
bit of precision. Using ETC2 texture compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ETC2_R8G8B8A1_SRGB_BLOCK** = `149`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value and nonlinear sRGB encoding. Values are in the
`[0.0, 1.0]`{.docutils .literal} range. Red/green/blue use 8 bit of
precision each, with alpha using 1 bit of precision. Using ETC2 texture
compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ETC2_R8G8B8A8_UNORM_BLOCK** = `150`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. Red/green/blue use 8 bits of precision each, with alpha using 8
bits of precision. Using ETC2 texture compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ETC2_R8G8B8A8_SRGB_BLOCK** = `151`{.docutils .literal}

VRAM-compressed unsigned red/green/blue/alpha channel data format with
normalized value and nonlinear sRGB encoding. Values are in the
`[0.0, 1.0]`{.docutils .literal} range. Red/green/blue use 8 bits of
precision each, with alpha using 8 bits of precision. Using ETC2 texture
compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_EAC_R11_UNORM_BLOCK** = `152`{.docutils .literal}

11-bit VRAM-compressed unsigned red channel data format with normalized
value. Values are in the `[0.0, 1.0]`{.docutils .literal} range. Using
ETC2 texture compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_EAC_R11_SNORM_BLOCK** = `153`{.docutils .literal}

11-bit VRAM-compressed signed red channel data format with normalized
value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range. Using ETC2 texture
compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_EAC_R11G11_UNORM_BLOCK** = `154`{.docutils .literal}

11-bit VRAM-compressed unsigned red/green channel data format with
normalized value. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. Using ETC2 texture compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_EAC_R11G11_SNORM_BLOCK** = `155`{.docutils .literal}

11-bit VRAM-compressed signed red/green channel data format with
normalized value. Values are in the [`[-1.0,`{.docutils
.literal}](.pre)` 1.0]`{.docutils .literal} range. Using ETC2 texture
compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_4x4_UNORM_BLOCK** = `156`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 4×4 blocks (highest quality). Values are in the
`[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_4x4_SRGB_BLOCK** = `157`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 4×4 blocks (highest
quality). Values are in the `[0.0, 1.0]`{.docutils .literal} range.
Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_5x4_UNORM_BLOCK** = `158`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 5×4 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_5x4_SRGB_BLOCK** = `159`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 5×4 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_5x5_UNORM_BLOCK** = `160`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 5×5 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_5x5_SRGB_BLOCK** = `161`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 5×5 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_6x5_UNORM_BLOCK** = `162`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 6×5 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_6x5_SRGB_BLOCK** = `163`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 6×5 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_6x6_UNORM_BLOCK** = `164`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 6×6 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_6x6_SRGB_BLOCK** = `165`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 6×6 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_8x5_UNORM_BLOCK** = `166`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 8×5 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_8x5_SRGB_BLOCK** = `167`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 8×5 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_8x6_UNORM_BLOCK** = `168`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 8×6 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_8x6_SRGB_BLOCK** = `169`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 8×6 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_8x8_UNORM_BLOCK** = `170`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 8×8 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_8x8_SRGB_BLOCK** = `171`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 8×8 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x5_UNORM_BLOCK** = `172`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 10×5 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x5_SRGB_BLOCK** = `173`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 10×5 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x6_UNORM_BLOCK** = `174`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 10×6 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x6_SRGB_BLOCK** = `175`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 10×6 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x8_UNORM_BLOCK** = `176`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 10×8 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x8_SRGB_BLOCK** = `177`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 10×8 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x10_UNORM_BLOCK** = `178`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 10×10 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x10_SRGB_BLOCK** = `179`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 10×10 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_12x10_UNORM_BLOCK** = `180`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 12×10 blocks. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_12x10_SRGB_BLOCK** = `181`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 12×10 blocks. Values are in
the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_12x12_UNORM_BLOCK** = `182`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value, packed in 12 blocks (lowest quality). Values are in the
`[0.0, 1.0]`{.docutils .literal} range. Using ASTC compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_12x12_SRGB_BLOCK** = `183`{.docutils .literal}

VRAM-compressed unsigned floating-point data format with normalized
value and nonlinear sRGB encoding, packed in 12 blocks (lowest quality).
Values are in the `[0.0, 1.0]`{.docutils .literal} range. Using ASTC
compression.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G8B8G8R8_422_UNORM** = `184`{.docutils .literal}

8-bit-per-channel unsigned floating-point green/blue/red channel data
format with normalized value. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Blue and red channel data is stored at halved
horizontal resolution (i.e. 2 horizontally adjacent pixels will share
the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B8G8R8G8_422_UNORM** = `185`{.docutils .literal}

8-bit-per-channel unsigned floating-point blue/green/red channel data
format with normalized value. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Blue and red channel data is stored at halved
horizontal resolution (i.e. 2 horizontally adjacent pixels will share
the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G8_B8_R8_3PLANE_420_UNORM** = `186`{.docutils .literal}

8-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, stored across 3 separate planes (green + blue +
red). Values are in the `[0.0, 1.0]`{.docutils .literal} range. Blue and
red channel data is stored at halved horizontal and vertical resolution
(i.e. 2×2 adjacent pixels will share the same value for the blue/red
channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G8_B8R8_2PLANE_420_UNORM** = `187`{.docutils .literal}

8-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, stored across 2 separate planes (green +
blue/red). Values are in the `[0.0, 1.0]`{.docutils .literal} range.
Blue and red channel data is stored at halved horizontal and vertical
resolution (i.e. 2×2 adjacent pixels will share the same value for the
blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G8_B8_R8_3PLANE_422_UNORM** = `188`{.docutils .literal}

8-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, stored across 2 separate planes (green + blue +
red). Values are in the `[0.0, 1.0]`{.docutils .literal} range. Blue and
red channel data is stored at halved horizontal resolution (i.e. 2
horizontally adjacent pixels will share the same value for the blue/red
channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G8_B8R8_2PLANE_422_UNORM** = `189`{.docutils .literal}

8-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, stored across 2 separate planes (green +
blue/red). Values are in the `[0.0, 1.0]`{.docutils .literal} range.
Blue and red channel data is stored at halved horizontal resolution
(i.e. 2 horizontally adjacent pixels will share the same value for the
blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G8_B8_R8_3PLANE_444_UNORM** = `190`{.docutils .literal}

8-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, stored across 3 separate planes. Values are in
the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R10X6_UNORM_PACK16** = `191`{.docutils .literal}

10-bit-per-channel unsigned floating-point red channel data with
normalized value, plus 6 unused bits, packed in 16 bits. Values are in
the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R10X6G10X6_UNORM_2PACK16** = `192`{.docutils .literal}

10-bit-per-channel unsigned floating-point red/green channel data with
normalized value, plus 6 unused bits after each channel, packed in 2×16
bits. Values are in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R10X6G10X6B10X6A10X6_UNORM_4PACK16** = `193`{.docutils
.literal}

10-bit-per-channel unsigned floating-point red/green/blue/alpha channel
data with normalized value, plus 6 unused bits after each channel,
packed in 4×16 bits. Values are in the `[0.0, 1.0]`{.docutils .literal}
range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G10X6B10X6G10X6R10X6_422_UNORM_4PACK16** = `194`{.docutils
.literal}

10-bit-per-channel unsigned floating-point green/blue/green/red channel
data with normalized value, plus 6 unused bits after each channel,
packed in 4×16 bits. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. Blue and red channel data is stored at halved horizontal
resolution (i.e. 2 horizontally adjacent pixels will share the same
value for the blue/red channel). The green channel is listed twice, but
contains different values to allow it to be represented at full
resolution.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B10X6G10X6R10X6G10X6_422_UNORM_4PACK16** = `195`{.docutils
.literal}

10-bit-per-channel unsigned floating-point blue/green/red/green channel
data with normalized value, plus 6 unused bits after each channel,
packed in 4×16 bits. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. Blue and red channel data is stored at halved horizontal
resolution (i.e. 2 horizontally adjacent pixels will share the same
value for the blue/red channel). The green channel is listed twice, but
contains different values to allow it to be represented at full
resolution.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G10X6_B10X6_R10X6_3PLANE_420_UNORM_3PACK16** =
`196`{.docutils .literal}

10-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Packed in
3×16 bits and stored across 2 separate planes (green + blue + red).
Values are in the `[0.0, 1.0]`{.docutils .literal} range. Blue and red
channel data is stored at halved horizontal and vertical resolution
(i.e. 2×2 adjacent pixels will share the same value for the blue/red
channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G10X6_B10X6R10X6_2PLANE_420_UNORM_3PACK16** =
`197`{.docutils .literal}

10-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Packed in
3×16 bits and stored across 2 separate planes (green + blue/red). Values
are in the `[0.0, 1.0]`{.docutils .literal} range. Blue and red channel
data is stored at halved horizontal and vertical resolution (i.e. 2×2
adjacent pixels will share the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G10X6_B10X6_R10X6_3PLANE_422_UNORM_3PACK16** =
`198`{.docutils .literal}

10-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Packed in
3×16 bits and stored across 3 separate planes (green + blue + red).
Values are in the `[0.0, 1.0]`{.docutils .literal} range. Blue and red
channel data is stored at halved horizontal resolution (i.e. 2
horizontally adjacent pixels will share the same value for the blue/red
channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G10X6_B10X6R10X6_2PLANE_422_UNORM_3PACK16** =
`199`{.docutils .literal}

10-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Packed in
3×16 bits and stored across 3 separate planes (green + blue/red). Values
are in the `[0.0, 1.0]`{.docutils .literal} range. Blue and red channel
data is stored at halved horizontal resolution (i.e. 2 horizontally
adjacent pixels will share the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G10X6_B10X6_R10X6_3PLANE_444_UNORM_3PACK16** =
`200`{.docutils .literal}

10-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Packed in
3×16 bits and stored across 3 separate planes (green + blue + red).
Values are in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R12X4_UNORM_PACK16** = `201`{.docutils .literal}

12-bit-per-channel unsigned floating-point red channel data with
normalized value, plus 6 unused bits, packed in 16 bits. Values are in
the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R12X4G12X4_UNORM_2PACK16** = `202`{.docutils .literal}

12-bit-per-channel unsigned floating-point red/green channel data with
normalized value, plus 6 unused bits after each channel, packed in 2×16
bits. Values are in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_R12X4G12X4B12X4A12X4_UNORM_4PACK16** = `203`{.docutils
.literal}

12-bit-per-channel unsigned floating-point red/green/blue/alpha channel
data with normalized value, plus 6 unused bits after each channel,
packed in 4×16 bits. Values are in the `[0.0, 1.0]`{.docutils .literal}
range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G12X4B12X4G12X4R12X4_422_UNORM_4PACK16** = `204`{.docutils
.literal}

12-bit-per-channel unsigned floating-point green/blue/green/red channel
data with normalized value, plus 6 unused bits after each channel,
packed in 4×16 bits. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. Blue and red channel data is stored at halved horizontal
resolution (i.e. 2 horizontally adjacent pixels will share the same
value for the blue/red channel). The green channel is listed twice, but
contains different values to allow it to be represented at full
resolution.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B12X4G12X4R12X4G12X4_422_UNORM_4PACK16** = `205`{.docutils
.literal}

12-bit-per-channel unsigned floating-point blue/green/red/green channel
data with normalized value, plus 6 unused bits after each channel,
packed in 4×16 bits. Values are in the `[0.0, 1.0]`{.docutils .literal}
range. Blue and red channel data is stored at halved horizontal
resolution (i.e. 2 horizontally adjacent pixels will share the same
value for the blue/red channel). The green channel is listed twice, but
contains different values to allow it to be represented at full
resolution.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G12X4_B12X4_R12X4_3PLANE_420_UNORM_3PACK16** =
`206`{.docutils .literal}

12-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Packed in
3×16 bits and stored across 2 separate planes (green + blue + red).
Values are in the `[0.0, 1.0]`{.docutils .literal} range. Blue and red
channel data is stored at halved horizontal and vertical resolution
(i.e. 2×2 adjacent pixels will share the same value for the blue/red
channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G12X4_B12X4R12X4_2PLANE_420_UNORM_3PACK16** =
`207`{.docutils .literal}

12-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Packed in
3×16 bits and stored across 2 separate planes (green + blue/red). Values
are in the `[0.0, 1.0]`{.docutils .literal} range. Blue and red channel
data is stored at halved horizontal and vertical resolution (i.e. 2×2
adjacent pixels will share the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G12X4_B12X4_R12X4_3PLANE_422_UNORM_3PACK16** =
`208`{.docutils .literal}

12-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Packed in
3×16 bits and stored across 3 separate planes (green + blue + red).
Values are in the `[0.0, 1.0]`{.docutils .literal} range. Blue and red
channel data is stored at halved horizontal resolution (i.e. 2
horizontally adjacent pixels will share the same value for the blue/red
channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G12X4_B12X4R12X4_2PLANE_422_UNORM_3PACK16** =
`209`{.docutils .literal}

12-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Packed in
3×16 bits and stored across 3 separate planes (green + blue/red). Values
are in the `[0.0, 1.0]`{.docutils .literal} range. Blue and red channel
data is stored at halved horizontal resolution (i.e. 2 horizontally
adjacent pixels will share the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G12X4_B12X4_R12X4_3PLANE_444_UNORM_3PACK16** =
`210`{.docutils .literal}

12-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Packed in
3×16 bits and stored across 3 separate planes (green + blue + red).
Values are in the `[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G16B16G16R16_422_UNORM** = `211`{.docutils .literal}

16-bit-per-channel unsigned floating-point green/blue/red channel data
format with normalized value. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Blue and red channel data is stored at halved
horizontal resolution (i.e. 2 horizontally adjacent pixels will share
the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_B16G16R16G16_422_UNORM** = `212`{.docutils .literal}

16-bit-per-channel unsigned floating-point blue/green/red channel data
format with normalized value. Values are in the `[0.0, 1.0]`{.docutils
.literal} range. Blue and red channel data is stored at halved
horizontal resolution (i.e. 2 horizontally adjacent pixels will share
the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G16_B16_R16_3PLANE_420_UNORM** = `213`{.docutils .literal}

16-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Stored
across 2 separate planes (green + blue + red). Values are in the
`[0.0, 1.0]`{.docutils .literal} range. Blue and red channel data is
stored at halved horizontal and vertical resolution (i.e. 2×2 adjacent
pixels will share the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G16_B16R16_2PLANE_420_UNORM** = `214`{.docutils .literal}

16-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Stored
across 2 separate planes (green + blue/red). Values are in the
`[0.0, 1.0]`{.docutils .literal} range. Blue and red channel data is
stored at halved horizontal and vertical resolution (i.e. 2×2 adjacent
pixels will share the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G16_B16_R16_3PLANE_422_UNORM** = `215`{.docutils .literal}

16-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Stored
across 3 separate planes (green + blue + red). Values are in the
`[0.0, 1.0]`{.docutils .literal} range. Blue and red channel data is
stored at halved horizontal resolution (i.e. 2 horizontally adjacent
pixels will share the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G16_B16R16_2PLANE_422_UNORM** = `216`{.docutils .literal}

16-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Stored
across 3 separate planes (green + blue/red). Values are in the
`[0.0, 1.0]`{.docutils .literal} range. Blue and red channel data is
stored at halved horizontal resolution (i.e. 2 horizontally adjacent
pixels will share the same value for the blue/red channel).

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_G16_B16_R16_3PLANE_444_UNORM** = `217`{.docutils .literal}

16-bit-per-channel unsigned floating-point green/blue/red channel data
with normalized value, plus 6 unused bits after each channel. Stored
across 3 separate planes (green + blue + red). Values are in the
`[0.0, 1.0]`{.docutils .literal} range.

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_4x4_SFLOAT_BLOCK** = `218`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_5x4_SFLOAT_BLOCK** = `219`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_5x5_SFLOAT_BLOCK** = `220`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_6x5_SFLOAT_BLOCK** = `221`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_6x6_SFLOAT_BLOCK** = `222`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_8x5_SFLOAT_BLOCK** = `223`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_8x6_SFLOAT_BLOCK** = `224`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_8x8_SFLOAT_BLOCK** = `225`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x5_SFLOAT_BLOCK** = `226`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x6_SFLOAT_BLOCK** = `227`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x8_SFLOAT_BLOCK** = `228`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_10x10_SFLOAT_BLOCK** = `229`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_12x10_SFLOAT_BLOCK** = `230`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_ASTC_12x12_SFLOAT_BLOCK** = `231`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**DATA_FORMAT_MAX** = `232`{.docutils .literal}

Represents the size of the
:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\` enum.

------------------------------------------------------------------------

flags **BarrierMask**: :ref:\`🔗\<enum_RenderingDevice_BarrierMask\>\`

:ref:\`BarrierMask\<enum_RenderingDevice_BarrierMask\>\`
**BARRIER_MASK_VERTEX** = `1`{.docutils .literal}

Vertex shader barrier mask.

:ref:\`BarrierMask\<enum_RenderingDevice_BarrierMask\>\`
**BARRIER_MASK_FRAGMENT** = `8`{.docutils .literal}

Fragment shader barrier mask.

:ref:\`BarrierMask\<enum_RenderingDevice_BarrierMask\>\`
**BARRIER_MASK_COMPUTE** = `2`{.docutils .literal}

Compute barrier mask.

:ref:\`BarrierMask\<enum_RenderingDevice_BarrierMask\>\`
**BARRIER_MASK_TRANSFER** = `4`{.docutils .literal}

Transfer barrier mask.

:ref:\`BarrierMask\<enum_RenderingDevice_BarrierMask\>\`
**BARRIER_MASK_RASTER** = `9`{.docutils .literal}

Raster barrier mask (vertex and fragment). Equivalent to
`BARRIER_MASK_VERTEX | BARRIER_MASK_FRAGMENT`{.docutils .literal}.

:ref:\`BarrierMask\<enum_RenderingDevice_BarrierMask\>\`
**BARRIER_MASK_ALL_BARRIERS** = `32767`{.docutils .literal}

Barrier mask for all types (vertex, fragment, compute, transfer).

:ref:\`BarrierMask\<enum_RenderingDevice_BarrierMask\>\`
**BARRIER_MASK_NO_BARRIER** = `32768`{.docutils .literal}

No barrier for any type.

------------------------------------------------------------------------

enum **TextureType**: :ref:\`🔗\<enum_RenderingDevice_TextureType\>\`

:ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`
**TEXTURE_TYPE_1D** = `0`{.docutils .literal}

1-dimensional texture.

:ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`
**TEXTURE_TYPE_2D** = `1`{.docutils .literal}

2-dimensional texture.

:ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`
**TEXTURE_TYPE_3D** = `2`{.docutils .literal}

3-dimensional texture.

:ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`
**TEXTURE_TYPE_CUBE** = `3`{.docutils .literal}

:ref:\`Cubemap\<class_Cubemap\>\` texture.

:ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`
**TEXTURE_TYPE_1D_ARRAY** = `4`{.docutils .literal}

Array of 1-dimensional textures.

:ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`
**TEXTURE_TYPE_2D_ARRAY** = `5`{.docutils .literal}

Array of 2-dimensional textures.

:ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`
**TEXTURE_TYPE_CUBE_ARRAY** = `6`{.docutils .literal}

Array of :ref:\`Cubemap\<class_Cubemap\>\` textures.

:ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`
**TEXTURE_TYPE_MAX** = `7`{.docutils .literal}

Represents the size of the
:ref:\`TextureType\<enum_RenderingDevice_TextureType\>\` enum.

------------------------------------------------------------------------

enum **TextureSamples**:
:ref:\`🔗\<enum_RenderingDevice_TextureSamples\>\`

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**TEXTURE_SAMPLES_1** = `0`{.docutils .literal}

Perform 1 texture sample (this is the fastest but lowest-quality for
antialiasing).

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**TEXTURE_SAMPLES_2** = `1`{.docutils .literal}

Perform 2 texture samples.

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**TEXTURE_SAMPLES_4** = `2`{.docutils .literal}

Perform 4 texture samples.

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**TEXTURE_SAMPLES_8** = `3`{.docutils .literal}

Perform 8 texture samples. Not supported on mobile GPUs (including Apple
Silicon).

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**TEXTURE_SAMPLES_16** = `4`{.docutils .literal}

Perform 16 texture samples. Not supported on mobile GPUs and many
desktop GPUs.

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**TEXTURE_SAMPLES_32** = `5`{.docutils .literal}

Perform 32 texture samples. Not supported on most GPUs.

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**TEXTURE_SAMPLES_64** = `6`{.docutils .literal}

Perform 64 texture samples (this is the slowest but highest-quality for
antialiasing). Not supported on most GPUs.

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**TEXTURE_SAMPLES_MAX** = `7`{.docutils .literal}

Represents the size of the
:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\` enum.

------------------------------------------------------------------------

flags **TextureUsageBits**:
:ref:\`🔗\<enum_RenderingDevice_TextureUsageBits\>\`

:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`
**TEXTURE_USAGE_SAMPLING_BIT** = `1`{.docutils .literal}

Texture can be sampled.

:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`
**TEXTURE_USAGE_COLOR_ATTACHMENT_BIT** = `2`{.docutils .literal}

Texture can be used as a color attachment in a framebuffer.

:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`
**TEXTURE_USAGE_DEPTH_STENCIL_ATTACHMENT_BIT** = `4`{.docutils .literal}

Texture can be used as a depth/stencil attachment in a framebuffer.

:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`
**TEXTURE_USAGE_DEPTH_RESOLVE_ATTACHMENT_BIT** = `4096`{.docutils
.literal}

Texture can be used as a depth/stencil resolve attachment in a
framebuffer.

:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`
**TEXTURE_USAGE_STORAGE_BIT** = `8`{.docutils .literal}

Texture can be used as a [storage
image](https://registry.khronos.org/vulkan/specs/1.3-extensions/html/vkspec.html#descriptorsets-storageimage){.reference
.external}.

:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`
**TEXTURE_USAGE_STORAGE_ATOMIC_BIT** = `16`{.docutils .literal}

Texture can be used as a [storage
image](https://registry.khronos.org/vulkan/specs/1.3-extensions/html/vkspec.html#descriptorsets-storageimage){.reference
.external} with support for atomic operations.

:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`
**TEXTURE_USAGE_CPU_READ_BIT** = `32`{.docutils .literal}

Texture can be read back on the CPU using
:ref:\`texture_get_data()\<class_RenderingDevice_method_texture_get_data\>\`
faster than without this bit, since it is always kept in the system
memory.

:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`
**TEXTURE_USAGE_CAN_UPDATE_BIT** = `64`{.docutils .literal}

Texture can be updated using
:ref:\`texture_update()\<class_RenderingDevice_method_texture_update\>\`.

:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`
**TEXTURE_USAGE_CAN_COPY_FROM_BIT** = `128`{.docutils .literal}

Texture can be a source for
:ref:\`texture_copy()\<class_RenderingDevice_method_texture_copy\>\`.

:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`
**TEXTURE_USAGE_CAN_COPY_TO_BIT** = `256`{.docutils .literal}

Texture can be a destination for
:ref:\`texture_copy()\<class_RenderingDevice_method_texture_copy\>\`.

:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`
**TEXTURE_USAGE_INPUT_ATTACHMENT_BIT** = `512`{.docutils .literal}

Texture can be used as a [input
attachment](https://registry.khronos.org/vulkan/specs/1.3-extensions/html/vkspec.html#descriptorsets-inputattachment){.reference
.external} in a framebuffer.

------------------------------------------------------------------------

enum **TextureSwizzle**:
:ref:\`🔗\<enum_RenderingDevice_TextureSwizzle\>\`

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**TEXTURE_SWIZZLE_IDENTITY** = `0`{.docutils .literal}

Return the sampled value as-is.

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**TEXTURE_SWIZZLE_ZERO** = `1`{.docutils .literal}

Always return `0.0`{.docutils .literal} when sampling.

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**TEXTURE_SWIZZLE_ONE** = `2`{.docutils .literal}

Always return `1.0`{.docutils .literal} when sampling.

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**TEXTURE_SWIZZLE_R** = `3`{.docutils .literal}

Sample the red color channel.

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**TEXTURE_SWIZZLE_G** = `4`{.docutils .literal}

Sample the green color channel.

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**TEXTURE_SWIZZLE_B** = `5`{.docutils .literal}

Sample the blue color channel.

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**TEXTURE_SWIZZLE_A** = `6`{.docutils .literal}

Sample the alpha channel.

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**TEXTURE_SWIZZLE_MAX** = `7`{.docutils .literal}

Represents the size of the
:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\` enum.

------------------------------------------------------------------------

enum **TextureSliceType**:
:ref:\`🔗\<enum_RenderingDevice_TextureSliceType\>\`

:ref:\`TextureSliceType\<enum_RenderingDevice_TextureSliceType\>\`
**TEXTURE_SLICE_2D** = `0`{.docutils .literal}

2-dimensional texture slice.

:ref:\`TextureSliceType\<enum_RenderingDevice_TextureSliceType\>\`
**TEXTURE_SLICE_CUBEMAP** = `1`{.docutils .literal}

Cubemap texture slice.

:ref:\`TextureSliceType\<enum_RenderingDevice_TextureSliceType\>\`
**TEXTURE_SLICE_3D** = `2`{.docutils .literal}

3-dimensional texture slice.

------------------------------------------------------------------------

enum **SamplerFilter**:
:ref:\`🔗\<enum_RenderingDevice_SamplerFilter\>\`

:ref:\`SamplerFilter\<enum_RenderingDevice_SamplerFilter\>\`
**SAMPLER_FILTER_NEAREST** = `0`{.docutils .literal}

Nearest-neighbor sampler filtering. Sampling at higher resolutions than
the source will result in a pixelated look.

:ref:\`SamplerFilter\<enum_RenderingDevice_SamplerFilter\>\`
**SAMPLER_FILTER_LINEAR** = `1`{.docutils .literal}

Bilinear sampler filtering. Sampling at higher resolutions than the
source will result in a blurry look.

------------------------------------------------------------------------

enum **SamplerRepeatMode**:
:ref:\`🔗\<enum_RenderingDevice_SamplerRepeatMode\>\`

:ref:\`SamplerRepeatMode\<enum_RenderingDevice_SamplerRepeatMode\>\`
**SAMPLER_REPEAT_MODE_REPEAT** = `0`{.docutils .literal}

Sample with repeating enabled.

:ref:\`SamplerRepeatMode\<enum_RenderingDevice_SamplerRepeatMode\>\`
**SAMPLER_REPEAT_MODE_MIRRORED_REPEAT** = `1`{.docutils .literal}

Sample with mirrored repeating enabled. When sampling outside the
`[0.0, 1.0]`{.docutils .literal} range, return a mirrored version of the
sampler. This mirrored version is mirrored again if sampling further
away, with the pattern repeating indefinitely.

:ref:\`SamplerRepeatMode\<enum_RenderingDevice_SamplerRepeatMode\>\`
**SAMPLER_REPEAT_MODE_CLAMP_TO_EDGE** = `2`{.docutils .literal}

Sample with repeating disabled. When sampling outside the
`[0.0, 1.0]`{.docutils .literal} range, return the color of the last
pixel on the edge.

:ref:\`SamplerRepeatMode\<enum_RenderingDevice_SamplerRepeatMode\>\`
**SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER** = `3`{.docutils .literal}

Sample with repeating disabled. When sampling outside the
`[0.0, 1.0]`{.docutils .literal} range, return the specified
:ref:\`RDSamplerState.border_color\<class_RDSamplerState_property_border_color\>\`.

:ref:\`SamplerRepeatMode\<enum_RenderingDevice_SamplerRepeatMode\>\`
**SAMPLER_REPEAT_MODE_MIRROR_CLAMP_TO_EDGE** = `4`{.docutils .literal}

Sample with mirrored repeating enabled, but only once. When sampling in
the [`[-1.0,`{.docutils .literal}](.pre)` 0.0]`{.docutils .literal}
range, return a mirrored version of the sampler. When sampling outside
the [`[-1.0,`{.docutils .literal}](.pre)` 1.0]`{.docutils .literal}
range, return the color of the last pixel on the edge.

:ref:\`SamplerRepeatMode\<enum_RenderingDevice_SamplerRepeatMode\>\`
**SAMPLER_REPEAT_MODE_MAX** = `5`{.docutils .literal}

Represents the size of the
:ref:\`SamplerRepeatMode\<enum_RenderingDevice_SamplerRepeatMode\>\`
enum.

------------------------------------------------------------------------

enum **SamplerBorderColor**:
:ref:\`🔗\<enum_RenderingDevice_SamplerBorderColor\>\`

:ref:\`SamplerBorderColor\<enum_RenderingDevice_SamplerBorderColor\>\`
**SAMPLER_BORDER_COLOR_FLOAT_TRANSPARENT_BLACK** = `0`{.docutils
.literal}

Return a floating-point transparent black color when sampling outside
the `[0.0, 1.0]`{.docutils .literal} range. Only effective if the
sampler repeat mode is
:ref:\`SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\<class_RenderingDevice_constant_SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\>\`.

:ref:\`SamplerBorderColor\<enum_RenderingDevice_SamplerBorderColor\>\`
**SAMPLER_BORDER_COLOR_INT_TRANSPARENT_BLACK** = `1`{.docutils .literal}

Return an integer transparent black color when sampling outside the
`[0.0, 1.0]`{.docutils .literal} range. Only effective if the sampler
repeat mode is
:ref:\`SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\<class_RenderingDevice_constant_SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\>\`.

:ref:\`SamplerBorderColor\<enum_RenderingDevice_SamplerBorderColor\>\`
**SAMPLER_BORDER_COLOR_FLOAT_OPAQUE_BLACK** = `2`{.docutils .literal}

Return a floating-point opaque black color when sampling outside the
`[0.0, 1.0]`{.docutils .literal} range. Only effective if the sampler
repeat mode is
:ref:\`SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\<class_RenderingDevice_constant_SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\>\`.

:ref:\`SamplerBorderColor\<enum_RenderingDevice_SamplerBorderColor\>\`
**SAMPLER_BORDER_COLOR_INT_OPAQUE_BLACK** = `3`{.docutils .literal}

Return an integer opaque black color when sampling outside the
`[0.0, 1.0]`{.docutils .literal} range. Only effective if the sampler
repeat mode is
:ref:\`SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\<class_RenderingDevice_constant_SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\>\`.

:ref:\`SamplerBorderColor\<enum_RenderingDevice_SamplerBorderColor\>\`
**SAMPLER_BORDER_COLOR_FLOAT_OPAQUE_WHITE** = `4`{.docutils .literal}

Return a floating-point opaque white color when sampling outside the
`[0.0, 1.0]`{.docutils .literal} range. Only effective if the sampler
repeat mode is
:ref:\`SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\<class_RenderingDevice_constant_SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\>\`.

:ref:\`SamplerBorderColor\<enum_RenderingDevice_SamplerBorderColor\>\`
**SAMPLER_BORDER_COLOR_INT_OPAQUE_WHITE** = `5`{.docutils .literal}

Return an integer opaque white color when sampling outside the
`[0.0, 1.0]`{.docutils .literal} range. Only effective if the sampler
repeat mode is
:ref:\`SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\<class_RenderingDevice_constant_SAMPLER_REPEAT_MODE_CLAMP_TO_BORDER\>\`.

:ref:\`SamplerBorderColor\<enum_RenderingDevice_SamplerBorderColor\>\`
**SAMPLER_BORDER_COLOR_MAX** = `6`{.docutils .literal}

Represents the size of the
:ref:\`SamplerBorderColor\<enum_RenderingDevice_SamplerBorderColor\>\`
enum.

------------------------------------------------------------------------

enum **VertexFrequency**:
:ref:\`🔗\<enum_RenderingDevice_VertexFrequency\>\`

:ref:\`VertexFrequency\<enum_RenderingDevice_VertexFrequency\>\`
**VERTEX_FREQUENCY_VERTEX** = `0`{.docutils .literal}

Vertex attribute addressing is a function of the vertex. This is used to
specify the rate at which vertex attributes are pulled from buffers.

:ref:\`VertexFrequency\<enum_RenderingDevice_VertexFrequency\>\`
**VERTEX_FREQUENCY_INSTANCE** = `1`{.docutils .literal}

Vertex attribute addressing is a function of the instance index. This is
used to specify the rate at which vertex attributes are pulled from
buffers.

------------------------------------------------------------------------

enum **IndexBufferFormat**:
:ref:\`🔗\<enum_RenderingDevice_IndexBufferFormat\>\`

:ref:\`IndexBufferFormat\<enum_RenderingDevice_IndexBufferFormat\>\`
**INDEX_BUFFER_FORMAT_UINT16** = `0`{.docutils .literal}

Index buffer in 16-bit unsigned integer format. This limits the maximum
index that can be specified to `65535`{.docutils .literal}.

:ref:\`IndexBufferFormat\<enum_RenderingDevice_IndexBufferFormat\>\`
**INDEX_BUFFER_FORMAT_UINT32** = `1`{.docutils .literal}

Index buffer in 32-bit unsigned integer format. This limits the maximum
index that can be specified to `4294967295`{.docutils .literal}.

------------------------------------------------------------------------

flags **StorageBufferUsage**:
:ref:\`🔗\<enum_RenderingDevice_StorageBufferUsage\>\`

:ref:\`StorageBufferUsage\<enum_RenderingDevice_StorageBufferUsage\>\`
**STORAGE_BUFFER_USAGE_DISPATCH_INDIRECT** = `1`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

flags **BufferCreationBits**:
:ref:\`🔗\<enum_RenderingDevice_BufferCreationBits\>\`

:ref:\`BufferCreationBits\<enum_RenderingDevice_BufferCreationBits\>\`
**BUFFER_CREATION_DEVICE_ADDRESS_BIT** = `1`{.docutils .literal}

Optionally, set this flag if you wish to use
:ref:\`buffer_get_device_address()\<class_RenderingDevice_method_buffer_get_device_address\>\`
functionality. You must first check the GPU supports it:

:ref:\`BufferCreationBits\<enum_RenderingDevice_BufferCreationBits\>\`
**BUFFER_CREATION_AS_STORAGE_BIT** = `2`{.docutils .literal}

Set this flag so that it is created as storage. This is useful if
Compute Shaders need access (for reading or writing) to the buffer, e.g.
skeletal animations are processed in Compute Shaders which need access
to vertex buffers, to be later consumed by vertex shaders as part of the
regular rasterization pipeline.

------------------------------------------------------------------------

enum **UniformType**: :ref:\`🔗\<enum_RenderingDevice_UniformType\>\`

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_SAMPLER** = `0`{.docutils .literal}

Sampler uniform.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_SAMPLER_WITH_TEXTURE** = `1`{.docutils .literal}

Sampler uniform with a texture.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_TEXTURE** = `2`{.docutils .literal}

Texture uniform.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_IMAGE** = `3`{.docutils .literal}

Image uniform.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_TEXTURE_BUFFER** = `4`{.docutils .literal}

Texture buffer uniform.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_SAMPLER_WITH_TEXTURE_BUFFER** = `5`{.docutils .literal}

Sampler uniform with a texture buffer.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_IMAGE_BUFFER** = `6`{.docutils .literal}

Image buffer uniform.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_UNIFORM_BUFFER** = `7`{.docutils .literal}

Uniform buffer uniform.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_STORAGE_BUFFER** = `8`{.docutils .literal}

[Storage
buffer](https://vkguide.dev/docs/chapter-4/storage_buffers/){.reference
.external} uniform.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_INPUT_ATTACHMENT** = `9`{.docutils .literal}

Input attachment uniform.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_UNIFORM_BUFFER_DYNAMIC** = `10`{.docutils .literal}

Same as UNIFORM_TYPE_UNIFORM_BUFFER but for buffers created with
BUFFER_CREATION_DYNAMIC_PERSISTENT_BIT.

**Note:** This flag is not available to GD users due to being too
dangerous (i.e. wrong usage can result in visual glitches).

It\'s exposed in case GD users receive a buffer created with such flag
from Godot.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_STORAGE_BUFFER_DYNAMIC** = `11`{.docutils .literal}

Same as UNIFORM_TYPE_STORAGE_BUFFER but for buffers created with
BUFFER_CREATION_DYNAMIC_PERSISTENT_BIT.

**Note:** This flag is not available to GD users due to being too
dangerous (i.e. wrong usage can result in visual glitches).

It\'s exposed in case GD users receive a buffer created with such flag
from Godot.

:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\`
**UNIFORM_TYPE_MAX** = `12`{.docutils .literal}

Represents the size of the
:ref:\`UniformType\<enum_RenderingDevice_UniformType\>\` enum.

------------------------------------------------------------------------

enum **RenderPrimitive**:
:ref:\`🔗\<enum_RenderingDevice_RenderPrimitive\>\`

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_POINTS** = `0`{.docutils .literal}

Point rendering primitive (with constant size, regardless of distance
from camera).

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_LINES** = `1`{.docutils .literal}

Line list rendering primitive. Lines are drawn separated from each
other.

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_LINES_WITH_ADJACENCY** = `2`{.docutils .literal}

[Line list rendering primitive with
adjacency.](https://registry.khronos.org/vulkan/specs/1.3-extensions/html/vkspec.html#drawing-line-lists-with-adjacency){.reference
.external}

**Note:** Adjacency is only useful with geometry shaders, which Godot
does not expose.

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_LINESTRIPS** = `3`{.docutils .literal}

Line strip rendering primitive. Lines drawn are connected to the
previous vertex.

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_LINESTRIPS_WITH_ADJACENCY** = `4`{.docutils .literal}

[Line strip rendering primitive with
adjacency.](https://registry.khronos.org/vulkan/specs/1.3-extensions/html/vkspec.html#drawing-line-strips-with-adjacency){.reference
.external}

**Note:** Adjacency is only useful with geometry shaders, which Godot
does not expose.

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_TRIANGLES** = `5`{.docutils .literal}

Triangle list rendering primitive. Triangles are drawn separated from
each other.

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_TRIANGLES_WITH_ADJACENCY** = `6`{.docutils .literal}

[Triangle list rendering primitive with
adjacency.](https://registry.khronos.org/vulkan/specs/1.3-extensions/html/vkspec.html#drawing-triangle-lists-with-adjacency){.reference
.external}

**Note:** Adjacency is only useful with geometry shaders, which Godot
does not expose.

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_TRIANGLE_STRIPS** = `7`{.docutils .literal}

Triangle strip rendering primitive. Triangles drawn are connected to the
previous triangle.

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_TRIANGLE_STRIPS_WITH_AJACENCY** = `8`{.docutils
.literal}

[Triangle strip rendering primitive with
adjacency.](https://registry.khronos.org/vulkan/specs/1.3-extensions/html/vkspec.html#drawing-triangle-strips-with-adjacency){.reference
.external}

**Note:** Adjacency is only useful with geometry shaders, which Godot
does not expose.

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_TRIANGLE_STRIPS_WITH_RESTART_INDEX** = `9`{.docutils
.literal}

Triangle strip rendering primitive with *primitive restart* enabled.
Triangles drawn are connected to the previous triangle, but a primitive
restart index can be specified before drawing to create a second
triangle strip after the specified index.

**Note:** Only compatible with indexed draws.

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_TESSELATION_PATCH** = `10`{.docutils .literal}

Tessellation patch rendering primitive. Only useful with tessellation
shaders, which can be used to deform these patches.

:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`
**RENDER_PRIMITIVE_MAX** = `11`{.docutils .literal}

Represents the size of the
:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\` enum.

------------------------------------------------------------------------

enum **PolygonCullMode**:
:ref:\`🔗\<enum_RenderingDevice_PolygonCullMode\>\`

:ref:\`PolygonCullMode\<enum_RenderingDevice_PolygonCullMode\>\`
**POLYGON_CULL_DISABLED** = `0`{.docutils .literal}

Do not use polygon front face or backface culling.

:ref:\`PolygonCullMode\<enum_RenderingDevice_PolygonCullMode\>\`
**POLYGON_CULL_FRONT** = `1`{.docutils .literal}

Use polygon frontface culling (faces pointing towards the camera are
hidden).

:ref:\`PolygonCullMode\<enum_RenderingDevice_PolygonCullMode\>\`
**POLYGON_CULL_BACK** = `2`{.docutils .literal}

Use polygon backface culling (faces pointing away from the camera are
hidden).

------------------------------------------------------------------------

enum **PolygonFrontFace**:
:ref:\`🔗\<enum_RenderingDevice_PolygonFrontFace\>\`

:ref:\`PolygonFrontFace\<enum_RenderingDevice_PolygonFrontFace\>\`
**POLYGON_FRONT_FACE_CLOCKWISE** = `0`{.docutils .literal}

Clockwise winding order to determine which face of a polygon is its
front face.

:ref:\`PolygonFrontFace\<enum_RenderingDevice_PolygonFrontFace\>\`
**POLYGON_FRONT_FACE_COUNTER_CLOCKWISE** = `1`{.docutils .literal}

Counter-clockwise winding order to determine which face of a polygon is
its front face.

------------------------------------------------------------------------

enum **StencilOperation**:
:ref:\`🔗\<enum_RenderingDevice_StencilOperation\>\`

:ref:\`StencilOperation\<enum_RenderingDevice_StencilOperation\>\`
**STENCIL_OP_KEEP** = `0`{.docutils .literal}

Keep the current stencil value.

:ref:\`StencilOperation\<enum_RenderingDevice_StencilOperation\>\`
**STENCIL_OP_ZERO** = `1`{.docutils .literal}

Set the stencil value to `0`{.docutils .literal}.

:ref:\`StencilOperation\<enum_RenderingDevice_StencilOperation\>\`
**STENCIL_OP_REPLACE** = `2`{.docutils .literal}

Replace the existing stencil value with the new one.

:ref:\`StencilOperation\<enum_RenderingDevice_StencilOperation\>\`
**STENCIL_OP_INCREMENT_AND_CLAMP** = `3`{.docutils .literal}

Increment the existing stencil value and clamp to the maximum
representable unsigned value if reached. Stencil bits are considered as
an unsigned integer.

:ref:\`StencilOperation\<enum_RenderingDevice_StencilOperation\>\`
**STENCIL_OP_DECREMENT_AND_CLAMP** = `4`{.docutils .literal}

Decrement the existing stencil value and clamp to the minimum value if
reached. Stencil bits are considered as an unsigned integer.

:ref:\`StencilOperation\<enum_RenderingDevice_StencilOperation\>\`
**STENCIL_OP_INVERT** = `5`{.docutils .literal}

Bitwise-invert the existing stencil value.

:ref:\`StencilOperation\<enum_RenderingDevice_StencilOperation\>\`
**STENCIL_OP_INCREMENT_AND_WRAP** = `6`{.docutils .literal}

Increment the stencil value and wrap around to `0`{.docutils .literal}
if reaching the maximum representable unsigned. Stencil bits are
considered as an unsigned integer.

:ref:\`StencilOperation\<enum_RenderingDevice_StencilOperation\>\`
**STENCIL_OP_DECREMENT_AND_WRAP** = `7`{.docutils .literal}

Decrement the stencil value and wrap around to the maximum representable
unsigned if reaching the minimum. Stencil bits are considered as an
unsigned integer.

:ref:\`StencilOperation\<enum_RenderingDevice_StencilOperation\>\`
**STENCIL_OP_MAX** = `8`{.docutils .literal}

Represents the size of the
:ref:\`StencilOperation\<enum_RenderingDevice_StencilOperation\>\` enum.

------------------------------------------------------------------------

enum **CompareOperator**:
:ref:\`🔗\<enum_RenderingDevice_CompareOperator\>\`

:ref:\`CompareOperator\<enum_RenderingDevice_CompareOperator\>\`
**COMPARE_OP_NEVER** = `0`{.docutils .literal}

\"Never\" comparison (opposite of
:ref:\`COMPARE_OP_ALWAYS\<class_RenderingDevice_constant_COMPARE_OP_ALWAYS\>\`).

:ref:\`CompareOperator\<enum_RenderingDevice_CompareOperator\>\`
**COMPARE_OP_LESS** = `1`{.docutils .literal}

\"Less than\" comparison.

:ref:\`CompareOperator\<enum_RenderingDevice_CompareOperator\>\`
**COMPARE_OP_EQUAL** = `2`{.docutils .literal}

\"Equal\" comparison.

:ref:\`CompareOperator\<enum_RenderingDevice_CompareOperator\>\`
**COMPARE_OP_LESS_OR_EQUAL** = `3`{.docutils .literal}

\"Less than or equal\" comparison.

:ref:\`CompareOperator\<enum_RenderingDevice_CompareOperator\>\`
**COMPARE_OP_GREATER** = `4`{.docutils .literal}

\"Greater than\" comparison.

:ref:\`CompareOperator\<enum_RenderingDevice_CompareOperator\>\`
**COMPARE_OP_NOT_EQUAL** = `5`{.docutils .literal}

\"Not equal\" comparison.

:ref:\`CompareOperator\<enum_RenderingDevice_CompareOperator\>\`
**COMPARE_OP_GREATER_OR_EQUAL** = `6`{.docutils .literal}

\"Greater than or equal\" comparison.

:ref:\`CompareOperator\<enum_RenderingDevice_CompareOperator\>\`
**COMPARE_OP_ALWAYS** = `7`{.docutils .literal}

\"Always\" comparison (opposite of
:ref:\`COMPARE_OP_NEVER\<class_RenderingDevice_constant_COMPARE_OP_NEVER\>\`).

:ref:\`CompareOperator\<enum_RenderingDevice_CompareOperator\>\`
**COMPARE_OP_MAX** = `8`{.docutils .literal}

Represents the size of the
:ref:\`CompareOperator\<enum_RenderingDevice_CompareOperator\>\` enum.

------------------------------------------------------------------------

enum **LogicOperation**:
:ref:\`🔗\<enum_RenderingDevice_LogicOperation\>\`

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_CLEAR** = `0`{.docutils .literal}

Clear logic operation (result is always `0`{.docutils .literal}). See
also
:ref:\`LOGIC_OP_SET\<class_RenderingDevice_constant_LOGIC_OP_SET\>\`.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_AND** = `1`{.docutils .literal}

AND logic operation.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_AND_REVERSE** = `2`{.docutils .literal}

AND logic operation with the *destination* operand being inverted. See
also
:ref:\`LOGIC_OP_AND_INVERTED\<class_RenderingDevice_constant_LOGIC_OP_AND_INVERTED\>\`.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_COPY** = `3`{.docutils .literal}

Copy logic operation (keeps the *source* value as-is). See also
:ref:\`LOGIC_OP_COPY_INVERTED\<class_RenderingDevice_constant_LOGIC_OP_COPY_INVERTED\>\`
and
:ref:\`LOGIC_OP_NO_OP\<class_RenderingDevice_constant_LOGIC_OP_NO_OP\>\`.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_AND_INVERTED** = `4`{.docutils .literal}

AND logic operation with the *source* operand being inverted. See also
:ref:\`LOGIC_OP_AND_REVERSE\<class_RenderingDevice_constant_LOGIC_OP_AND_REVERSE\>\`.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_NO_OP** = `5`{.docutils .literal}

No-op logic operation (keeps the *destination* value as-is). See also
:ref:\`LOGIC_OP_COPY\<class_RenderingDevice_constant_LOGIC_OP_COPY\>\`.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_XOR** = `6`{.docutils .literal}

Exclusive or (XOR) logic operation.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_OR** = `7`{.docutils .literal}

OR logic operation.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_NOR** = `8`{.docutils .literal}

Not-OR (NOR) logic operation.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_EQUIVALENT** = `9`{.docutils .literal}

Not-XOR (XNOR) logic operation.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_INVERT** = `10`{.docutils .literal}

Invert logic operation.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_OR_REVERSE** = `11`{.docutils .literal}

OR logic operation with the *destination* operand being inverted. See
also
:ref:\`LOGIC_OP_OR_REVERSE\<class_RenderingDevice_constant_LOGIC_OP_OR_REVERSE\>\`.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_COPY_INVERTED** = `12`{.docutils .literal}

NOT logic operation (inverts the value). See also
:ref:\`LOGIC_OP_COPY\<class_RenderingDevice_constant_LOGIC_OP_COPY\>\`.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_OR_INVERTED** = `13`{.docutils .literal}

OR logic operation with the *source* operand being inverted. See also
:ref:\`LOGIC_OP_OR_REVERSE\<class_RenderingDevice_constant_LOGIC_OP_OR_REVERSE\>\`.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_NAND** = `14`{.docutils .literal}

Not-AND (NAND) logic operation.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_SET** = `15`{.docutils .literal}

SET logic operation (result is always `1`{.docutils .literal}). See also
:ref:\`LOGIC_OP_CLEAR\<class_RenderingDevice_constant_LOGIC_OP_CLEAR\>\`.

:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\`
**LOGIC_OP_MAX** = `16`{.docutils .literal}

Represents the size of the
:ref:\`LogicOperation\<enum_RenderingDevice_LogicOperation\>\` enum.

------------------------------------------------------------------------

enum **BlendFactor**: :ref:\`🔗\<enum_RenderingDevice_BlendFactor\>\`

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_ZERO** = `0`{.docutils .literal}

Constant `0.0`{.docutils .literal} blend factor.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_ONE** = `1`{.docutils .literal}

Constant `1.0`{.docutils .literal} blend factor.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_SRC_COLOR** = `2`{.docutils .literal}

Color blend factor is `source color`{.docutils .literal}. Alpha blend
factor is `source alpha`{.docutils .literal}.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_ONE_MINUS_SRC_COLOR** = `3`{.docutils .literal}

Color blend factor is `1.0 - source color`{.docutils .literal}. Alpha
blend factor is `1.0 - source alpha`{.docutils .literal}.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_DST_COLOR** = `4`{.docutils .literal}

Color blend factor is `destination color`{.docutils .literal}. Alpha
blend factor is `destination alpha`{.docutils .literal}.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_ONE_MINUS_DST_COLOR** = `5`{.docutils .literal}

Color blend factor is `1.0 - destination color`{.docutils .literal}.
Alpha blend factor is `1.0 - destination alpha`{.docutils .literal}.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_SRC_ALPHA** = `6`{.docutils .literal}

Color and alpha blend factor is `source alpha`{.docutils .literal}.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_ONE_MINUS_SRC_ALPHA** = `7`{.docutils .literal}

Color and alpha blend factor is `1.0 - source alpha`{.docutils
.literal}.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_DST_ALPHA** = `8`{.docutils .literal}

Color and alpha blend factor is `destination alpha`{.docutils .literal}.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_ONE_MINUS_DST_ALPHA** = `9`{.docutils .literal}

Color and alpha blend factor is `1.0 - destination alpha`{.docutils
.literal}.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_CONSTANT_COLOR** = `10`{.docutils .literal}

Color blend factor is `blend constant color`{.docutils .literal}. Alpha
blend factor is `blend constant alpha`{.docutils .literal} (see
:ref:\`draw_list_set_blend_constants()\<class_RenderingDevice_method_draw_list_set_blend_constants\>\`).

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_ONE_MINUS_CONSTANT_COLOR** = `11`{.docutils .literal}

Color blend factor is `1.0 - blend constant color`{.docutils .literal}.
Alpha blend factor is `1.0 - blend constant alpha`{.docutils .literal}
(see
:ref:\`draw_list_set_blend_constants()\<class_RenderingDevice_method_draw_list_set_blend_constants\>\`).

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_CONSTANT_ALPHA** = `12`{.docutils .literal}

Color and alpha blend factor is `blend constant alpha`{.docutils
.literal} (see
:ref:\`draw_list_set_blend_constants()\<class_RenderingDevice_method_draw_list_set_blend_constants\>\`).

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_ONE_MINUS_CONSTANT_ALPHA** = `13`{.docutils .literal}

Color and alpha blend factor is `1.0 - blend constant alpha`{.docutils
.literal} (see
:ref:\`draw_list_set_blend_constants()\<class_RenderingDevice_method_draw_list_set_blend_constants\>\`).

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_SRC_ALPHA_SATURATE** = `14`{.docutils .literal}

Color blend factor is
`min(source alpha, 1.0 - destination alpha)`{.docutils .literal}. Alpha
blend factor is `1.0`{.docutils .literal}.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_SRC1_COLOR** = `15`{.docutils .literal}

Color blend factor is `second source color`{.docutils .literal}. Alpha
blend factor is `second source alpha`{.docutils .literal}. Only relevant
for dual-source blending.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_ONE_MINUS_SRC1_COLOR** = `16`{.docutils .literal}

Color blend factor is `1.0 - second source color`{.docutils .literal}.
Alpha blend factor is `1.0 - second source alpha`{.docutils .literal}.
Only relevant for dual-source blending.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_SRC1_ALPHA** = `17`{.docutils .literal}

Color and alpha blend factor is `second source alpha`{.docutils
.literal}. Only relevant for dual-source blending.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_ONE_MINUS_SRC1_ALPHA** = `18`{.docutils .literal}

Color and alpha blend factor is `1.0 - second source alpha`{.docutils
.literal}. Only relevant for dual-source blending.

:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\`
**BLEND_FACTOR_MAX** = `19`{.docutils .literal}

Represents the size of the
:ref:\`BlendFactor\<enum_RenderingDevice_BlendFactor\>\` enum.

------------------------------------------------------------------------

enum **BlendOperation**:
:ref:\`🔗\<enum_RenderingDevice_BlendOperation\>\`

:ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`
**BLEND_OP_ADD** = `0`{.docutils .literal}

Additive blending operation (`source + destination`{.docutils
.literal}).

:ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`
**BLEND_OP_SUBTRACT** = `1`{.docutils .literal}

Subtractive blending operation (`source - destination`{.docutils
.literal}).

:ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`
**BLEND_OP_REVERSE_SUBTRACT** = `2`{.docutils .literal}

Reverse subtractive blending operation (`destination - source`{.docutils
.literal}).

:ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`
**BLEND_OP_MINIMUM** = `3`{.docutils .literal}

Minimum blending operation (keep the lowest value of the two).

:ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`
**BLEND_OP_MAXIMUM** = `4`{.docutils .literal}

Maximum blending operation (keep the highest value of the two).

:ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\`
**BLEND_OP_MAX** = `5`{.docutils .literal}

Represents the size of the
:ref:\`BlendOperation\<enum_RenderingDevice_BlendOperation\>\` enum.

------------------------------------------------------------------------

flags **PipelineDynamicStateFlags**:
:ref:\`🔗\<enum_RenderingDevice_PipelineDynamicStateFlags\>\`

:ref:\`PipelineDynamicStateFlags\<enum_RenderingDevice_PipelineDynamicStateFlags\>\`
**DYNAMIC_STATE_LINE_WIDTH** = `1`{.docutils .literal}

Allows dynamically changing the width of rendering lines.

:ref:\`PipelineDynamicStateFlags\<enum_RenderingDevice_PipelineDynamicStateFlags\>\`
**DYNAMIC_STATE_DEPTH_BIAS** = `2`{.docutils .literal}

Allows dynamically changing the depth bias.

:ref:\`PipelineDynamicStateFlags\<enum_RenderingDevice_PipelineDynamicStateFlags\>\`
**DYNAMIC_STATE_BLEND_CONSTANTS** = `4`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`PipelineDynamicStateFlags\<enum_RenderingDevice_PipelineDynamicStateFlags\>\`
**DYNAMIC_STATE_DEPTH_BOUNDS** = `8`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`PipelineDynamicStateFlags\<enum_RenderingDevice_PipelineDynamicStateFlags\>\`
**DYNAMIC_STATE_STENCIL_COMPARE_MASK** = `16`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`PipelineDynamicStateFlags\<enum_RenderingDevice_PipelineDynamicStateFlags\>\`
**DYNAMIC_STATE_STENCIL_WRITE_MASK** = `32`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`PipelineDynamicStateFlags\<enum_RenderingDevice_PipelineDynamicStateFlags\>\`
**DYNAMIC_STATE_STENCIL_REFERENCE** = `64`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

enum **InitialAction**:
:ref:\`🔗\<enum_RenderingDevice_InitialAction\>\`

:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`
**INITIAL_ACTION_LOAD** = `0`{.docutils .literal}

**Deprecated:** Initial actions are solved automatically by
RenderingDevice.

Load the previous contents of the framebuffer.

:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`
**INITIAL_ACTION_CLEAR** = `1`{.docutils .literal}

**Deprecated:** Initial actions are solved automatically by
RenderingDevice.

Clear the whole framebuffer or its specified region.

:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`
**INITIAL_ACTION_DISCARD** = `2`{.docutils .literal}

**Deprecated:** Initial actions are solved automatically by
RenderingDevice.

Ignore the previous contents of the framebuffer. This is the fastest
option if you\'ll overwrite all of the pixels and don\'t need to read
any of them.

:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`
**INITIAL_ACTION_MAX** = `3`{.docutils .literal}

**Deprecated:** Initial actions are solved automatically by
RenderingDevice.

Represents the size of the
:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\` enum.

:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`
**INITIAL_ACTION_CLEAR_REGION** = `1`{.docutils .literal}

**Deprecated:** Initial actions are solved automatically by
RenderingDevice.

:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`
**INITIAL_ACTION_CLEAR_REGION_CONTINUE** = `1`{.docutils .literal}

**Deprecated:** Initial actions are solved automatically by
RenderingDevice.

:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`
**INITIAL_ACTION_KEEP** = `0`{.docutils .literal}

**Deprecated:** Initial actions are solved automatically by
RenderingDevice.

:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`
**INITIAL_ACTION_DROP** = `2`{.docutils .literal}

**Deprecated:** Initial actions are solved automatically by
RenderingDevice.

:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`
**INITIAL_ACTION_CONTINUE** = `0`{.docutils .literal}

**Deprecated:** Initial actions are solved automatically by
RenderingDevice.

------------------------------------------------------------------------

enum **FinalAction**: :ref:\`🔗\<enum_RenderingDevice_FinalAction\>\`

:ref:\`FinalAction\<enum_RenderingDevice_FinalAction\>\`
**FINAL_ACTION_STORE** = `0`{.docutils .literal}

**Deprecated:** Final actions are solved automatically by
RenderingDevice.

Store the result of the draw list in the framebuffer. This is generally
what you want to do.

:ref:\`FinalAction\<enum_RenderingDevice_FinalAction\>\`
**FINAL_ACTION_DISCARD** = `1`{.docutils .literal}

**Deprecated:** Final actions are solved automatically by
RenderingDevice.

Discard the contents of the framebuffer. This is the fastest option if
you don\'t need to use the results of the draw list.

:ref:\`FinalAction\<enum_RenderingDevice_FinalAction\>\`
**FINAL_ACTION_MAX** = `2`{.docutils .literal}

**Deprecated:** Final actions are solved automatically by
RenderingDevice.

Represents the size of the
:ref:\`FinalAction\<enum_RenderingDevice_FinalAction\>\` enum.

:ref:\`FinalAction\<enum_RenderingDevice_FinalAction\>\`
**FINAL_ACTION_READ** = `0`{.docutils .literal}

**Deprecated:** Final actions are solved automatically by
RenderingDevice.

:ref:\`FinalAction\<enum_RenderingDevice_FinalAction\>\`
**FINAL_ACTION_CONTINUE** = `0`{.docutils .literal}

**Deprecated:** Final actions are solved automatically by
RenderingDevice.

------------------------------------------------------------------------

enum **ShaderStage**: :ref:\`🔗\<enum_RenderingDevice_ShaderStage\>\`

:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`
**SHADER_STAGE_VERTEX** = `0`{.docutils .literal}

Vertex shader stage. This can be used to manipulate vertices from a
shader (but not create new vertices).

:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`
**SHADER_STAGE_FRAGMENT** = `1`{.docutils .literal}

Fragment shader stage (called \"pixel shader\" in Direct3D). This can be
used to manipulate pixels from a shader.

:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`
**SHADER_STAGE_TESSELATION_CONTROL** = `2`{.docutils .literal}

Tessellation control shader stage. This can be used to create additional
geometry from a shader.

:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`
**SHADER_STAGE_TESSELATION_EVALUATION** = `3`{.docutils .literal}

Tessellation evaluation shader stage. This can be used to create
additional geometry from a shader.

:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`
**SHADER_STAGE_COMPUTE** = `4`{.docutils .literal}

Compute shader stage. This can be used to run arbitrary computing tasks
in a shader, performing them on the GPU instead of the CPU.

:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`
**SHADER_STAGE_MAX** = `5`{.docutils .literal}

Represents the size of the
:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\` enum.

:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`
**SHADER_STAGE_VERTEX_BIT** = `1`{.docutils .literal}

Vertex shader stage bit (see also
:ref:\`SHADER_STAGE_VERTEX\<class_RenderingDevice_constant_SHADER_STAGE_VERTEX\>\`).

:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`
**SHADER_STAGE_FRAGMENT_BIT** = `2`{.docutils .literal}

Fragment shader stage bit (see also
:ref:\`SHADER_STAGE_FRAGMENT\<class_RenderingDevice_constant_SHADER_STAGE_FRAGMENT\>\`).

:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`
**SHADER_STAGE_TESSELATION_CONTROL_BIT** = `4`{.docutils .literal}

Tessellation control shader stage bit (see also
:ref:\`SHADER_STAGE_TESSELATION_CONTROL\<class_RenderingDevice_constant_SHADER_STAGE_TESSELATION_CONTROL\>\`).

:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`
**SHADER_STAGE_TESSELATION_EVALUATION_BIT** = `8`{.docutils .literal}

Tessellation evaluation shader stage bit (see also
:ref:\`SHADER_STAGE_TESSELATION_EVALUATION\<class_RenderingDevice_constant_SHADER_STAGE_TESSELATION_EVALUATION\>\`).

:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`
**SHADER_STAGE_COMPUTE_BIT** = `16`{.docutils .literal}

Compute shader stage bit (see also
:ref:\`SHADER_STAGE_COMPUTE\<class_RenderingDevice_constant_SHADER_STAGE_COMPUTE\>\`).

------------------------------------------------------------------------

enum **ShaderLanguage**:
:ref:\`🔗\<enum_RenderingDevice_ShaderLanguage\>\`

:ref:\`ShaderLanguage\<enum_RenderingDevice_ShaderLanguage\>\`
**SHADER_LANGUAGE_GLSL** = `0`{.docutils .literal}

Khronos\' GLSL shading language (used natively by OpenGL and Vulkan).
This is the language used for core Godot shaders.

:ref:\`ShaderLanguage\<enum_RenderingDevice_ShaderLanguage\>\`
**SHADER_LANGUAGE_HLSL** = `1`{.docutils .literal}

Microsoft\'s High-Level Shading Language (used natively by Direct3D, but
can also be used in Vulkan).

------------------------------------------------------------------------

enum **PipelineSpecializationConstantType**:
:ref:\`🔗\<enum_RenderingDevice_PipelineSpecializationConstantType\>\`

:ref:\`PipelineSpecializationConstantType\<enum_RenderingDevice_PipelineSpecializationConstantType\>\`
**PIPELINE_SPECIALIZATION_CONSTANT_TYPE_BOOL** = `0`{.docutils .literal}

Boolean specialization constant.

:ref:\`PipelineSpecializationConstantType\<enum_RenderingDevice_PipelineSpecializationConstantType\>\`
**PIPELINE_SPECIALIZATION_CONSTANT_TYPE_INT** = `1`{.docutils .literal}

Integer specialization constant.

:ref:\`PipelineSpecializationConstantType\<enum_RenderingDevice_PipelineSpecializationConstantType\>\`
**PIPELINE_SPECIALIZATION_CONSTANT_TYPE_FLOAT** = `2`{.docutils
.literal}

Floating-point specialization constant.

------------------------------------------------------------------------

enum **Features**: :ref:\`🔗\<enum_RenderingDevice_Features\>\`

:ref:\`Features\<enum_RenderingDevice_Features\>\`
**SUPPORTS_METALFX_SPATIAL** = `3`{.docutils .literal}

Support for MetalFX spatial upscaling.

:ref:\`Features\<enum_RenderingDevice_Features\>\`
**SUPPORTS_METALFX_TEMPORAL** = `4`{.docutils .literal}

Support for MetalFX temporal upscaling.

:ref:\`Features\<enum_RenderingDevice_Features\>\`
**SUPPORTS_BUFFER_DEVICE_ADDRESS** = `6`{.docutils .literal}

Features support for buffer device address extension.

:ref:\`Features\<enum_RenderingDevice_Features\>\`
**SUPPORTS_IMAGE_ATOMIC_32_BIT** = `7`{.docutils .literal}

Support for 32-bit image atomic operations.

------------------------------------------------------------------------

enum **Limit**: :ref:\`🔗\<enum_RenderingDevice_Limit\>\`

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_BOUND_UNIFORM_SETS** = `0`{.docutils .literal}

Maximum number of uniform sets that can be bound at a given time.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_FRAMEBUFFER_COLOR_ATTACHMENTS** = `1`{.docutils .literal}

Maximum number of color framebuffer attachments that can be used at a
given time.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_TEXTURES_PER_UNIFORM_SET** = `2`{.docutils .literal}

Maximum number of textures that can be used per uniform set.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_SAMPLERS_PER_UNIFORM_SET** = `3`{.docutils .literal}

Maximum number of samplers that can be used per uniform set.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_STORAGE_BUFFERS_PER_UNIFORM_SET** = `4`{.docutils .literal}

Maximum number of [storage
buffers](https://vkguide.dev/docs/chapter-4/storage_buffers/){.reference
.external} per uniform set.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_STORAGE_IMAGES_PER_UNIFORM_SET** = `5`{.docutils .literal}

Maximum number of storage images per uniform set.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_UNIFORM_BUFFERS_PER_UNIFORM_SET** = `6`{.docutils .literal}

Maximum number of uniform buffers per uniform set.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_DRAW_INDEXED_INDEX** = `7`{.docutils .literal}

Maximum index for an indexed draw command.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_FRAMEBUFFER_HEIGHT** = `8`{.docutils .literal}

Maximum height of a framebuffer (in pixels).

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_FRAMEBUFFER_WIDTH** = `9`{.docutils .literal}

Maximum width of a framebuffer (in pixels).

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_TEXTURE_ARRAY_LAYERS** = `10`{.docutils .literal}

Maximum number of texture array layers.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_TEXTURE_SIZE_1D** = `11`{.docutils .literal}

Maximum supported 1-dimensional texture size (in pixels on a single
axis).

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_TEXTURE_SIZE_2D** = `12`{.docutils .literal}

Maximum supported 2-dimensional texture size (in pixels on a single
axis).

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_TEXTURE_SIZE_3D** = `13`{.docutils .literal}

Maximum supported 3-dimensional texture size (in pixels on a single
axis).

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_TEXTURE_SIZE_CUBE** = `14`{.docutils .literal}

Maximum supported cubemap texture size (in pixels on a single axis of a
single face).

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_TEXTURES_PER_SHADER_STAGE** = `15`{.docutils .literal}

Maximum number of textures per shader stage.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_SAMPLERS_PER_SHADER_STAGE** = `16`{.docutils .literal}

Maximum number of samplers per shader stage.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_STORAGE_BUFFERS_PER_SHADER_STAGE** = `17`{.docutils
.literal}

Maximum number of [storage
buffers](https://vkguide.dev/docs/chapter-4/storage_buffers/){.reference
.external} per shader stage.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_STORAGE_IMAGES_PER_SHADER_STAGE** = `18`{.docutils .literal}

Maximum number of storage images per shader stage.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_UNIFORM_BUFFERS_PER_SHADER_STAGE** = `19`{.docutils
.literal}

Maximum number of uniform buffers per uniform set.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_PUSH_CONSTANT_SIZE** = `20`{.docutils .literal}

Maximum size of a push constant. A lot of devices are limited to 128
bytes, so try to avoid exceeding 128 bytes in push constants to ensure
compatibility even if your GPU is reporting a higher value.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_UNIFORM_BUFFER_SIZE** = `21`{.docutils .literal}

Maximum size of a uniform buffer.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_VERTEX_INPUT_ATTRIBUTE_OFFSET** = `22`{.docutils .literal}

Maximum vertex input attribute offset.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_VERTEX_INPUT_ATTRIBUTES** = `23`{.docutils .literal}

Maximum number of vertex input attributes.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_VERTEX_INPUT_BINDINGS** = `24`{.docutils .literal}

Maximum number of vertex input bindings.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_VERTEX_INPUT_BINDING_STRIDE** = `25`{.docutils .literal}

Maximum vertex input binding stride.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MIN_UNIFORM_BUFFER_OFFSET_ALIGNMENT** = `26`{.docutils .literal}

Minimum uniform buffer offset alignment.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_COMPUTE_SHARED_MEMORY_SIZE** = `27`{.docutils .literal}

Maximum shared memory size for compute shaders.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_COMPUTE_WORKGROUP_COUNT_X** = `28`{.docutils .literal}

Maximum number of workgroups for compute shaders on the X axis.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_COMPUTE_WORKGROUP_COUNT_Y** = `29`{.docutils .literal}

Maximum number of workgroups for compute shaders on the Y axis.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_COMPUTE_WORKGROUP_COUNT_Z** = `30`{.docutils .literal}

Maximum number of workgroups for compute shaders on the Z axis.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_COMPUTE_WORKGROUP_INVOCATIONS** = `31`{.docutils .literal}

Maximum number of workgroup invocations for compute shaders.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_COMPUTE_WORKGROUP_SIZE_X** = `32`{.docutils .literal}

Maximum workgroup size for compute shaders on the X axis.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_COMPUTE_WORKGROUP_SIZE_Y** = `33`{.docutils .literal}

Maximum workgroup size for compute shaders on the Y axis.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_COMPUTE_WORKGROUP_SIZE_Z** = `34`{.docutils .literal}

Maximum workgroup size for compute shaders on the Z axis.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_VIEWPORT_DIMENSIONS_X** = `35`{.docutils .literal}

Maximum viewport width (in pixels).

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_MAX_VIEWPORT_DIMENSIONS_Y** = `36`{.docutils .literal}

Maximum viewport height (in pixels).

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_METALFX_TEMPORAL_SCALER_MIN_SCALE** = `46`{.docutils .literal}

Returns the smallest value for
:ref:\`ProjectSettings.rendering/scaling_3d/scale\<class_ProjectSettings_property_rendering/scaling_3d/scale\>\`
when using the MetalFX temporal upscaler.

**Note:** The returned value is multiplied by a factor of
`1000000`{.docutils .literal} to preserve 6 digits of precision. It must
be divided by `1000000.0`{.docutils .literal} to convert the value to a
floating point number.

:ref:\`Limit\<enum_RenderingDevice_Limit\>\`
**LIMIT_METALFX_TEMPORAL_SCALER_MAX_SCALE** = `47`{.docutils .literal}

Returns the largest value for
:ref:\`ProjectSettings.rendering/scaling_3d/scale\<class_ProjectSettings_property_rendering/scaling_3d/scale\>\`
when using the MetalFX temporal upscaler.

**Note:** The returned value is multiplied by a factor of
`1000000`{.docutils .literal} to preserve 6 digits of precision. It must
be divided by `1000000.0`{.docutils .literal} to convert the value to a
floating point number.

------------------------------------------------------------------------

enum **MemoryType**: :ref:\`🔗\<enum_RenderingDevice_MemoryType\>\`

:ref:\`MemoryType\<enum_RenderingDevice_MemoryType\>\`
**MEMORY_TEXTURES** = `0`{.docutils .literal}

Memory taken by textures.

:ref:\`MemoryType\<enum_RenderingDevice_MemoryType\>\`
**MEMORY_BUFFERS** = `1`{.docutils .literal}

Memory taken by buffers.

:ref:\`MemoryType\<enum_RenderingDevice_MemoryType\>\` **MEMORY_TOTAL**
= `2`{.docutils .literal}

Total memory taken. This is greater than the sum of
:ref:\`MEMORY_TEXTURES\<class_RenderingDevice_constant_MEMORY_TEXTURES\>\`
and
:ref:\`MEMORY_BUFFERS\<class_RenderingDevice_constant_MEMORY_BUFFERS\>\`,
as it also includes miscellaneous memory usage.

------------------------------------------------------------------------

enum **BreadcrumbMarker**:
:ref:\`🔗\<enum_RenderingDevice_BreadcrumbMarker\>\`

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**NONE** = `0`{.docutils .literal}

No breadcrumb marker will be added.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**REFLECTION_PROBES** = `65536`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"REFLECTION_PROBES"`{.docutils .literal} for added context as
to when the crash occurred.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**SKY_PASS** = `131072`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"SKY_PASS"`{.docutils .literal} for added context as to when
the crash occurred.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**LIGHTMAPPER_PASS** = `196608`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"LIGHTMAPPER_PASS"`{.docutils .literal} for added context as to
when the crash occurred.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**SHADOW_PASS_DIRECTIONAL** = `262144`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"SHADOW_PASS_DIRECTIONAL"`{.docutils .literal} for added
context as to when the crash occurred.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**SHADOW_PASS_CUBE** = `327680`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"SHADOW_PASS_CUBE"`{.docutils .literal} for added context as to
when the crash occurred.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**OPAQUE_PASS** = `393216`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"OPAQUE_PASS"`{.docutils .literal} for added context as to when
the crash occurred.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**ALPHA_PASS** = `458752`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"ALPHA_PASS"`{.docutils .literal} for added context as to when
the crash occurred.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**TRANSPARENT_PASS** = `524288`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"TRANSPARENT_PASS"`{.docutils .literal} for added context as to
when the crash occurred.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**POST_PROCESSING_PASS** = `589824`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"POST_PROCESSING_PASS"`{.docutils .literal} for added context
as to when the crash occurred.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**BLIT_PASS** = `655360`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"BLIT_PASS"`{.docutils .literal} for added context as to when
the crash occurred.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**UI_PASS** = `720896`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"UI_PASS"`{.docutils .literal} for added context as to when the
crash occurred.

:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
**DEBUG_PASS** = `786432`{.docutils .literal}

During a GPU crash in dev or debug mode, Godot\'s error message will
include `"DEBUG_PASS"`{.docutils .literal} for added context as to when
the crash occurred.

------------------------------------------------------------------------

flags **DrawFlags**: :ref:\`🔗\<enum_RenderingDevice_DrawFlags\>\`

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_DEFAULT_ALL** = `0`{.docutils .literal}

Do not clear or ignore any attachments.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_COLOR_0** = `1`{.docutils .literal}

Clear the first color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_COLOR_1** = `2`{.docutils .literal}

Clear the second color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_COLOR_2** = `4`{.docutils .literal}

Clear the third color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_COLOR_3** = `8`{.docutils .literal}

Clear the fourth color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_COLOR_4** = `16`{.docutils .literal}

Clear the fifth color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_COLOR_5** = `32`{.docutils .literal}

Clear the sixth color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_COLOR_6** = `64`{.docutils .literal}

Clear the seventh color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_COLOR_7** = `128`{.docutils .literal}

Clear the eighth color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_COLOR_MASK** = `255`{.docutils .literal}

Mask for clearing all color attachments.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_COLOR_ALL** = `255`{.docutils .literal}

Clear all color attachments.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_COLOR_0** = `256`{.docutils .literal}

Ignore the previous contents of the first color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_COLOR_1** = `512`{.docutils .literal}

Ignore the previous contents of the second color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_COLOR_2** = `1024`{.docutils .literal}

Ignore the previous contents of the third color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_COLOR_3** = `2048`{.docutils .literal}

Ignore the previous contents of the fourth color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_COLOR_4** = `4096`{.docutils .literal}

Ignore the previous contents of the fifth color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_COLOR_5** = `8192`{.docutils .literal}

Ignore the previous contents of the sixth color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_COLOR_6** = `16384`{.docutils .literal}

Ignore the previous contents of the seventh color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_COLOR_7** = `32768`{.docutils .literal}

Ignore the previous contents of the eighth color attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_COLOR_MASK** = `65280`{.docutils .literal}

Mask for ignoring all the previous contents of the color attachments.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_COLOR_ALL** = `65280`{.docutils .literal}

Ignore the previous contents of all color attachments.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_DEPTH** = `65536`{.docutils .literal}

Clear the depth attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_DEPTH** = `131072`{.docutils .literal}

Ignore the previous contents of the depth attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_CLEAR_STENCIL** = `262144`{.docutils .literal}

Clear the stencil attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`
**DRAW_IGNORE_STENCIL** = `524288`{.docutils .literal}

Ignore the previous contents of the stencil attachment.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\` **DRAW_CLEAR_ALL**
= `327935`{.docutils .literal}

Clear all attachments.

:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\` **DRAW_IGNORE_ALL**
= `720640`{.docutils .literal}

Ignore the previous contents of all attachments.
:::::::::::::::::::::::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**INVALID_ID** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_RenderingDevice_constant_INVALID_ID\>\`

Returned by functions that return an ID if a value is invalid.

**INVALID_FORMAT_ID** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_RenderingDevice_constant_INVALID_FORMAT_ID\>\`

Returned by functions that return a format ID if a value is invalid.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **barrier**(from:
\|bitfield\|\[:ref:\`BarrierMask\<enum_RenderingDevice_BarrierMask\>\`\]
= 32767, to:
\|bitfield\|\[:ref:\`BarrierMask\<enum_RenderingDevice_BarrierMask\>\`\]
= 32767) :ref:\`🔗\<class_RenderingDevice_method_barrier\>\`

**Deprecated:** Barriers are automatically inserted by RenderingDevice.

This method does nothing.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **buffer_clear**(buffer:
:ref:\`RID\<class_RID\>\`, offset: :ref:\`int\<class_int\>\`,
size_bytes: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_buffer_clear\>\`

Clears the contents of the `buffer`{.docutils .literal}, clearing
`size_bytes`{.docutils .literal} bytes, starting at `offset`{.docutils
.literal}.

Prints an error if:

- the size isn\'t a multiple of four
- the region specified by `offset`{.docutils .literal} +
  `size_bytes`{.docutils .literal} exceeds the buffer
- a draw list is currently active (created by
  :ref:\`draw_list_begin()\<class_RenderingDevice_method_draw_list_begin\>\`)
- a compute list is currently active (created by
  :ref:\`compute_list_begin()\<class_RenderingDevice_method_compute_list_begin\>\`)

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **buffer_copy**(src_buffer:
:ref:\`RID\<class_RID\>\`, dst_buffer: :ref:\`RID\<class_RID\>\`,
src_offset: :ref:\`int\<class_int\>\`, dst_offset:
:ref:\`int\<class_int\>\`, size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_buffer_copy\>\`

Copies `size`{.docutils .literal} bytes from the `src_buffer`{.docutils
.literal} at `src_offset`{.docutils .literal} into
`dst_buffer`{.docutils .literal} at `dst_offset`{.docutils .literal}.

Prints an error if:

- `size`{.docutils .literal} exceeds the size of either
  `src_buffer`{.docutils .literal} or `dst_buffer`{.docutils .literal}
  at their corresponding offsets
- a draw list is currently active (created by
  :ref:\`draw_list_begin()\<class_RenderingDevice_method_draw_list_begin\>\`)
- a compute list is currently active (created by
  :ref:\`compute_list_begin()\<class_RenderingDevice_method_compute_list_begin\>\`)

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**buffer_get_data**(buffer: :ref:\`RID\<class_RID\>\`, offset_bytes:
:ref:\`int\<class_int\>\` = 0, size_bytes: :ref:\`int\<class_int\>\` =
0) :ref:\`🔗\<class_RenderingDevice_method_buffer_get_data\>\`

Returns a copy of the data of the specified `buffer`{.docutils
.literal}, optionally `offset_bytes`{.docutils .literal} and
`size_bytes`{.docutils .literal} can be set to copy only a portion of
the buffer.

**Note:** This method will block the GPU from working until the data is
retrieved. Refer to
:ref:\`buffer_get_data_async()\<class_RenderingDevice_method_buffer_get_data_async\>\`
for an alternative that returns the data in more performant way.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**buffer_get_data_async**(buffer: :ref:\`RID\<class_RID\>\`, callback:
:ref:\`Callable\<class_Callable\>\`, offset_bytes:
:ref:\`int\<class_int\>\` = 0, size_bytes: :ref:\`int\<class_int\>\` =
0) :ref:\`🔗\<class_RenderingDevice_method_buffer_get_data_async\>\`

Asynchronous version of
:ref:\`buffer_get_data()\<class_RenderingDevice_method_buffer_get_data\>\`.
RenderingDevice will call `callback`{.docutils .literal} in a certain
amount of frames with the data the buffer had at the time of the
request.

**Note:** At the moment, the delay corresponds to the amount of frames
specified by
:ref:\`ProjectSettings.rendering/rendering_device/vsync/frame_queue_size\<class_ProjectSettings_property_rendering/rendering_device/vsync/frame_queue_size\>\`.

**Note:** Downloading large buffers can have a prohibitive cost for
real-time even when using the asynchronous method due to hardware
bandwidth limitations. When dealing with large resources, you can adjust
settings such as
:ref:\`ProjectSettings.rendering/rendering_device/staging_buffer/block_size_kb\<class_ProjectSettings_property_rendering/rendering_device/staging_buffer/block_size_kb\>\`
to improve the transfer speed at the cost of extra memory.

``` literal-block

func _buffer_get_data_callback(array):
    value = array.decode_u32(0)

...

rd.buffer_get_data_async(buffer, _buffer_get_data_callback)
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **buffer_get_device_address**(buffer:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_buffer_get_device_address\>\`

Returns the address of the given `buffer`{.docutils .literal} which can
be passed to shaders in any way to access underlying data. Buffer must
have been created with this feature enabled.

**Note:** You must check that the GPU supports this functionality by
calling
:ref:\`has_feature()\<class_RenderingDevice_method_has_feature\>\` with
:ref:\`SUPPORTS_BUFFER_DEVICE_ADDRESS\<class_RenderingDevice_constant_SUPPORTS_BUFFER_DEVICE_ADDRESS\>\`
as a parameter.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **buffer_update**(buffer:
:ref:\`RID\<class_RID\>\`, offset: :ref:\`int\<class_int\>\`,
size_bytes: :ref:\`int\<class_int\>\`, data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_RenderingDevice_method_buffer_update\>\`

Updates a region of `size_bytes`{.docutils .literal} bytes, starting at
`offset`{.docutils .literal}, in the buffer, with the specified
`data`{.docutils .literal}.

Prints an error if:

- the region specified by `offset`{.docutils .literal} +
  `size_bytes`{.docutils .literal} exceeds the buffer
- a draw list is currently active (created by
  :ref:\`draw_list_begin()\<class_RenderingDevice_method_draw_list_begin\>\`)
- a compute list is currently active (created by
  :ref:\`compute_list_begin()\<class_RenderingDevice_method_compute_list_begin\>\`)

------------------------------------------------------------------------

\|void\| **capture_timestamp**(name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_RenderingDevice_method_capture_timestamp\>\`

Creates a timestamp marker with the specified `name`{.docutils
.literal}. This is used for performance reporting with the
:ref:\`get_captured_timestamp_cpu_time()\<class_RenderingDevice_method_get_captured_timestamp_cpu_time\>\`,
:ref:\`get_captured_timestamp_gpu_time()\<class_RenderingDevice_method_get_captured_timestamp_gpu_time\>\`
and
:ref:\`get_captured_timestamp_name()\<class_RenderingDevice_method_get_captured_timestamp_name\>\`
methods.

------------------------------------------------------------------------

\|void\| **compute_list_add_barrier**(compute_list:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_compute_list_add_barrier\>\`

Raises a Vulkan compute barrier in the specified
`compute_list`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **compute_list_begin**()
:ref:\`🔗\<class_RenderingDevice_method_compute_list_begin\>\`

Starts a list of compute commands created with the `compute_*`{.docutils
.literal} methods. The returned value should be passed to other
`compute_list_*`{.docutils .literal} functions.

Multiple compute lists cannot be created at the same time; you must
finish the previous compute list first using
:ref:\`compute_list_end()\<class_RenderingDevice_method_compute_list_end\>\`.

A simple compute operation might look like this (code is not a complete
example):

``` literal-block

var rd = RenderingDevice.new()
var compute_list = rd.compute_list_begin()

rd.compute_list_bind_compute_pipeline(compute_list, compute_shader_dilate_pipeline)
rd.compute_list_bind_uniform_set(compute_list, compute_base_uniform_set, 0)
rd.compute_list_bind_uniform_set(compute_list, dilate_uniform_set, 1)

for i in atlas_slices:
    rd.compute_list_set_push_constant(compute_list, push_constant, push_constant.size())
    rd.compute_list_dispatch(compute_list, group_size.x, group_size.y, group_size.z)
    # No barrier, let them run all together.

rd.compute_list_end()
```

------------------------------------------------------------------------

\|void\| **compute_list_bind_compute_pipeline**(compute_list:
:ref:\`int\<class_int\>\`, compute_pipeline: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_compute_list_bind_compute_pipeline\>\`

Tells the GPU what compute pipeline to use when processing the compute
list. If the shader has changed since the last time this function was
called, Godot will unbind all descriptor sets and will re-bind them
inside
:ref:\`compute_list_dispatch()\<class_RenderingDevice_method_compute_list_dispatch\>\`.

------------------------------------------------------------------------

\|void\| **compute_list_bind_uniform_set**(compute_list:
:ref:\`int\<class_int\>\`, uniform_set: :ref:\`RID\<class_RID\>\`,
set_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_compute_list_bind_uniform_set\>\`

Binds the `uniform_set`{.docutils .literal} to this
`compute_list`{.docutils .literal}. Godot ensures that all textures in
the uniform set have the correct Vulkan access masks. If Godot had to
change access masks of textures, it will raise a Vulkan image memory
barrier.

------------------------------------------------------------------------

\|void\| **compute_list_dispatch**(compute_list:
:ref:\`int\<class_int\>\`, x_groups: :ref:\`int\<class_int\>\`,
y_groups: :ref:\`int\<class_int\>\`, z_groups:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_compute_list_dispatch\>\`

Submits the compute list for processing on the GPU. This is the compute
equivalent to
:ref:\`draw_list_draw()\<class_RenderingDevice_method_draw_list_draw\>\`.

------------------------------------------------------------------------

\|void\| **compute_list_dispatch_indirect**(compute_list:
:ref:\`int\<class_int\>\`, buffer: :ref:\`RID\<class_RID\>\`, offset:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_compute_list_dispatch_indirect\>\`

Submits the compute list for processing on the GPU with the given group
counts stored in the `buffer`{.docutils .literal} at `offset`{.docutils
.literal}. Buffer must have been created with
:ref:\`STORAGE_BUFFER_USAGE_DISPATCH_INDIRECT\<class_RenderingDevice_constant_STORAGE_BUFFER_USAGE_DISPATCH_INDIRECT\>\`
flag.

------------------------------------------------------------------------

\|void\| **compute_list_end**()
:ref:\`🔗\<class_RenderingDevice_method_compute_list_end\>\`

Finishes a list of compute commands created with the
`compute_*`{.docutils .literal} methods.

------------------------------------------------------------------------

\|void\| **compute_list_set_push_constant**(compute_list:
:ref:\`int\<class_int\>\`, buffer:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, size_bytes:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_compute_list_set_push_constant\>\`

Sets the push constant data to `buffer`{.docutils .literal} for the
specified `compute_list`{.docutils .literal}. The shader determines how
this binary data is used. The buffer\'s size in bytes must also be
specified in `size_bytes`{.docutils .literal} (this can be obtained by
calling the
:ref:\`PackedByteArray.size()\<class_PackedByteArray_method_size\>\`
method on the passed `buffer`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **compute_pipeline_create**(shader:
:ref:\`RID\<class_RID\>\`, specialization_constants:
:ref:\`Array\<class_Array\>\`\[:ref:\`RDPipelineSpecializationConstant\<class_RDPipelineSpecializationConstant\>\`\]
= \[\])
:ref:\`🔗\<class_RenderingDevice_method_compute_pipeline_create\>\`

Creates a new compute pipeline. It can be accessed with the RID that is
returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

This will be freed automatically when the `shader`{.docutils .literal}
is freed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**compute_pipeline_is_valid**(compute_pipeline:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_compute_pipeline_is_valid\>\`

Returns `true`{.docutils .literal} if the compute pipeline specified by
the `compute_pipeline`{.docutils .literal} RID is valid,
`false`{.docutils .literal} otherwise.

------------------------------------------------------------------------

:ref:\`RenderingDevice\<class_RenderingDevice\>\`
**create_local_device**()
:ref:\`🔗\<class_RenderingDevice_method_create_local_device\>\`

Create a new local **RenderingDevice**. This is most useful for
performing compute operations on the GPU independently from the rest of
the engine.

------------------------------------------------------------------------

\|void\| **draw_command_begin_label**(name:
:ref:\`String\<class_String\>\`, color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_RenderingDevice_method_draw_command_begin_label\>\`

Create a command buffer debug label region that can be displayed in
third-party tools such as [RenderDoc](https://renderdoc.org/){.reference
.external}. All regions must be ended with a
:ref:\`draw_command_end_label()\<class_RenderingDevice_method_draw_command_end_label\>\`
call. When viewed from the linear series of submissions to a single
queue, calls to
:ref:\`draw_command_begin_label()\<class_RenderingDevice_method_draw_command_begin_label\>\`
and
:ref:\`draw_command_end_label()\<class_RenderingDevice_method_draw_command_end_label\>\`
must be matched and balanced.

The `VK_EXT_DEBUG_UTILS_EXTENSION_NAME`{.docutils .literal} Vulkan
extension must be available and enabled for command buffer debug label
region to work. See also
:ref:\`draw_command_end_label()\<class_RenderingDevice_method_draw_command_end_label\>\`.

------------------------------------------------------------------------

\|void\| **draw_command_end_label**()
:ref:\`🔗\<class_RenderingDevice_method_draw_command_end_label\>\`

Ends the command buffer debug label region started by a
:ref:\`draw_command_begin_label()\<class_RenderingDevice_method_draw_command_begin_label\>\`
call.

------------------------------------------------------------------------

\|void\| **draw_command_insert_label**(name:
:ref:\`String\<class_String\>\`, color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_RenderingDevice_method_draw_command_insert_label\>\`

**Deprecated:** Inserting labels no longer applies due to command
reordering.

This method does nothing.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **draw_list_begin**(framebuffer:
:ref:\`RID\<class_RID\>\`, draw_flags:
\|bitfield\|\[:ref:\`DrawFlags\<enum_RenderingDevice_DrawFlags\>\`\] =
0, clear_color_values:
:ref:\`PackedColorArray\<class_PackedColorArray\>\` =
PackedColorArray(), clear_depth_value: :ref:\`float\<class_float\>\` =
1.0, clear_stencil_value: :ref:\`int\<class_int\>\` = 0, region:
:ref:\`Rect2\<class_Rect2\>\` = Rect2(0, 0, 0, 0), breadcrumb:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_RenderingDevice_method_draw_list_begin\>\`

Starts a list of raster drawing commands created with the
`draw_*`{.docutils .literal} methods. The returned value should be
passed to other `draw_list_*`{.docutils .literal} functions.

Multiple draw lists cannot be created at the same time; you must finish
the previous draw list first using
:ref:\`draw_list_end()\<class_RenderingDevice_method_draw_list_end\>\`.

A simple drawing operation might look like this (code is not a complete
example):

``` literal-block

var rd = RenderingDevice.new()
var clear_colors = PackedColorArray([Color(0, 0, 0, 0), Color(0, 0, 0, 0), Color(0, 0, 0, 0)])
var draw_list = rd.draw_list_begin(framebuffers[i], RenderingDevice.CLEAR_COLOR_ALL, clear_colors, true, 1.0f, true, 0, Rect2(), RenderingDevice.OPAQUE_PASS)

# Draw opaque.
rd.draw_list_bind_render_pipeline(draw_list, raster_pipeline)
rd.draw_list_bind_uniform_set(draw_list, raster_base_uniform, 0)
rd.draw_list_set_push_constant(draw_list, raster_push_constant, raster_push_constant.size())
rd.draw_list_draw(draw_list, false, 1, slice_triangle_count[i] * 3)
# Draw wire.
rd.draw_list_bind_render_pipeline(draw_list, raster_pipeline_wire)
rd.draw_list_bind_uniform_set(draw_list, raster_base_uniform, 0)
rd.draw_list_set_push_constant(draw_list, raster_push_constant, raster_push_constant.size())
rd.draw_list_draw(draw_list, false, 1, slice_triangle_count[i] * 3)

rd.draw_list_end()
```

The `draw_flags`{.docutils .literal} indicates if the texture
attachments of the framebuffer should be cleared or ignored. Only one of
the two flags can be used for each individual attachment. Ignoring an
attachment means that any contents that existed before the draw list
will be completely discarded, reducing the memory bandwidth used by the
render pass but producing garbage results if the pixels aren\'t
replaced. The default behavior allows the engine to figure out the right
operation to use if the texture is discardable, which can result in
increased performance. See
:ref:\`RDTextureFormat\<class_RDTextureFormat\>\` or
:ref:\`texture_set_discardable()\<class_RenderingDevice_method_texture_set_discardable\>\`.

The `breadcrumb`{.docutils .literal} parameter can be an arbitrary
32-bit integer that is useful to diagnose GPU crashes. If Godot is built
in dev or debug mode; when the GPU crashes Godot will dump all shaders
that were being executed at the time of the crash and the breadcrumb is
useful to diagnose what passes did those shaders belong to.

It does not affect rendering behavior and can be set to 0. It is
recommended to use
:ref:\`BreadcrumbMarker\<enum_RenderingDevice_BreadcrumbMarker\>\`
enumerations for consistency but it\'s not required. It is also possible
to use bitwise operations to add extra data. e.g.

``` literal-block

rd.draw_list_begin(fb[i], RenderingDevice.CLEAR_COLOR_ALL, clear_colors, true, 1.0f, true, 0, Rect2(), RenderingDevice.OPAQUE_PASS | 5)
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **draw_list_begin_for_screen**(screen:
:ref:\`int\<class_int\>\` = 0, clear_color:
:ref:\`Color\<class_Color\>\` = Color(0, 0, 0, 1))
:ref:\`🔗\<class_RenderingDevice_method_draw_list_begin_for_screen\>\`

High-level variant of
:ref:\`draw_list_begin()\<class_RenderingDevice_method_draw_list_begin\>\`,
with the parameters automatically being adjusted for drawing onto the
window specified by the `screen`{.docutils .literal} ID.

**Note:** Cannot be used with local RenderingDevices, as these don\'t
have a screen. If called on a local RenderingDevice,
:ref:\`draw_list_begin_for_screen()\<class_RenderingDevice_method_draw_list_begin_for_screen\>\`
returns
:ref:\`INVALID_ID\<class_RenderingDevice_constant_INVALID_ID\>\`.

------------------------------------------------------------------------

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
**draw_list_begin_split**(framebuffer: :ref:\`RID\<class_RID\>\`,
splits: :ref:\`int\<class_int\>\`, initial_color_action:
:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`,
final_color_action:
:ref:\`FinalAction\<enum_RenderingDevice_FinalAction\>\`,
initial_depth_action:
:ref:\`InitialAction\<enum_RenderingDevice_InitialAction\>\`,
final_depth_action:
:ref:\`FinalAction\<enum_RenderingDevice_FinalAction\>\`,
clear_color_values: :ref:\`PackedColorArray\<class_PackedColorArray\>\`
= PackedColorArray(), clear_depth: :ref:\`float\<class_float\>\` = 1.0,
clear_stencil: :ref:\`int\<class_int\>\` = 0, region:
:ref:\`Rect2\<class_Rect2\>\` = Rect2(0, 0, 0, 0), storage_textures:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\] = \[\])
:ref:\`🔗\<class_RenderingDevice_method_draw_list_begin_split\>\`

**Deprecated:** Split draw lists are used automatically by
RenderingDevice.

This method does nothing and always returns an empty
:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`.

------------------------------------------------------------------------

\|void\| **draw_list_bind_index_array**(draw_list:
:ref:\`int\<class_int\>\`, index_array: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_draw_list_bind_index_array\>\`

Binds `index_array`{.docutils .literal} to the specified
`draw_list`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **draw_list_bind_render_pipeline**(draw_list:
:ref:\`int\<class_int\>\`, render_pipeline: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_draw_list_bind_render_pipeline\>\`

Binds `render_pipeline`{.docutils .literal} to the specified
`draw_list`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **draw_list_bind_uniform_set**(draw_list:
:ref:\`int\<class_int\>\`, uniform_set: :ref:\`RID\<class_RID\>\`,
set_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_draw_list_bind_uniform_set\>\`

Binds `uniform_set`{.docutils .literal} to the specified
`draw_list`{.docutils .literal}. A `set_index`{.docutils .literal} must
also be specified, which is an identifier starting from `0`{.docutils
.literal} that must match the one expected by the draw list.

------------------------------------------------------------------------

\|void\| **draw_list_bind_vertex_array**(draw_list:
:ref:\`int\<class_int\>\`, vertex_array: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_draw_list_bind_vertex_array\>\`

Binds `vertex_array`{.docutils .literal} to the specified
`draw_list`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **draw_list_bind_vertex_buffers_format**(draw_list:
:ref:\`int\<class_int\>\`, vertex_format: :ref:\`int\<class_int\>\`,
vertex_count: :ref:\`int\<class_int\>\`, vertex_buffers:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], offsets:
:ref:\`PackedInt64Array\<class_PackedInt64Array\>\` =
PackedInt64Array())
:ref:\`🔗\<class_RenderingDevice_method_draw_list_bind_vertex_buffers_format\>\`

Binds a set of `vertex_buffers`{.docutils .literal} directly to the
specified `draw_list`{.docutils .literal} using
`vertex_format`{.docutils .literal} without creating a vertex array RID.
Provide the number of vertices in `vertex_count`{.docutils .literal};
optional per-buffer byte `offsets`{.docutils .literal} may also be
supplied.

------------------------------------------------------------------------

\|void\| **draw_list_disable_scissor**(draw_list:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_draw_list_disable_scissor\>\`

Removes and disables the scissor rectangle for the specified
`draw_list`{.docutils .literal}. See also
:ref:\`draw_list_enable_scissor()\<class_RenderingDevice_method_draw_list_enable_scissor\>\`.

------------------------------------------------------------------------

\|void\| **draw_list_draw**(draw_list: :ref:\`int\<class_int\>\`,
use_indices: :ref:\`bool\<class_bool\>\`, instances:
:ref:\`int\<class_int\>\`, procedural_vertex_count:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_RenderingDevice_method_draw_list_draw\>\`

Submits `draw_list`{.docutils .literal} for rendering on the GPU. This
is the raster equivalent to
:ref:\`compute_list_dispatch()\<class_RenderingDevice_method_compute_list_dispatch\>\`.

------------------------------------------------------------------------

\|void\| **draw_list_draw_indirect**(draw_list:
:ref:\`int\<class_int\>\`, use_indices: :ref:\`bool\<class_bool\>\`,
buffer: :ref:\`RID\<class_RID\>\`, offset: :ref:\`int\<class_int\>\` =
0, draw_count: :ref:\`int\<class_int\>\` = 1, stride:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_RenderingDevice_method_draw_list_draw_indirect\>\`

Submits `draw_list`{.docutils .literal} for rendering on the GPU with
the given parameters stored in the `buffer`{.docutils .literal} at
`offset`{.docutils .literal}. Parameters being integers: vertex count,
instance count, first vertex, first instance. And when using indices:
index count, instance count, first index, vertex offset, first instance.
Buffer must have been created with
:ref:\`STORAGE_BUFFER_USAGE_DISPATCH_INDIRECT\<class_RenderingDevice_constant_STORAGE_BUFFER_USAGE_DISPATCH_INDIRECT\>\`
flag.

------------------------------------------------------------------------

\|void\| **draw_list_enable_scissor**(draw_list:
:ref:\`int\<class_int\>\`, rect: :ref:\`Rect2\<class_Rect2\>\` =
Rect2(0, 0, 0, 0))
:ref:\`🔗\<class_RenderingDevice_method_draw_list_enable_scissor\>\`

Creates a scissor rectangle and enables it for the specified
`draw_list`{.docutils .literal}. Scissor rectangles are used for
clipping by discarding fragments that fall outside a specified
rectangular portion of the screen. See also
:ref:\`draw_list_disable_scissor()\<class_RenderingDevice_method_draw_list_disable_scissor\>\`.

**Note:** The specified `rect`{.docutils .literal} is automatically
intersected with the screen\'s dimensions, which means it cannot exceed
the screen\'s dimensions.

------------------------------------------------------------------------

\|void\| **draw_list_end**()
:ref:\`🔗\<class_RenderingDevice_method_draw_list_end\>\`

Finishes a list of raster drawing commands created with the
`draw_*`{.docutils .literal} methods.

------------------------------------------------------------------------

\|void\| **draw_list_set_blend_constants**(draw_list:
:ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_RenderingDevice_method_draw_list_set_blend_constants\>\`

Sets blend constants for the specified `draw_list`{.docutils .literal}
to `color`{.docutils .literal}. Blend constants are used only if the
graphics pipeline is created with
:ref:\`DYNAMIC_STATE_BLEND_CONSTANTS\<class_RenderingDevice_constant_DYNAMIC_STATE_BLEND_CONSTANTS\>\`
flag set.

------------------------------------------------------------------------

\|void\| **draw_list_set_push_constant**(draw_list:
:ref:\`int\<class_int\>\`, buffer:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, size_bytes:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_draw_list_set_push_constant\>\`

Sets the push constant data to `buffer`{.docutils .literal} for the
specified `draw_list`{.docutils .literal}. The shader determines how
this binary data is used. The buffer\'s size in bytes must also be
specified in `size_bytes`{.docutils .literal} (this can be obtained by
calling the
:ref:\`PackedByteArray.size()\<class_PackedByteArray_method_size\>\`
method on the passed `buffer`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **draw_list_switch_to_next_pass**()
:ref:\`🔗\<class_RenderingDevice_method_draw_list_switch_to_next_pass\>\`

Switches to the next draw pass.

------------------------------------------------------------------------

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
**draw_list_switch_to_next_pass_split**(splits:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_draw_list_switch_to_next_pass_split\>\`

**Deprecated:** Split draw lists are used automatically by
RenderingDevice.

This method does nothing and always returns an empty
:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **framebuffer_create**(textures:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\],
validate_with_format: :ref:\`int\<class_int\>\` = -1, view_count:
:ref:\`int\<class_int\>\` = 1)
:ref:\`🔗\<class_RenderingDevice_method_framebuffer_create\>\`

Creates a new framebuffer. It can be accessed with the RID that is
returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

This will be freed automatically when any of the `textures`{.docutils
.literal} is freed.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **framebuffer_create_empty**(size:
:ref:\`Vector2i\<class_Vector2i\>\`, samples:
:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\` = 0,
validate_with_format: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_RenderingDevice_method_framebuffer_create_empty\>\`

Creates a new empty framebuffer. It can be accessed with the RID that is
returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **framebuffer_create_multipass**(textures:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], passes:
:ref:\`Array\<class_Array\>\`\[:ref:\`RDFramebufferPass\<class_RDFramebufferPass\>\`\],
validate_with_format: :ref:\`int\<class_int\>\` = -1, view_count:
:ref:\`int\<class_int\>\` = 1)
:ref:\`🔗\<class_RenderingDevice_method_framebuffer_create_multipass\>\`

Creates a new multipass framebuffer. It can be accessed with the RID
that is returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

This will be freed automatically when any of the `textures`{.docutils
.literal} is freed.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **framebuffer_format_create**(attachments:
:ref:\`Array\<class_Array\>\`\[:ref:\`RDAttachmentFormat\<class_RDAttachmentFormat\>\`\],
view_count: :ref:\`int\<class_int\>\` = 1)
:ref:\`🔗\<class_RenderingDevice_method_framebuffer_format_create\>\`

Creates a new framebuffer format with the specified
`attachments`{.docutils .literal} and `view_count`{.docutils .literal}.
Returns the new framebuffer\'s unique framebuffer format ID.

If `view_count`{.docutils .literal} is greater than or equal to
`2`{.docutils .literal}, enables multiview which is used for VR
rendering. This requires support for the Vulkan multiview extension.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **framebuffer_format_create_empty**(samples:
:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\` = 0)
:ref:\`🔗\<class_RenderingDevice_method_framebuffer_format_create_empty\>\`

Creates a new empty framebuffer format with the specified number of
`samples`{.docutils .literal} and returns its ID.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**framebuffer_format_create_multipass**(attachments:
:ref:\`Array\<class_Array\>\`\[:ref:\`RDAttachmentFormat\<class_RDAttachmentFormat\>\`\],
passes:
:ref:\`Array\<class_Array\>\`\[:ref:\`RDFramebufferPass\<class_RDFramebufferPass\>\`\],
view_count: :ref:\`int\<class_int\>\` = 1)
:ref:\`🔗\<class_RenderingDevice_method_framebuffer_format_create_multipass\>\`

Creates a multipass framebuffer format with the specified
`attachments`{.docutils .literal}, `passes`{.docutils .literal} and
`view_count`{.docutils .literal} and returns its ID. If
`view_count`{.docutils .literal} is greater than or equal to
`2`{.docutils .literal}, enables multiview which is used for VR
rendering. This requires support for the Vulkan multiview extension.

------------------------------------------------------------------------

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**framebuffer_format_get_texture_samples**(format:
:ref:\`int\<class_int\>\`, render_pass: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_RenderingDevice_method_framebuffer_format_get_texture_samples\>\`

Returns the number of texture samples used for the given framebuffer
`format`{.docutils .literal} ID (returned by
:ref:\`framebuffer_get_format()\<class_RenderingDevice_method_framebuffer_get_format\>\`).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **framebuffer_get_format**(framebuffer:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_framebuffer_get_format\>\`

Returns the format ID of the framebuffer specified by the
`framebuffer`{.docutils .literal} RID. This ID is guaranteed to be
unique for the same formats and does not need to be freed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **framebuffer_is_valid**(framebuffer:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_framebuffer_is_valid\>\`

Returns `true`{.docutils .literal} if the framebuffer specified by the
`framebuffer`{.docutils .literal} RID is valid, `false`{.docutils
.literal} otherwise.

------------------------------------------------------------------------

\|void\| **free_rid**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_free_rid\>\`

Tries to free an object in the RenderingDevice. To avoid memory leaks,
this should be called after using an object as memory management does
not occur automatically when using RenderingDevice directly.

------------------------------------------------------------------------

\|void\| **full_barrier**()
:ref:\`🔗\<class_RenderingDevice_method_full_barrier\>\`

**Deprecated:** Barriers are automatically inserted by RenderingDevice.

This method does nothing.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_captured_timestamp_cpu_time**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_captured_timestamp_cpu_time\>\`

Returns the timestamp in CPU time for the rendering step specified by
`index`{.docutils .literal} (in microseconds since the engine started).
See also
:ref:\`get_captured_timestamp_gpu_time()\<class_RenderingDevice_method_get_captured_timestamp_gpu_time\>\`
and
:ref:\`capture_timestamp()\<class_RenderingDevice_method_capture_timestamp\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_captured_timestamp_gpu_time**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_captured_timestamp_gpu_time\>\`

Returns the timestamp in GPU time for the rendering step specified by
`index`{.docutils .literal} (in microseconds since the engine started).
See also
:ref:\`get_captured_timestamp_cpu_time()\<class_RenderingDevice_method_get_captured_timestamp_cpu_time\>\`
and
:ref:\`capture_timestamp()\<class_RenderingDevice_method_capture_timestamp\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_captured_timestamp_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_captured_timestamp_name\>\`

Returns the timestamp\'s name for the rendering step specified by
`index`{.docutils .literal}. See also
:ref:\`capture_timestamp()\<class_RenderingDevice_method_capture_timestamp\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_captured_timestamps_count**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_captured_timestamps_count\>\`

Returns the total number of timestamps (rendering steps) available for
profiling.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_captured_timestamps_frame**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_captured_timestamps_frame\>\`

Returns the index of the last frame rendered that has rendering
timestamps available for querying.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_device_allocation_count**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_device_allocation_count\>\`

Returns how many allocations the GPU has performed for internal driver
structures.

This is only used by Vulkan in debug builds and can return 0 when this
information is not tracked or unknown.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_device_allocs_by_object_type**(type:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_device_allocs_by_object_type\>\`

Same as
:ref:\`get_device_allocation_count()\<class_RenderingDevice_method_get_device_allocation_count\>\`
but filtered for a given object type.

The type argument must be in range
`[0; get_tracked_object_type_count - 1]`{.docutils .literal}. If
:ref:\`get_tracked_object_type_count()\<class_RenderingDevice_method_get_tracked_object_type_count\>\`
is 0, then type argument is ignored and always returns 0.

This is only used by Vulkan in debug builds and can return 0 when this
information is not tracked or unknown.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_device_memory_by_object_type**(type:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_device_memory_by_object_type\>\`

Same as
:ref:\`get_device_total_memory()\<class_RenderingDevice_method_get_device_total_memory\>\`
but filtered for a given object type.

The type argument must be in range
`[0; get_tracked_object_type_count - 1]`{.docutils .literal}. If
:ref:\`get_tracked_object_type_count()\<class_RenderingDevice_method_get_tracked_object_type_count\>\`
is 0, then type argument is ignored and always returns 0.

This is only used by Vulkan in debug builds and can return 0 when this
information is not tracked or unknown.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_device_name**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_device_name\>\`

Returns the name of the video adapter (e.g. \"GeForce GTX
1080/PCIe/SSE2\"). Equivalent to
:ref:\`RenderingServer.get_video_adapter_name()\<class_RenderingServer_method_get_video_adapter_name\>\`.
See also
:ref:\`get_device_vendor_name()\<class_RenderingDevice_method_get_device_vendor_name\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_device_pipeline_cache_uuid**()
\|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_device_pipeline_cache_uuid\>\`

Returns the universally unique identifier for the pipeline cache. This
is used to cache shader files on disk, which avoids shader
recompilations on subsequent engine runs. This UUID varies depending on
the graphics card model, but also the driver version. Therefore,
updating graphics drivers will invalidate the shader cache.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_device_total_memory**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_device_total_memory\>\`

Returns how much bytes the GPU is using.

This is only used by Vulkan in debug builds and can return 0 when this
information is not tracked or unknown.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_device_vendor_name**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_device_vendor_name\>\`

Returns the vendor of the video adapter (e.g. \"NVIDIA Corporation\").
Equivalent to
:ref:\`RenderingServer.get_video_adapter_vendor()\<class_RenderingServer_method_get_video_adapter_vendor\>\`.
See also
:ref:\`get_device_name()\<class_RenderingDevice_method_get_device_name\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_driver_allocation_count**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_driver_allocation_count\>\`

Returns how many allocations the GPU driver has performed for internal
driver structures.

This is only used by Vulkan in debug builds and can return 0 when this
information is not tracked or unknown.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_driver_allocs_by_object_type**(type:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_driver_allocs_by_object_type\>\`

Same as
:ref:\`get_driver_allocation_count()\<class_RenderingDevice_method_get_driver_allocation_count\>\`
but filtered for a given object type.

The type argument must be in range
`[0; get_tracked_object_type_count - 1]`{.docutils .literal}. If
:ref:\`get_tracked_object_type_count()\<class_RenderingDevice_method_get_tracked_object_type_count\>\`
is 0, then type argument is ignored and always returns 0.

This is only used by Vulkan in debug builds and can return 0 when this
information is not tracked or unknown.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**get_driver_and_device_memory_report**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_driver_and_device_memory_report\>\`

Returns string report in CSV format using the following methods:

- :ref:\`get_tracked_object_name()\<class_RenderingDevice_method_get_tracked_object_name\>\`
- :ref:\`get_tracked_object_type_count()\<class_RenderingDevice_method_get_tracked_object_type_count\>\`
- :ref:\`get_driver_total_memory()\<class_RenderingDevice_method_get_driver_total_memory\>\`
- :ref:\`get_driver_allocation_count()\<class_RenderingDevice_method_get_driver_allocation_count\>\`
- :ref:\`get_driver_memory_by_object_type()\<class_RenderingDevice_method_get_driver_memory_by_object_type\>\`
- :ref:\`get_driver_allocs_by_object_type()\<class_RenderingDevice_method_get_driver_allocs_by_object_type\>\`
- :ref:\`get_device_total_memory()\<class_RenderingDevice_method_get_device_total_memory\>\`
- :ref:\`get_device_allocation_count()\<class_RenderingDevice_method_get_device_allocation_count\>\`
- :ref:\`get_device_memory_by_object_type()\<class_RenderingDevice_method_get_device_memory_by_object_type\>\`
- :ref:\`get_device_allocs_by_object_type()\<class_RenderingDevice_method_get_device_allocs_by_object_type\>\`

This is only used by Vulkan in debug builds. Godot must also be started
with the [`--extra-gpu-memory-tracking`{.docutils .literal}](.pre)
:doc:\`command line argument
\<../tutorials/editor/command_line_tutorial\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_driver_memory_by_object_type**(type:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_driver_memory_by_object_type\>\`

Same as
:ref:\`get_driver_total_memory()\<class_RenderingDevice_method_get_driver_total_memory\>\`
but filtered for a given object type.

The type argument must be in range
`[0; get_tracked_object_type_count - 1]`{.docutils .literal}. If
:ref:\`get_tracked_object_type_count()\<class_RenderingDevice_method_get_tracked_object_type_count\>\`
is 0, then type argument is ignored and always returns 0.

This is only used by Vulkan in debug builds and can return 0 when this
information is not tracked or unknown.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_driver_resource**(resource:
:ref:\`DriverResource\<enum_RenderingDevice_DriverResource\>\`, rid:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_get_driver_resource\>\`

Returns the unique identifier of the driver `resource`{.docutils
.literal} for the specified `rid`{.docutils .literal}. Some driver
resource types ignore the specified `rid`{.docutils .literal}.
`index`{.docutils .literal} is always ignored but must be specified
anyway.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_driver_total_memory**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_driver_total_memory\>\`

Returns how much bytes the GPU driver is using for internal driver
structures.

This is only used by Vulkan in debug builds and can return 0 when this
information is not tracked or unknown.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_frame_delay**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_frame_delay\>\`

Returns the frame count kept by the graphics API. Higher values result
in higher input lag, but with more consistent throughput. For the main
**RenderingDevice**, frames are cycled (usually 3 with triple-buffered
V-Sync enabled). However, local **RenderingDevice**s only have 1 frame.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_memory_usage**(type:
:ref:\`MemoryType\<enum_RenderingDevice_MemoryType\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_memory_usage\>\`

Returns the memory usage in bytes corresponding to the given
`type`{.docutils .literal}. When using Vulkan, these statistics are
calculated by [Vulkan Memory
Allocator](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator){.reference
.external}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_perf_report**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_perf_report\>\`

Returns a string with a performance report from the past frame. Updates
every frame.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_tracked_object_name**(type_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_tracked_object_name\>\`

Returns the name of the type of object for the given
`type_index`{.docutils .literal}. This value must be in range
`[0; get_tracked_object_type_count - 1]`{.docutils .literal}. If
:ref:\`get_tracked_object_type_count()\<class_RenderingDevice_method_get_tracked_object_type_count\>\`
is 0, then type argument is ignored and always returns the same string.

The return value is important because it gives meaning to the types
passed to
:ref:\`get_driver_memory_by_object_type()\<class_RenderingDevice_method_get_driver_memory_by_object_type\>\`,
:ref:\`get_driver_allocs_by_object_type()\<class_RenderingDevice_method_get_driver_allocs_by_object_type\>\`,
:ref:\`get_device_memory_by_object_type()\<class_RenderingDevice_method_get_device_memory_by_object_type\>\`,
and
:ref:\`get_device_allocs_by_object_type()\<class_RenderingDevice_method_get_device_allocs_by_object_type\>\`.
Examples of strings it can return (not exhaustive):

- DEVICE_MEMORY
- PIPELINE_CACHE
- SWAPCHAIN_KHR
- COMMAND_POOL

Thus if e.g. `get_tracked_object_name(5)`{.docutils .literal} returns
\"COMMAND_POOL\", then `get_device_memory_by_object_type(5)`{.docutils
.literal} returns the bytes used by the GPU for command pools.

This is only used by Vulkan in debug builds. Godot must also be started
with the [`--extra-gpu-memory-tracking`{.docutils .literal}](.pre)
:doc:\`command line argument
\<../tutorials/editor/command_line_tutorial\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_tracked_object_type_count**() \|const\|
:ref:\`🔗\<class_RenderingDevice_method_get_tracked_object_type_count\>\`

Returns how many types of trackable objects there are.

This is only used by Vulkan in debug builds. Godot must also be started
with the [`--extra-gpu-memory-tracking`{.docutils .literal}](.pre)
:doc:\`command line argument
\<../tutorials/editor/command_line_tutorial\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_feature**(feature:
:ref:\`Features\<enum_RenderingDevice_Features\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_has_feature\>\`

Returns `true`{.docutils .literal} if the `feature`{.docutils .literal}
is supported by the GPU.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **index_array_create**(index_buffer:
:ref:\`RID\<class_RID\>\`, index_offset: :ref:\`int\<class_int\>\`,
index_count: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_index_array_create\>\`

Creates a new index array. It can be accessed with the RID that is
returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

This will be freed automatically when the `index_buffer`{.docutils
.literal} is freed.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **index_buffer_create**(size_indices:
:ref:\`int\<class_int\>\`, format:
:ref:\`IndexBufferFormat\<enum_RenderingDevice_IndexBufferFormat\>\`,
data: :ref:\`PackedByteArray\<class_PackedByteArray\>\` =
PackedByteArray(), use_restart_indices: :ref:\`bool\<class_bool\>\` =
false, creation_bits:
\|bitfield\|\[:ref:\`BufferCreationBits\<enum_RenderingDevice_BufferCreationBits\>\`\]
= 0) :ref:\`🔗\<class_RenderingDevice_method_index_buffer_create\>\`

Creates a new index buffer. It can be accessed with the RID that is
returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **limit_get**(limit:
:ref:\`Limit\<enum_RenderingDevice_Limit\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_limit_get\>\`

Returns the value of the specified `limit`{.docutils .literal}. This
limit varies depending on the current graphics hardware (and sometimes
the driver version). If the given limit is exceeded, rendering errors
will occur.

Limits for various graphics hardware can be found in the [Vulkan
Hardware Database](https://vulkan.gpuinfo.org/){.reference .external}.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **render_pipeline_create**(shader:
:ref:\`RID\<class_RID\>\`, framebuffer_format:
:ref:\`int\<class_int\>\`, vertex_format: :ref:\`int\<class_int\>\`,
primitive:
:ref:\`RenderPrimitive\<enum_RenderingDevice_RenderPrimitive\>\`,
rasterization_state:
:ref:\`RDPipelineRasterizationState\<class_RDPipelineRasterizationState\>\`,
multisample_state:
:ref:\`RDPipelineMultisampleState\<class_RDPipelineMultisampleState\>\`,
stencil_state:
:ref:\`RDPipelineDepthStencilState\<class_RDPipelineDepthStencilState\>\`,
color_blend_state:
:ref:\`RDPipelineColorBlendState\<class_RDPipelineColorBlendState\>\`,
dynamic_state_flags:
\|bitfield\|\[:ref:\`PipelineDynamicStateFlags\<enum_RenderingDevice_PipelineDynamicStateFlags\>\`\]
= 0, for_render_pass: :ref:\`int\<class_int\>\` = 0,
specialization_constants:
:ref:\`Array\<class_Array\>\`\[:ref:\`RDPipelineSpecializationConstant\<class_RDPipelineSpecializationConstant\>\`\]
= \[\])
:ref:\`🔗\<class_RenderingDevice_method_render_pipeline_create\>\`

Creates a new render pipeline. It can be accessed with the RID that is
returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

This will be freed automatically when the `shader`{.docutils .literal}
is freed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**render_pipeline_is_valid**(render_pipeline: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_render_pipeline_is_valid\>\`

Returns `true`{.docutils .literal} if the render pipeline specified by
the `render_pipeline`{.docutils .literal} RID is valid,
`false`{.docutils .literal} otherwise.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **sampler_create**(state:
:ref:\`RDSamplerState\<class_RDSamplerState\>\`)
:ref:\`🔗\<class_RenderingDevice_method_sampler_create\>\`

Creates a new sampler. It can be accessed with the RID that is returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**sampler_is_format_supported_for_filter**(format:
:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`, sampler_filter:
:ref:\`SamplerFilter\<enum_RenderingDevice_SamplerFilter\>\`) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_sampler_is_format_supported_for_filter\>\`

Returns `true`{.docutils .literal} if implementation supports using a
texture of `format`{.docutils .literal} with the given
`sampler_filter`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **screen_get_framebuffer_format**(screen:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_screen_get_framebuffer_format\>\`

Returns the framebuffer format of the given screen.

**Note:** Only the main **RenderingDevice** returned by
:ref:\`RenderingServer.get_rendering_device()\<class_RenderingServer_method_get_rendering_device\>\`
has a format. If called on a local **RenderingDevice**, this method
prints an error and returns
:ref:\`INVALID_ID\<class_RenderingDevice_constant_INVALID_ID\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **screen_get_height**(screen:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_screen_get_height\>\`

Returns the window height matching the graphics API context for the
given window ID (in pixels). Despite the parameter being named
`screen`{.docutils .literal}, this returns the *window* size. See also
:ref:\`screen_get_width()\<class_RenderingDevice_method_screen_get_width\>\`.

**Note:** Only the main **RenderingDevice** returned by
:ref:\`RenderingServer.get_rendering_device()\<class_RenderingServer_method_get_rendering_device\>\`
has a height. If called on a local **RenderingDevice**, this method
prints an error and returns
:ref:\`INVALID_ID\<class_RenderingDevice_constant_INVALID_ID\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **screen_get_width**(screen:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_RenderingDevice_method_screen_get_width\>\`

Returns the window width matching the graphics API context for the given
window ID (in pixels). Despite the parameter being named
`screen`{.docutils .literal}, this returns the *window* size. See also
:ref:\`screen_get_height()\<class_RenderingDevice_method_screen_get_height\>\`.

**Note:** Only the main **RenderingDevice** returned by
:ref:\`RenderingServer.get_rendering_device()\<class_RenderingServer_method_get_rendering_device\>\`
has a width. If called on a local **RenderingDevice**, this method
prints an error and returns
:ref:\`INVALID_ID\<class_RenderingDevice_constant_INVALID_ID\>\`.

------------------------------------------------------------------------

\|void\| **set_resource_name**(id: :ref:\`RID\<class_RID\>\`, name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_RenderingDevice_method_set_resource_name\>\`

Sets the resource name for `id`{.docutils .literal} to `name`{.docutils
.literal}. This is used for debugging with third-party tools such as
[RenderDoc](https://renderdoc.org/){.reference .external}.

The following types of resources can be named: texture, sampler, vertex
buffer, index buffer, uniform buffer, texture buffer, storage buffer,
uniform set buffer, shader, render pipeline and compute pipeline.
Framebuffers cannot be named. Attempting to name an incompatible
resource type will print an error.

**Note:** Resource names are only set when the engine runs in verbose
mode
(:ref:\`OS.is_stdout_verbose()\<class_OS_method_is_stdout_verbose\>\` =
`true`{.docutils .literal}), or when using an engine build compiled with
the `dev_mode=yes`{.docutils .literal} SCons option. The graphics driver
must also support the `VK_EXT_DEBUG_UTILS_EXTENSION_NAME`{.docutils
.literal} Vulkan extension for named resources to work.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**shader_compile_binary_from_spirv**(spirv_data:
:ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\`, name:
:ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_RenderingDevice_method_shader_compile_binary_from_spirv\>\`

Compiles a binary shader from `spirv_data`{.docutils .literal} and
returns the compiled binary data as a
:ref:\`PackedByteArray\<class_PackedByteArray\>\`. This compiled shader
is specific to the GPU model and driver version used; it will not work
on different GPU models or even different driver versions. See also
:ref:\`shader_compile_spirv_from_source()\<class_RenderingDevice_method_shader_compile_spirv_from_source\>\`.

`name`{.docutils .literal} is an optional human-readable name that can
be given to the compiled shader for organizational purposes.

------------------------------------------------------------------------

:ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\`
**shader_compile_spirv_from_source**(shader_source:
:ref:\`RDShaderSource\<class_RDShaderSource\>\`, allow_cache:
:ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_RenderingDevice_method_shader_compile_spirv_from_source\>\`

Compiles a SPIR-V from the shader source code in
`shader_source`{.docutils .literal} and returns the SPIR-V as an
:ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\`. This intermediate
language shader is portable across different GPU models and driver
versions, but cannot be run directly by GPUs until compiled into a
binary shader using
:ref:\`shader_compile_binary_from_spirv()\<class_RenderingDevice_method_shader_compile_binary_from_spirv\>\`.

If `allow_cache`{.docutils .literal} is `true`{.docutils .literal}, make
use of the shader cache generated by Godot. This avoids a potentially
lengthy shader compilation step if the shader is already in cache. If
`allow_cache`{.docutils .literal} is `false`{.docutils .literal},
Godot\'s shader cache is ignored and the shader will always be
recompiled.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **shader_create_from_bytecode**(binary_data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, placeholder_rid:
:ref:\`RID\<class_RID\>\` = RID())
:ref:\`🔗\<class_RenderingDevice_method_shader_create_from_bytecode\>\`

Creates a new shader instance from a binary compiled shader. It can be
accessed with the RID that is returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method. See
also
:ref:\`shader_compile_binary_from_spirv()\<class_RenderingDevice_method_shader_compile_binary_from_spirv\>\`
and
:ref:\`shader_create_from_spirv()\<class_RenderingDevice_method_shader_create_from_spirv\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **shader_create_from_spirv**(spirv_data:
:ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\`, name:
:ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_RenderingDevice_method_shader_create_from_spirv\>\`

Creates a new shader instance from SPIR-V intermediate code. It can be
accessed with the RID that is returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method. See
also
:ref:\`shader_compile_spirv_from_source()\<class_RenderingDevice_method_shader_compile_spirv_from_source\>\`
and
:ref:\`shader_create_from_bytecode()\<class_RenderingDevice_method_shader_create_from_bytecode\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **shader_create_placeholder**()
:ref:\`🔗\<class_RenderingDevice_method_shader_create_placeholder\>\`

Create a placeholder RID by allocating an RID without initializing it
for use in
:ref:\`shader_create_from_bytecode()\<class_RenderingDevice_method_shader_create_from_bytecode\>\`.
This allows you to create an RID for a shader and pass it around, but
defer compiling the shader to a later time.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**shader_get_vertex_input_attribute_mask**(shader:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_shader_get_vertex_input_attribute_mask\>\`

Returns the internal vertex input mask. Internally, the vertex input
mask is an unsigned integer consisting of the locations (specified in
GLSL via. `layout(location = `{.docutils .literal}[`...)`{.docutils
.literal}](.pre)) of the input variables (specified in GLSL by the
`in`{.docutils .literal} keyword).

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **storage_buffer_create**(size_bytes:
:ref:\`int\<class_int\>\`, data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray(),
usage:
\|bitfield\|\[:ref:\`StorageBufferUsage\<enum_RenderingDevice_StorageBufferUsage\>\`\]
= 0, creation_bits:
\|bitfield\|\[:ref:\`BufferCreationBits\<enum_RenderingDevice_BufferCreationBits\>\`\]
= 0) :ref:\`🔗\<class_RenderingDevice_method_storage_buffer_create\>\`

Creates a [storage
buffer](https://vkguide.dev/docs/chapter-4/storage_buffers/){.reference
.external} with the specified `data`{.docutils .literal} and
`usage`{.docutils .literal}. It can be accessed with the RID that is
returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

------------------------------------------------------------------------

\|void\| **submit**() :ref:\`🔗\<class_RenderingDevice_method_submit\>\`

Pushes the frame setup and draw command buffers then marks the local
device as currently processing (which allows calling
:ref:\`sync()\<class_RenderingDevice_method_sync\>\`).

**Note:** Only available in local RenderingDevices.

------------------------------------------------------------------------

\|void\| **sync**() :ref:\`🔗\<class_RenderingDevice_method_sync\>\`

Forces a synchronization between the CPU and GPU, which may be required
in certain cases. Only call this when needed, as CPU-GPU synchronization
has a performance cost.

**Note:** Only available in local RenderingDevices.

**Note:** :ref:\`sync()\<class_RenderingDevice_method_sync\>\` can only
be called after a
:ref:\`submit()\<class_RenderingDevice_method_submit\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **texture_buffer_create**(size_bytes:
:ref:\`int\<class_int\>\`, format:
:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`, data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray())
:ref:\`🔗\<class_RenderingDevice_method_texture_buffer_create\>\`

Creates a new texture buffer. It can be accessed with the RID that is
returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **texture_clear**(texture:
:ref:\`RID\<class_RID\>\`, color: :ref:\`Color\<class_Color\>\`,
base_mipmap: :ref:\`int\<class_int\>\`, mipmap_count:
:ref:\`int\<class_int\>\`, base_layer: :ref:\`int\<class_int\>\`,
layer_count: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_clear\>\`

Clears the specified `texture`{.docutils .literal} by replacing all of
its pixels with the specified `color`{.docutils .literal}.
`base_mipmap`{.docutils .literal} and `mipmap_count`{.docutils .literal}
determine which mipmaps of the texture are affected by this clear
operation, while `base_layer`{.docutils .literal} and
`layer_count`{.docutils .literal} determine which layers of a 3D texture
(or texture array) are affected by this clear operation. For 2D textures
(which only have one layer by design), `base_layer`{.docutils .literal}
must be `0`{.docutils .literal} and `layer_count`{.docutils .literal}
must be `1`{.docutils .literal}.

**Note:** `texture`{.docutils .literal} can\'t be cleared while a draw
list that uses it as part of a framebuffer is being created. Ensure the
draw list is finalized (and that the color/depth texture using it is not
set to
:ref:\`FINAL_ACTION_CONTINUE\<class_RenderingDevice_constant_FINAL_ACTION_CONTINUE\>\`)
to clear this texture.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**texture_copy**(from_texture: :ref:\`RID\<class_RID\>\`, to_texture:
:ref:\`RID\<class_RID\>\`, from_pos: :ref:\`Vector3\<class_Vector3\>\`,
to_pos: :ref:\`Vector3\<class_Vector3\>\`, size:
:ref:\`Vector3\<class_Vector3\>\`, src_mipmap:
:ref:\`int\<class_int\>\`, dst_mipmap: :ref:\`int\<class_int\>\`,
src_layer: :ref:\`int\<class_int\>\`, dst_layer:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_copy\>\`

Copies the `from_texture`{.docutils .literal} to `to_texture`{.docutils
.literal} with the specified `from_pos`{.docutils .literal},
`to_pos`{.docutils .literal} and `size`{.docutils .literal} coordinates.
The Z axis of the `from_pos`{.docutils .literal}, `to_pos`{.docutils
.literal} and `size`{.docutils .literal} must be `0`{.docutils .literal}
for 2-dimensional textures. Source and destination mipmaps/layers must
also be specified, with these parameters being `0`{.docutils .literal}
for textures without mipmaps or single-layer textures. Returns
:ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` if the
texture copy was successful or
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
otherwise.

**Note:** `from_texture`{.docutils .literal} texture can\'t be copied
while a draw list that uses it as part of a framebuffer is being
created. Ensure the draw list is finalized (and that the color/depth
texture using it is not set to
:ref:\`FINAL_ACTION_CONTINUE\<class_RenderingDevice_constant_FINAL_ACTION_CONTINUE\>\`)
to copy this texture.

**Note:** `from_texture`{.docutils .literal} texture requires the
:ref:\`TEXTURE_USAGE_CAN_COPY_FROM_BIT\<class_RenderingDevice_constant_TEXTURE_USAGE_CAN_COPY_FROM_BIT\>\`
to be retrieved.

**Note:** `to_texture`{.docutils .literal} can\'t be copied while a draw
list that uses it as part of a framebuffer is being created. Ensure the
draw list is finalized (and that the color/depth texture using it is not
set to
:ref:\`FINAL_ACTION_CONTINUE\<class_RenderingDevice_constant_FINAL_ACTION_CONTINUE\>\`)
to copy this texture.

**Note:** `to_texture`{.docutils .literal} requires the
:ref:\`TEXTURE_USAGE_CAN_COPY_TO_BIT\<class_RenderingDevice_constant_TEXTURE_USAGE_CAN_COPY_TO_BIT\>\`
to be retrieved.

**Note:** `from_texture`{.docutils .literal} and `to_texture`{.docutils
.literal} must be of the same type (color or depth).

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **texture_create**(format:
:ref:\`RDTextureFormat\<class_RDTextureFormat\>\`, view:
:ref:\`RDTextureView\<class_RDTextureView\>\`, data:
:ref:\`Array\<class_Array\>\`\[:ref:\`PackedByteArray\<class_PackedByteArray\>\`\]
= \[\]) :ref:\`🔗\<class_RenderingDevice_method_texture_create\>\`

Creates a new texture. It can be accessed with the RID that is returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

**Note:** `data`{.docutils .literal} takes an
:ref:\`Array\<class_Array\>\` of
:ref:\`PackedByteArray\<class_PackedByteArray\>\`s. For
:ref:\`TEXTURE_TYPE_1D\<class_RenderingDevice_constant_TEXTURE_TYPE_1D\>\`,
:ref:\`TEXTURE_TYPE_2D\<class_RenderingDevice_constant_TEXTURE_TYPE_2D\>\`,
and
:ref:\`TEXTURE_TYPE_3D\<class_RenderingDevice_constant_TEXTURE_TYPE_3D\>\`
types, this array should only have one element, a
:ref:\`PackedByteArray\<class_PackedByteArray\>\` containing all the
data for the texture. For `_ARRAY`{.docutils .literal} and
`_CUBE`{.docutils .literal} types, the length should be the same as the
number of
:ref:\`RDTextureFormat.array_layers\<class_RDTextureFormat_property_array_layers\>\`
in `format`{.docutils .literal}.

**Note:** Not to be confused with
:ref:\`RenderingServer.texture_2d_create()\<class_RenderingServer_method_texture_2d_create\>\`,
which creates the Godot-specific :ref:\`Texture2D\<class_Texture2D\>\`
resource as opposed to the graphics API\'s own texture type.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **texture_create_from_extension**(type:
:ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`, format:
:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`, samples:
:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`,
usage_flags:
\|bitfield\|\[:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`\],
image: :ref:\`int\<class_int\>\`, width: :ref:\`int\<class_int\>\`,
height: :ref:\`int\<class_int\>\`, depth: :ref:\`int\<class_int\>\`,
layers: :ref:\`int\<class_int\>\`, mipmaps: :ref:\`int\<class_int\>\`
= 1)
:ref:\`🔗\<class_RenderingDevice_method_texture_create_from_extension\>\`

Returns an RID for an existing `image`{.docutils .literal}
(`VkImage`{.docutils .literal}) with the given `type`{.docutils
.literal}, `format`{.docutils .literal}, `samples`{.docutils .literal},
`usage_flags`{.docutils .literal}, `width`{.docutils .literal},
`height`{.docutils .literal}, `depth`{.docutils .literal},
`layers`{.docutils .literal}, and `mipmaps`{.docutils .literal}. This
can be used to allow Godot to render onto foreign images.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **texture_create_shared**(view:
:ref:\`RDTextureView\<class_RDTextureView\>\`, with_texture:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_create_shared\>\`

Creates a shared texture using the specified `view`{.docutils .literal}
and the texture information from `with_texture`{.docutils .literal}.

This will be freed automatically when the `with_texture`{.docutils
.literal} is freed.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **texture_create_shared_from_slice**(view:
:ref:\`RDTextureView\<class_RDTextureView\>\`, with_texture:
:ref:\`RID\<class_RID\>\`, layer: :ref:\`int\<class_int\>\`, mipmap:
:ref:\`int\<class_int\>\`, mipmaps: :ref:\`int\<class_int\>\` = 1,
slice_type:
:ref:\`TextureSliceType\<enum_RenderingDevice_TextureSliceType\>\` = 0)
:ref:\`🔗\<class_RenderingDevice_method_texture_create_shared_from_slice\>\`

Creates a shared texture using the specified `view`{.docutils .literal}
and the texture information from `with_texture`{.docutils .literal}\'s
`layer`{.docutils .literal} and `mipmap`{.docutils .literal}. The number
of included mipmaps from the original texture can be controlled using
the `mipmaps`{.docutils .literal} parameter. Only relevant for textures
with multiple layers, such as 3D textures, texture arrays and cubemaps.
For single-layer textures, use
:ref:\`texture_create_shared()\<class_RenderingDevice_method_texture_create_shared\>\`.

For 2D textures (which only have one layer), `layer`{.docutils .literal}
must be `0`{.docutils .literal}.

**Note:** Layer slicing is only supported for 2D texture arrays, not 3D
textures or cubemaps.

This will be freed automatically when the `with_texture`{.docutils
.literal} is freed.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**texture_get_data**(texture: :ref:\`RID\<class_RID\>\`, layer:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_get_data\>\`

Returns the `texture`{.docutils .literal} data for the specified
`layer`{.docutils .literal} as raw binary data. For 2D textures (which
only have one layer), `layer`{.docutils .literal} must be `0`{.docutils
.literal}.

**Note:** `texture`{.docutils .literal} can\'t be retrieved while a draw
list that uses it as part of a framebuffer is being created. Ensure the
draw list is finalized (and that the color/depth texture using it is not
set to
:ref:\`FINAL_ACTION_CONTINUE\<class_RenderingDevice_constant_FINAL_ACTION_CONTINUE\>\`)
to retrieve this texture. Otherwise, an error is printed and an empty
:ref:\`PackedByteArray\<class_PackedByteArray\>\` is returned.

**Note:** `texture`{.docutils .literal} requires the
:ref:\`TEXTURE_USAGE_CAN_COPY_FROM_BIT\<class_RenderingDevice_constant_TEXTURE_USAGE_CAN_COPY_FROM_BIT\>\`
to be retrieved. Otherwise, an error is printed and an empty
:ref:\`PackedByteArray\<class_PackedByteArray\>\` is returned.

**Note:** This method will block the GPU from working until the data is
retrieved. Refer to
:ref:\`texture_get_data_async()\<class_RenderingDevice_method_texture_get_data_async\>\`
for an alternative that returns the data in more performant way.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**texture_get_data_async**(texture: :ref:\`RID\<class_RID\>\`, layer:
:ref:\`int\<class_int\>\`, callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_get_data_async\>\`

Asynchronous version of
:ref:\`texture_get_data()\<class_RenderingDevice_method_texture_get_data\>\`.
RenderingDevice will call `callback`{.docutils .literal} in a certain
amount of frames with the data the texture had at the time of the
request.

**Note:** At the moment, the delay corresponds to the amount of frames
specified by
:ref:\`ProjectSettings.rendering/rendering_device/vsync/frame_queue_size\<class_ProjectSettings_property_rendering/rendering_device/vsync/frame_queue_size\>\`.

**Note:** Downloading large textures can have a prohibitive cost for
real-time even when using the asynchronous method due to hardware
bandwidth limitations. When dealing with large resources, you can adjust
settings such as
:ref:\`ProjectSettings.rendering/rendering_device/staging_buffer/texture_download_region_size_px\<class_ProjectSettings_property_rendering/rendering_device/staging_buffer/texture_download_region_size_px\>\`
and
:ref:\`ProjectSettings.rendering/rendering_device/staging_buffer/block_size_kb\<class_ProjectSettings_property_rendering/rendering_device/staging_buffer/block_size_kb\>\`
to improve the transfer speed at the cost of extra memory.

``` literal-block

func _texture_get_data_callback(array):
    value = array.decode_u32(0)

...

rd.texture_get_data_async(texture, 0, _texture_get_data_callback)
```

------------------------------------------------------------------------

:ref:\`RDTextureFormat\<class_RDTextureFormat\>\`
**texture_get_format**(texture: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_get_format\>\`

Returns the data format used to create this texture.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **texture_get_native_handle**(texture:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_get_native_handle\>\`

**Deprecated:** Use
:ref:\`get_driver_resource()\<class_RenderingDevice_method_get_driver_resource\>\`
with
:ref:\`DRIVER_RESOURCE_TEXTURE\<class_RenderingDevice_constant_DRIVER_RESOURCE_TEXTURE\>\`
instead.

Returns the internal graphics handle for this texture object. For use
when communicating with third-party APIs mostly with GDExtension.

**Note:** This function returns a `uint64_t`{.docutils .literal} which
internally maps to a `GLuint`{.docutils .literal} (OpenGL) or
`VkImage`{.docutils .literal} (Vulkan).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **texture_is_discardable**(texture:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_is_discardable\>\`

Returns `true`{.docutils .literal} if the `texture`{.docutils .literal}
is discardable, `false`{.docutils .literal} otherwise. See
:ref:\`RDTextureFormat\<class_RDTextureFormat\>\` or
:ref:\`texture_set_discardable()\<class_RenderingDevice_method_texture_set_discardable\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**texture_is_format_supported_for_usage**(format:
:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`, usage_flags:
\|bitfield\|\[:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`\])
\|const\|
:ref:\`🔗\<class_RenderingDevice_method_texture_is_format_supported_for_usage\>\`

Returns `true`{.docutils .literal} if the specified `format`{.docutils
.literal} is supported for the given `usage_flags`{.docutils .literal},
`false`{.docutils .literal} otherwise.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **texture_is_shared**(texture:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_is_shared\>\`

Returns `true`{.docutils .literal} if the `texture`{.docutils .literal}
is shared, `false`{.docutils .literal} otherwise. See
:ref:\`RDTextureView\<class_RDTextureView\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **texture_is_valid**(texture:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_is_valid\>\`

Returns `true`{.docutils .literal} if the `texture`{.docutils .literal}
is valid, `false`{.docutils .literal} otherwise.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**texture_resolve_multisample**(from_texture: :ref:\`RID\<class_RID\>\`,
to_texture: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_resolve_multisample\>\`

Resolves the `from_texture`{.docutils .literal} texture onto
`to_texture`{.docutils .literal} with multisample antialiasing enabled.
This must be used when rendering a framebuffer for MSAA to work. Returns
:ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` if
successful,
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
otherwise.

**Note:** `from_texture`{.docutils .literal} and `to_texture`{.docutils
.literal} textures must have the same dimension, format and type (color
or depth).

**Note:** `from_texture`{.docutils .literal} can\'t be copied while a
draw list that uses it as part of a framebuffer is being created. Ensure
the draw list is finalized (and that the color/depth texture using it is
not set to
:ref:\`FINAL_ACTION_CONTINUE\<class_RenderingDevice_constant_FINAL_ACTION_CONTINUE\>\`)
to resolve this texture.

**Note:** `from_texture`{.docutils .literal} requires the
:ref:\`TEXTURE_USAGE_CAN_COPY_FROM_BIT\<class_RenderingDevice_constant_TEXTURE_USAGE_CAN_COPY_FROM_BIT\>\`
to be retrieved.

**Note:** `from_texture`{.docutils .literal} must be multisampled and
must also be 2D (or a slice of a 3D/cubemap texture).

**Note:** `to_texture`{.docutils .literal} can\'t be copied while a draw
list that uses it as part of a framebuffer is being created. Ensure the
draw list is finalized (and that the color/depth texture using it is not
set to
:ref:\`FINAL_ACTION_CONTINUE\<class_RenderingDevice_constant_FINAL_ACTION_CONTINUE\>\`)
to resolve this texture.

**Note:** `to_texture`{.docutils .literal} texture requires the
:ref:\`TEXTURE_USAGE_CAN_COPY_TO_BIT\<class_RenderingDevice_constant_TEXTURE_USAGE_CAN_COPY_TO_BIT\>\`
to be retrieved.

**Note:** `to_texture`{.docutils .literal} texture must **not** be
multisampled and must also be 2D (or a slice of a 3D/cubemap texture).

------------------------------------------------------------------------

\|void\| **texture_set_discardable**(texture: :ref:\`RID\<class_RID\>\`,
discardable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_set_discardable\>\`

Updates the discardable property of `texture`{.docutils .literal}.

If a texture is discardable, its contents do not need to be preserved
between frames. This flag is only relevant when the texture is used as
target in a draw list.

This information is used by **RenderingDevice** to figure out if a
texture\'s contents can be discarded, eliminating unnecessary writes to
memory and boosting performance.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **texture_update**(texture:
:ref:\`RID\<class_RID\>\`, layer: :ref:\`int\<class_int\>\`, data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_RenderingDevice_method_texture_update\>\`

Updates texture data with new data, replacing the previous data in
place. The updated texture data must have the same dimensions and
format. For 2D textures (which only have one layer), `layer`{.docutils
.literal} must be `0`{.docutils .literal}. Returns
:ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` if the
update was successful,
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
otherwise.

**Note:** Updating textures is forbidden during creation of a draw or
compute list.

**Note:** The existing `texture`{.docutils .literal} can\'t be updated
while a draw list that uses it as part of a framebuffer is being
created. Ensure the draw list is finalized (and that the color/depth
texture using it is not set to
:ref:\`FINAL_ACTION_CONTINUE\<class_RenderingDevice_constant_FINAL_ACTION_CONTINUE\>\`)
to update this texture.

**Note:** The existing `texture`{.docutils .literal} requires the
:ref:\`TEXTURE_USAGE_CAN_UPDATE_BIT\<class_RenderingDevice_constant_TEXTURE_USAGE_CAN_UPDATE_BIT\>\`
to be updatable.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **uniform_buffer_create**(size_bytes:
:ref:\`int\<class_int\>\`, data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray(),
creation_bits:
\|bitfield\|\[:ref:\`BufferCreationBits\<enum_RenderingDevice_BufferCreationBits\>\`\]
= 0) :ref:\`🔗\<class_RenderingDevice_method_uniform_buffer_create\>\`

Creates a new uniform buffer. It can be accessed with the RID that is
returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **uniform_set_create**(uniforms:
:ref:\`Array\<class_Array\>\`\[:ref:\`RDUniform\<class_RDUniform\>\`\],
shader: :ref:\`RID\<class_RID\>\`, shader_set:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RenderingDevice_method_uniform_set_create\>\`

Creates a new uniform set. It can be accessed with the RID that is
returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

This will be freed automatically when the `shader`{.docutils .literal}
or any of the RIDs in the `uniforms`{.docutils .literal} is freed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **uniform_set_is_valid**(uniform_set:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RenderingDevice_method_uniform_set_is_valid\>\`

Checks if the `uniform_set`{.docutils .literal} is valid, i.e. is owned.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **vertex_array_create**(vertex_count:
:ref:\`int\<class_int\>\`, vertex_format: :ref:\`int\<class_int\>\`,
src_buffers: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\],
offsets: :ref:\`PackedInt64Array\<class_PackedInt64Array\>\` =
PackedInt64Array())
:ref:\`🔗\<class_RenderingDevice_method_vertex_array_create\>\`

Creates a vertex array based on the specified buffers. Optionally,
`offsets`{.docutils .literal} (in bytes) may be defined for each buffer.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

This will be freed automatically when any of the `src_buffers`{.docutils
.literal} is freed.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **vertex_buffer_create**(size_bytes:
:ref:\`int\<class_int\>\`, data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\` = PackedByteArray(),
creation_bits:
\|bitfield\|\[:ref:\`BufferCreationBits\<enum_RenderingDevice_BufferCreationBits\>\`\]
= 0) :ref:\`🔗\<class_RenderingDevice_method_vertex_buffer_create\>\`

Creates a new vertex buffer. It can be accessed with the RID that is
returned.

Once finished with your RID, you will want to free the RID using the
RenderingDevice\'s
:ref:\`free_rid()\<class_RenderingDevice_method_free_rid\>\` method.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **vertex_format_create**(vertex_descriptions:
:ref:\`Array\<class_Array\>\`\[:ref:\`RDVertexAttribute\<class_RDVertexAttribute\>\`\])
:ref:\`🔗\<class_RenderingDevice_method_vertex_format_create\>\`

Creates a new vertex format with the specified
`vertex_descriptions`{.docutils .literal}. Returns a unique vertex
format ID corresponding to the newly created vertex format.
:::
:::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::

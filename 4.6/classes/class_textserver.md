:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#textserver .section}
[]{#class-textserver}

# TextServer

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`TextServerExtension\<class_TextServerExtension\>\`

A server interface for font management and text rendering.

::: {#description .classref-introduction-group .section}
## Description

**TextServer** is the API backend for managing fonts and rendering text.

**Note:** This is a low-level API, consider using
:ref:\`TextLine\<class_TextLine\>\`,
:ref:\`TextParagraph\<class_TextParagraph\>\`, and
:ref:\`Font\<class_Font\>\` classes instead.

This is an abstract class, so to get the currently active **TextServer**
instance, use the following code:
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`create_font\<class_TextServer_method_create_font\>\`()
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`create_font_linked_variation\<class_TextServer_method_create_font_linked_variation\>\`(font_rid: :ref:\`RID\<class_RID\>\`)
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`create_shaped_text\<class_TextServer_method_create_shaped_text\>\`(direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0, orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0)
  \|void\|                                                                   :ref:\`draw_hex_code_box\<class_TextServer_method_draw_hex_code_box\>\`(canvas: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`) \|const\|
  \|void\|                                                                   :ref:\`font_clear_glyphs\<class_TextServer_method_font_clear_glyphs\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`)
  \|void\|                                                                   :ref:\`font_clear_kerning_map\<class_TextServer_method_font_clear_kerning_map\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_clear_size_cache\<class_TextServer_method_font_clear_size_cache\>\`(font_rid: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                   :ref:\`font_clear_system_fallback_cache\<class_TextServer_method_font_clear_system_fallback_cache\>\`()
  \|void\|                                                                   :ref:\`font_clear_textures\<class_TextServer_method_font_clear_textures\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`)
  \|void\|                                                                   :ref:\`font_draw_glyph\<class_TextServer_method_font_draw_glyph\>\`(font_rid: :ref:\`RID\<class_RID\>\`, canvas: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
  \|void\|                                                                   :ref:\`font_draw_glyph_outline\<class_TextServer_method_font_draw_glyph_outline\>\`(font_rid: :ref:\`RID\<class_RID\>\`, canvas: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, outline_size: :ref:\`int\<class_int\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
  :ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`              :ref:\`font_get_antialiasing\<class_TextServer_method_font_get_antialiasing\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`font_get_ascent\<class_TextServer_method_font_get_ascent\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`font_get_baseline_offset\<class_TextServer_method_font_get_baseline_offset\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_char_from_glyph_index\<class_TextServer_method_font_get_char_from_glyph_index\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`font_get_descent\<class_TextServer_method_font_get_descent\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_get_disable_embedded_bitmaps\<class_TextServer_method_font_get_disable_embedded_bitmaps\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`font_get_embolden\<class_TextServer_method_font_get_embolden\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_face_count\<class_TextServer_method_font_get_face_count\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_face_index\<class_TextServer_method_font_get_face_index\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_fixed_size\<class_TextServer_method_font_get_fixed_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`FixedSizeScaleMode\<enum_TextServer_FixedSizeScaleMode\>\`          :ref:\`font_get_fixed_size_scale_mode\<class_TextServer_method_font_get_fixed_size_scale_mode\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_get_generate_mipmaps\<class_TextServer_method_font_get_generate_mipmaps\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`font_get_global_oversampling\<class_TextServer_method_font_get_global_oversampling\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`font_get_glyph_advance\<class_TextServer_method_font_get_glyph_advance\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`font_get_glyph_contours\<class_TextServer_method_font_get_glyph_contours\>\`(font: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_glyph_index\<class_TextServer_method_font_get_glyph_index\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, char: :ref:\`int\<class_int\>\`, variation_selector: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`font_get_glyph_list\<class_TextServer_method_font_get_glyph_list\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`font_get_glyph_offset\<class_TextServer_method_font_get_glyph_offset\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`font_get_glyph_size\<class_TextServer_method_font_get_glyph_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_glyph_texture_idx\<class_TextServer_method_font_get_glyph_texture_idx\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`font_get_glyph_texture_rid\<class_TextServer_method_font_get_glyph_texture_rid\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`font_get_glyph_texture_size\<class_TextServer_method_font_get_glyph_texture_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                                              :ref:\`font_get_glyph_uv_rect\<class_TextServer_method_font_get_glyph_uv_rect\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Hinting\<enum_TextServer_Hinting\>\`                                :ref:\`font_get_hinting\<class_TextServer_method_font_get_hinting\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_get_keep_rounding_remainders\<class_TextServer_method_font_get_keep_rounding_remainders\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`font_get_kerning\<class_TextServer_method_font_get_kerning\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_pair: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]       :ref:\`font_get_kerning_list\<class_TextServer_method_font_get_kerning_list\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_get_language_support_override\<class_TextServer_method_font_get_language_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`)
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`font_get_language_support_overrides\<class_TextServer_method_font_get_language_support_overrides\>\`(font_rid: :ref:\`RID\<class_RID\>\`)
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_msdf_pixel_range\<class_TextServer_method_font_get_msdf_pixel_range\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_msdf_size\<class_TextServer_method_font_get_msdf_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`font_get_name\<class_TextServer_method_font_get_name\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`font_get_opentype_feature_overrides\<class_TextServer_method_font_get_opentype_feature_overrides\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`font_get_ot_name_strings\<class_TextServer_method_font_get_ot_name_strings\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`font_get_oversampling\<class_TextServer_method_font_get_oversampling\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`font_get_scale\<class_TextServer_method_font_get_scale\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_get_script_support_override\<class_TextServer_method_font_get_script_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`)
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`font_get_script_support_overrides\<class_TextServer_method_font_get_script_support_overrides\>\`(font_rid: :ref:\`RID\<class_RID\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`font_get_size_cache_info\<class_TextServer_method_font_get_size_cache_info\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]       :ref:\`font_get_size_cache_list\<class_TextServer_method_font_get_size_cache_list\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_spacing\<class_TextServer_method_font_get_spacing\>\`(font_rid: :ref:\`RID\<class_RID\>\`, spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_stretch\<class_TextServer_method_font_get_stretch\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  \|bitfield\|\[:ref:\`FontStyle\<enum_TextServer_FontStyle\>\`\]            :ref:\`font_get_style\<class_TextServer_method_font_get_style\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`font_get_style_name\<class_TextServer_method_font_get_style_name\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`        :ref:\`font_get_subpixel_positioning\<class_TextServer_method_font_get_subpixel_positioning\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`font_get_supported_chars\<class_TextServer_method_font_get_supported_chars\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`font_get_supported_glyphs\<class_TextServer_method_font_get_supported_glyphs\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_texture_count\<class_TextServer_method_font_get_texture_count\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Image\<class_Image\>\`                                              :ref:\`font_get_texture_image\<class_TextServer_method_font_get_texture_image\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`font_get_texture_offsets\<class_TextServer_method_font_get_texture_offsets\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Transform2D\<class_Transform2D\>\`                                  :ref:\`font_get_transform\<class_TextServer_method_font_get_transform\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`font_get_underline_position\<class_TextServer_method_font_get_underline_position\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`font_get_underline_thickness\<class_TextServer_method_font_get_underline_thickness\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`font_get_variation_coordinates\<class_TextServer_method_font_get_variation_coordinates\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`font_get_weight\<class_TextServer_method_font_get_weight\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_has_char\<class_TextServer_method_font_has_char\>\`(font_rid: :ref:\`RID\<class_RID\>\`, char: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_is_allow_system_fallback\<class_TextServer_method_font_is_allow_system_fallback\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_is_force_autohinter\<class_TextServer_method_font_is_force_autohinter\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_is_language_supported\<class_TextServer_method_font_is_language_supported\>\`(font_rid: :ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_is_modulate_color_glyphs\<class_TextServer_method_font_is_modulate_color_glyphs\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_is_multichannel_signed_distance_field\<class_TextServer_method_font_is_multichannel_signed_distance_field\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`font_is_script_supported\<class_TextServer_method_font_is_script_supported\>\`(font_rid: :ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`) \|const\|
  \|void\|                                                                   :ref:\`font_remove_glyph\<class_TextServer_method_font_remove_glyph\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_remove_kerning\<class_TextServer_method_font_remove_kerning\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_pair: :ref:\`Vector2i\<class_Vector2i\>\`)
  \|void\|                                                                   :ref:\`font_remove_language_support_override\<class_TextServer_method_font_remove_language_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`font_remove_script_support_override\<class_TextServer_method_font_remove_script_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`font_remove_size_cache\<class_TextServer_method_font_remove_size_cache\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`)
  \|void\|                                                                   :ref:\`font_remove_texture\<class_TextServer_method_font_remove_texture\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_render_glyph\<class_TextServer_method_font_render_glyph\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, index: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_render_range\<class_TextServer_method_font_render_range\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, start: :ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_set_allow_system_fallback\<class_TextServer_method_font_set_allow_system_fallback\>\`(font_rid: :ref:\`RID\<class_RID\>\`, allow_system_fallback: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`font_set_antialiasing\<class_TextServer_method_font_set_antialiasing\>\`(font_rid: :ref:\`RID\<class_RID\>\`, antialiasing: :ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`)
  \|void\|                                                                   :ref:\`font_set_ascent\<class_TextServer_method_font_set_ascent\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, ascent: :ref:\`float\<class_float\>\`)
  \|void\|                                                                   :ref:\`font_set_baseline_offset\<class_TextServer_method_font_set_baseline_offset\>\`(font_rid: :ref:\`RID\<class_RID\>\`, baseline_offset: :ref:\`float\<class_float\>\`)
  \|void\|                                                                   :ref:\`font_set_data\<class_TextServer_method_font_set_data\>\`(font_rid: :ref:\`RID\<class_RID\>\`, data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  \|void\|                                                                   :ref:\`font_set_descent\<class_TextServer_method_font_set_descent\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, descent: :ref:\`float\<class_float\>\`)
  \|void\|                                                                   :ref:\`font_set_disable_embedded_bitmaps\<class_TextServer_method_font_set_disable_embedded_bitmaps\>\`(font_rid: :ref:\`RID\<class_RID\>\`, disable_embedded_bitmaps: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`font_set_embolden\<class_TextServer_method_font_set_embolden\>\`(font_rid: :ref:\`RID\<class_RID\>\`, strength: :ref:\`float\<class_float\>\`)
  \|void\|                                                                   :ref:\`font_set_face_index\<class_TextServer_method_font_set_face_index\>\`(font_rid: :ref:\`RID\<class_RID\>\`, face_index: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_set_fixed_size\<class_TextServer_method_font_set_fixed_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`, fixed_size: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_set_fixed_size_scale_mode\<class_TextServer_method_font_set_fixed_size_scale_mode\>\`(font_rid: :ref:\`RID\<class_RID\>\`, fixed_size_scale_mode: :ref:\`FixedSizeScaleMode\<enum_TextServer_FixedSizeScaleMode\>\`)
  \|void\|                                                                   :ref:\`font_set_force_autohinter\<class_TextServer_method_font_set_force_autohinter\>\`(font_rid: :ref:\`RID\<class_RID\>\`, force_autohinter: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`font_set_generate_mipmaps\<class_TextServer_method_font_set_generate_mipmaps\>\`(font_rid: :ref:\`RID\<class_RID\>\`, generate_mipmaps: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`font_set_global_oversampling\<class_TextServer_method_font_set_global_oversampling\>\`(oversampling: :ref:\`float\<class_float\>\`)
  \|void\|                                                                   :ref:\`font_set_glyph_advance\<class_TextServer_method_font_set_glyph_advance\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph: :ref:\`int\<class_int\>\`, advance: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                                   :ref:\`font_set_glyph_offset\<class_TextServer_method_font_set_glyph_offset\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`, offset: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                                   :ref:\`font_set_glyph_size\<class_TextServer_method_font_set_glyph_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`, gl_size: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                                   :ref:\`font_set_glyph_texture_idx\<class_TextServer_method_font_set_glyph_texture_idx\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`, texture_idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_set_glyph_uv_rect\<class_TextServer_method_font_set_glyph_uv_rect\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`, uv_rect: :ref:\`Rect2\<class_Rect2\>\`)
  \|void\|                                                                   :ref:\`font_set_hinting\<class_TextServer_method_font_set_hinting\>\`(font_rid: :ref:\`RID\<class_RID\>\`, hinting: :ref:\`Hinting\<enum_TextServer_Hinting\>\`)
  \|void\|                                                                   :ref:\`font_set_keep_rounding_remainders\<class_TextServer_method_font_set_keep_rounding_remainders\>\`(font_rid: :ref:\`RID\<class_RID\>\`, keep_rounding_remainders: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`font_set_kerning\<class_TextServer_method_font_set_kerning\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_pair: :ref:\`Vector2i\<class_Vector2i\>\`, kerning: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                                   :ref:\`font_set_language_support_override\<class_TextServer_method_font_set_language_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`, supported: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`font_set_modulate_color_glyphs\<class_TextServer_method_font_set_modulate_color_glyphs\>\`(font_rid: :ref:\`RID\<class_RID\>\`, force_autohinter: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`font_set_msdf_pixel_range\<class_TextServer_method_font_set_msdf_pixel_range\>\`(font_rid: :ref:\`RID\<class_RID\>\`, msdf_pixel_range: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_set_msdf_size\<class_TextServer_method_font_set_msdf_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`, msdf_size: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_set_multichannel_signed_distance_field\<class_TextServer_method_font_set_multichannel_signed_distance_field\>\`(font_rid: :ref:\`RID\<class_RID\>\`, msdf: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`font_set_name\<class_TextServer_method_font_set_name\>\`(font_rid: :ref:\`RID\<class_RID\>\`, name: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`font_set_opentype_feature_overrides\<class_TextServer_method_font_set_opentype_feature_overrides\>\`(font_rid: :ref:\`RID\<class_RID\>\`, overrides: :ref:\`Dictionary\<class_Dictionary\>\`)
  \|void\|                                                                   :ref:\`font_set_oversampling\<class_TextServer_method_font_set_oversampling\>\`(font_rid: :ref:\`RID\<class_RID\>\`, oversampling: :ref:\`float\<class_float\>\`)
  \|void\|                                                                   :ref:\`font_set_scale\<class_TextServer_method_font_set_scale\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, scale: :ref:\`float\<class_float\>\`)
  \|void\|                                                                   :ref:\`font_set_script_support_override\<class_TextServer_method_font_set_script_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`, supported: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`font_set_spacing\<class_TextServer_method_font_set_spacing\>\`(font_rid: :ref:\`RID\<class_RID\>\`, spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_set_stretch\<class_TextServer_method_font_set_stretch\>\`(font_rid: :ref:\`RID\<class_RID\>\`, weight: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`font_set_style\<class_TextServer_method_font_set_style\>\`(font_rid: :ref:\`RID\<class_RID\>\`, style: \|bitfield\|\[:ref:\`FontStyle\<enum_TextServer_FontStyle\>\`\])
  \|void\|                                                                   :ref:\`font_set_style_name\<class_TextServer_method_font_set_style_name\>\`(font_rid: :ref:\`RID\<class_RID\>\`, name: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`font_set_subpixel_positioning\<class_TextServer_method_font_set_subpixel_positioning\>\`(font_rid: :ref:\`RID\<class_RID\>\`, subpixel_positioning: :ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`)
  \|void\|                                                                   :ref:\`font_set_texture_image\<class_TextServer_method_font_set_texture_image\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index: :ref:\`int\<class_int\>\`, image: :ref:\`Image\<class_Image\>\`)
  \|void\|                                                                   :ref:\`font_set_texture_offsets\<class_TextServer_method_font_set_texture_offsets\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index: :ref:\`int\<class_int\>\`, offset: :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
  \|void\|                                                                   :ref:\`font_set_transform\<class_TextServer_method_font_set_transform\>\`(font_rid: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform2D\<class_Transform2D\>\`)
  \|void\|                                                                   :ref:\`font_set_underline_position\<class_TextServer_method_font_set_underline_position\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, underline_position: :ref:\`float\<class_float\>\`)
  \|void\|                                                                   :ref:\`font_set_underline_thickness\<class_TextServer_method_font_set_underline_thickness\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, underline_thickness: :ref:\`float\<class_float\>\`)
  \|void\|                                                                   :ref:\`font_set_variation_coordinates\<class_TextServer_method_font_set_variation_coordinates\>\`(font_rid: :ref:\`RID\<class_RID\>\`, variation_coordinates: :ref:\`Dictionary\<class_Dictionary\>\`)
  \|void\|                                                                   :ref:\`font_set_weight\<class_TextServer_method_font_set_weight\>\`(font_rid: :ref:\`RID\<class_RID\>\`, weight: :ref:\`int\<class_int\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`font_supported_feature_list\<class_TextServer_method_font_supported_feature_list\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`font_supported_variation_list\<class_TextServer_method_font_supported_variation_list\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`format_number\<class_TextServer_method_format_number\>\`(number: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\` = \"\") \|const\|
  \|void\|                                                                   :ref:\`free_rid\<class_TextServer_method_free_rid\>\`(rid: :ref:\`RID\<class_RID\>\`)
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_features\<class_TextServer_method_get_features\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`get_hex_code_box_size\<class_TextServer_method_get_hex_code_box_size\>\`(size: :ref:\`int\<class_int\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`get_name\<class_TextServer_method_get_name\>\`() \|const\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`                          :ref:\`get_support_data\<class_TextServer_method_get_support_data\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`get_support_data_filename\<class_TextServer_method_get_support_data_filename\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`get_support_data_info\<class_TextServer_method_get_support_data_info\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has\<class_TextServer_method_has\>\`(rid: :ref:\`RID\<class_RID\>\`)
  :ref:\`bool\<class_bool\>\`                                                :ref:\`has_feature\<class_TextServer_method_has_feature\>\`(feature: :ref:\`Feature\<enum_TextServer_Feature\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`is_confusable\<class_TextServer_method_is_confusable\>\`(string: :ref:\`String\<class_String\>\`, dict: :ref:\`PackedStringArray\<class_PackedStringArray\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_locale_right_to_left\<class_TextServer_method_is_locale_right_to_left\>\`(locale: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_locale_using_support_data\<class_TextServer_method_is_locale_using_support_data\>\`(locale: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_valid_identifier\<class_TextServer_method_is_valid_identifier\>\`(string: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`is_valid_letter\<class_TextServer_method_is_valid_letter\>\`(unicode: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`load_support_data\<class_TextServer_method_load_support_data\>\`(filename: :ref:\`String\<class_String\>\`)
  :ref:\`int\<class_int\>\`                                                  :ref:\`name_to_tag\<class_TextServer_method_name_to_tag\>\`(name: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`parse_number\<class_TextServer_method_parse_number\>\`(number: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\` = \"\") \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector3i\<class_Vector3i\>\`\]       :ref:\`parse_structured_text\<class_TextServer_method_parse_structured_text\>\`(parser_type: :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`, args: :ref:\`Array\<class_Array\>\`, text: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`percent_sign\<class_TextServer_method_percent_sign\>\`(language: :ref:\`String\<class_String\>\` = \"\") \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`save_support_data\<class_TextServer_method_save_support_data\>\`(filename: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_get_run_count\<class_TextServer_method_shaped_get_run_count\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Direction\<enum_TextServer_Direction\>\`                            :ref:\`shaped_get_run_direction\<class_TextServer_method_shaped_get_run_direction\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`shaped_get_run_font_rid\<class_TextServer_method_shaped_get_run_font_rid\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_get_run_font_size\<class_TextServer_method_shaped_get_run_font_size\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`shaped_get_run_language\<class_TextServer_method_shaped_get_run_language\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`shaped_get_run_object\<class_TextServer_method_shaped_get_run_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                        :ref:\`shaped_get_run_range\<class_TextServer_method_shaped_get_run_range\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`shaped_get_run_text\<class_TextServer_method_shaped_get_run_text\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_get_span_count\<class_TextServer_method_shaped_get_span_count\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`shaped_get_span_embedded_object\<class_TextServer_method_shaped_get_span_embedded_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`shaped_get_span_meta\<class_TextServer_method_shaped_get_span_meta\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`shaped_get_span_object\<class_TextServer_method_shaped_get_span_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`shaped_get_span_text\<class_TextServer_method_shaped_get_span_text\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`shaped_get_text\<class_TextServer_method_shaped_get_text\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  \|void\|                                                                   :ref:\`shaped_set_span_update_font\<class_TextServer_method_shaped_set_span_update_font\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`, fonts: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], size: :ref:\`int\<class_int\>\`, opentype_features: :ref:\`Dictionary\<class_Dictionary\>\` = {})
  :ref:\`bool\<class_bool\>\`                                                :ref:\`shaped_text_add_object\<class_TextServer_method_shaped_text_add_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`, size: :ref:\`Vector2\<class_Vector2\>\`, inline_align: :ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\` = 5, length: :ref:\`int\<class_int\>\` = 1, baseline: :ref:\`float\<class_float\>\` = 0.0)
  :ref:\`bool\<class_bool\>\`                                                :ref:\`shaped_text_add_string\<class_TextServer_method_shaped_text_add_string\>\`(shaped: :ref:\`RID\<class_RID\>\`, text: :ref:\`String\<class_String\>\`, fonts: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], size: :ref:\`int\<class_int\>\`, opentype_features: :ref:\`Dictionary\<class_Dictionary\>\` = {}, language: :ref:\`String\<class_String\>\` = \"\", meta: :ref:\`Variant\<class_Variant\>\` = null)
  \|void\|                                                                   :ref:\`shaped_text_clear\<class_TextServer_method_shaped_text_clear\>\`(rid: :ref:\`RID\<class_RID\>\`)
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_closest_character_pos\<class_TextServer_method_shaped_text_closest_character_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                   :ref:\`shaped_text_draw\<class_TextServer_method_shaped_text_draw\>\`(shaped: :ref:\`RID\<class_RID\>\`, canvas: :ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, clip_l: :ref:\`float\<class_float\>\` = -1, clip_r: :ref:\`float\<class_float\>\` = -1, color: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
  \|void\|                                                                   :ref:\`shaped_text_draw_outline\<class_TextServer_method_shaped_text_draw_outline\>\`(shaped: :ref:\`RID\<class_RID\>\`, canvas: :ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, clip_l: :ref:\`float\<class_float\>\` = -1, clip_r: :ref:\`float\<class_float\>\` = -1, outline_size: :ref:\`int\<class_int\>\` = 1, color: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`shaped_text_duplicate\<class_TextServer_method_shaped_text_duplicate\>\`(rid: :ref:\`RID\<class_RID\>\`)
  :ref:\`float\<class_float\>\`                                              :ref:\`shaped_text_fit_to_width\<class_TextServer_method_shaped_text_fit_to_width\>\`(shaped: :ref:\`RID\<class_RID\>\`, width: :ref:\`float\<class_float\>\`, justification_flags: \|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\] = 3)
  :ref:\`float\<class_float\>\`                                              :ref:\`shaped_text_get_ascent\<class_TextServer_method_shaped_text_get_ascent\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`shaped_text_get_carets\<class_TextServer_method_shaped_text_get_carets\>\`(shaped: :ref:\`RID\<class_RID\>\`, position: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`shaped_text_get_character_breaks\<class_TextServer_method_shaped_text_get_character_breaks\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_get_custom_ellipsis\<class_TextServer_method_shaped_text_get_custom_ellipsis\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`shaped_text_get_custom_punctuation\<class_TextServer_method_shaped_text_get_custom_punctuation\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`shaped_text_get_descent\<class_TextServer_method_shaped_text_get_descent\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Direction\<enum_TextServer_Direction\>\`                            :ref:\`shaped_text_get_direction\<class_TextServer_method_shaped_text_get_direction\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Direction\<enum_TextServer_Direction\>\`                            :ref:\`shaped_text_get_dominant_direction_in_range\<class_TextServer_method_shaped_text_get_dominant_direction_in_range\>\`(shaped: :ref:\`RID\<class_RID\>\`, start: :ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_get_ellipsis_glyph_count\<class_TextServer_method_shaped_text_get_ellipsis_glyph_count\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`shaped_text_get_ellipsis_glyphs\<class_TextServer_method_shaped_text_get_ellipsis_glyphs\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_get_ellipsis_pos\<class_TextServer_method_shaped_text_get_ellipsis_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_get_glyph_count\<class_TextServer_method_shaped_text_get_glyph_count\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`shaped_text_get_glyphs\<class_TextServer_method_shaped_text_get_glyphs\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`shaped_text_get_grapheme_bounds\<class_TextServer_method_shaped_text_get_grapheme_bounds\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Direction\<enum_TextServer_Direction\>\`                            :ref:\`shaped_text_get_inferred_direction\<class_TextServer_method_shaped_text_get_inferred_direction\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`shaped_text_get_line_breaks\<class_TextServer_method_shaped_text_get_line_breaks\>\`(shaped: :ref:\`RID\<class_RID\>\`, width: :ref:\`float\<class_float\>\`, start: :ref:\`int\<class_int\>\` = 0, break_flags: \|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\] = 3) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`shaped_text_get_line_breaks_adv\<class_TextServer_method_shaped_text_get_line_breaks_adv\>\`(shaped: :ref:\`RID\<class_RID\>\`, width: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`, start: :ref:\`int\<class_int\>\` = 0, once: :ref:\`bool\<class_bool\>\` = true, break_flags: \|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\] = 3) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_get_object_glyph\<class_TextServer_method_shaped_text_get_object_glyph\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                        :ref:\`shaped_text_get_object_range\<class_TextServer_method_shaped_text_get_object_range\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                                              :ref:\`shaped_text_get_object_rect\<class_TextServer_method_shaped_text_get_object_rect\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`                                              :ref:\`shaped_text_get_objects\<class_TextServer_method_shaped_text_get_objects\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Orientation\<enum_TextServer_Orientation\>\`                        :ref:\`shaped_text_get_orientation\<class_TextServer_method_shaped_text_get_orientation\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`shaped_text_get_parent\<class_TextServer_method_shaped_text_get_parent\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`shaped_text_get_preserve_control\<class_TextServer_method_shaped_text_get_preserve_control\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`shaped_text_get_preserve_invalid\<class_TextServer_method_shaped_text_get_preserve_invalid\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                        :ref:\`shaped_text_get_range\<class_TextServer_method_shaped_text_get_range\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`                    :ref:\`shaped_text_get_selection\<class_TextServer_method_shaped_text_get_selection\>\`(shaped: :ref:\`RID\<class_RID\>\`, start: :ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`shaped_text_get_size\<class_TextServer_method_shaped_text_get_size\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_get_spacing\<class_TextServer_method_shaped_text_get_spacing\>\`(shaped: :ref:\`RID\<class_RID\>\`, spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_get_trim_pos\<class_TextServer_method_shaped_text_get_trim_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`shaped_text_get_underline_position\<class_TextServer_method_shaped_text_get_underline_position\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`shaped_text_get_underline_thickness\<class_TextServer_method_shaped_text_get_underline_thickness\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`shaped_text_get_width\<class_TextServer_method_shaped_text_get_width\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`shaped_text_get_word_breaks\<class_TextServer_method_shaped_text_get_word_breaks\>\`(shaped: :ref:\`RID\<class_RID\>\`, grapheme_flags: \|bitfield\|\[:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`\] = 264, skip_grapheme_flags: \|bitfield\|\[:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`\] = 4) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`shaped_text_has_object\<class_TextServer_method_shaped_text_has_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`shaped_text_has_visible_chars\<class_TextServer_method_shaped_text_has_visible_chars\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_hit_test_grapheme\<class_TextServer_method_shaped_text_hit_test_grapheme\>\`(shaped: :ref:\`RID\<class_RID\>\`, coords: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_hit_test_position\<class_TextServer_method_shaped_text_hit_test_position\>\`(shaped: :ref:\`RID\<class_RID\>\`, coords: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`shaped_text_is_ready\<class_TextServer_method_shaped_text_is_ready\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_next_character_pos\<class_TextServer_method_shaped_text_next_character_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_next_grapheme_pos\<class_TextServer_method_shaped_text_next_grapheme_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                   :ref:\`shaped_text_overrun_trim_to_width\<class_TextServer_method_shaped_text_overrun_trim_to_width\>\`(shaped: :ref:\`RID\<class_RID\>\`, width: :ref:\`float\<class_float\>\` = 0, overrun_trim_flags: \|bitfield\|\[:ref:\`TextOverrunFlag\<enum_TextServer_TextOverrunFlag\>\`\] = 0)
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_prev_character_pos\<class_TextServer_method_shaped_text_prev_character_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`shaped_text_prev_grapheme_pos\<class_TextServer_method_shaped_text_prev_grapheme_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`shaped_text_resize_object\<class_TextServer_method_shaped_text_resize_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`, size: :ref:\`Vector2\<class_Vector2\>\`, inline_align: :ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\` = 5, baseline: :ref:\`float\<class_float\>\` = 0.0)
  \|void\|                                                                   :ref:\`shaped_text_set_bidi_override\<class_TextServer_method_shaped_text_set_bidi_override\>\`(shaped: :ref:\`RID\<class_RID\>\`, override: :ref:\`Array\<class_Array\>\`)
  \|void\|                                                                   :ref:\`shaped_text_set_custom_ellipsis\<class_TextServer_method_shaped_text_set_custom_ellipsis\>\`(shaped: :ref:\`RID\<class_RID\>\`, char: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`shaped_text_set_custom_punctuation\<class_TextServer_method_shaped_text_set_custom_punctuation\>\`(shaped: :ref:\`RID\<class_RID\>\`, punct: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`shaped_text_set_direction\<class_TextServer_method_shaped_text_set_direction\>\`(shaped: :ref:\`RID\<class_RID\>\`, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0)
  \|void\|                                                                   :ref:\`shaped_text_set_orientation\<class_TextServer_method_shaped_text_set_orientation\>\`(shaped: :ref:\`RID\<class_RID\>\`, orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0)
  \|void\|                                                                   :ref:\`shaped_text_set_preserve_control\<class_TextServer_method_shaped_text_set_preserve_control\>\`(shaped: :ref:\`RID\<class_RID\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`shaped_text_set_preserve_invalid\<class_TextServer_method_shaped_text_set_preserve_invalid\>\`(shaped: :ref:\`RID\<class_RID\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`shaped_text_set_spacing\<class_TextServer_method_shaped_text_set_spacing\>\`(shaped: :ref:\`RID\<class_RID\>\`, spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                                                :ref:\`shaped_text_shape\<class_TextServer_method_shaped_text_shape\>\`(shaped: :ref:\`RID\<class_RID\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`shaped_text_sort_logical\<class_TextServer_method_shaped_text_sort_logical\>\`(shaped: :ref:\`RID\<class_RID\>\`)
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`shaped_text_substr\<class_TextServer_method_shaped_text_substr\>\`(shaped: :ref:\`RID\<class_RID\>\`, start: :ref:\`int\<class_int\>\`, length: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`shaped_text_tab_align\<class_TextServer_method_shaped_text_tab_align\>\`(shaped: :ref:\`RID\<class_RID\>\`, tab_stops: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`)
  :ref:\`bool\<class_bool\>\`                                                :ref:\`spoof_check\<class_TextServer_method_spoof_check\>\`(string: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`string_get_character_breaks\<class_TextServer_method_string_get_character_breaks\>\`(string: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\` = \"\") \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`string_get_word_breaks\<class_TextServer_method_string_get_word_breaks\>\`(string: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\` = \"\", chars_per_line: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`string_to_lower\<class_TextServer_method_string_to_lower\>\`(string: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\` = \"\") \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`string_to_title\<class_TextServer_method_string_to_title\>\`(string: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\` = \"\") \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`string_to_upper\<class_TextServer_method_string_to_upper\>\`(string: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\` = \"\") \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`strip_diacritics\<class_TextServer_method_strip_diacritics\>\`(string: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`tag_to_name\<class_TextServer_method_tag_to_name\>\`(tag: :ref:\`int\<class_int\>\`) \|const\|
  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **FontAntialiasing**:
:ref:\`🔗\<enum_TextServer_FontAntialiasing\>\`

:ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`
**FONT_ANTIALIASING_NONE** = `0`{.docutils .literal}

Font glyphs are rasterized as 1-bit bitmaps.

:ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`
**FONT_ANTIALIASING_GRAY** = `1`{.docutils .literal}

Font glyphs are rasterized as 8-bit grayscale anti-aliased bitmaps.

:ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`
**FONT_ANTIALIASING_LCD** = `2`{.docutils .literal}

Font glyphs are rasterized for LCD screens.

LCD subpixel layout is determined by the value of the
:ref:\`ProjectSettings.gui/theme/lcd_subpixel_layout\<class_ProjectSettings_property_gui/theme/lcd_subpixel_layout\>\`
setting.

LCD subpixel anti-aliasing mode is suitable only for rendering
horizontal, unscaled text in 2D.

------------------------------------------------------------------------

enum **FontLCDSubpixelLayout**:
:ref:\`🔗\<enum_TextServer_FontLCDSubpixelLayout\>\`

:ref:\`FontLCDSubpixelLayout\<enum_TextServer_FontLCDSubpixelLayout\>\`
**FONT_LCD_SUBPIXEL_LAYOUT_NONE** = `0`{.docutils .literal}

Unknown or unsupported subpixel layout, LCD subpixel antialiasing is
disabled.

:ref:\`FontLCDSubpixelLayout\<enum_TextServer_FontLCDSubpixelLayout\>\`
**FONT_LCD_SUBPIXEL_LAYOUT_HRGB** = `1`{.docutils .literal}

Horizontal RGB subpixel layout.

:ref:\`FontLCDSubpixelLayout\<enum_TextServer_FontLCDSubpixelLayout\>\`
**FONT_LCD_SUBPIXEL_LAYOUT_HBGR** = `2`{.docutils .literal}

Horizontal BGR subpixel layout.

:ref:\`FontLCDSubpixelLayout\<enum_TextServer_FontLCDSubpixelLayout\>\`
**FONT_LCD_SUBPIXEL_LAYOUT_VRGB** = `3`{.docutils .literal}

Vertical RGB subpixel layout.

:ref:\`FontLCDSubpixelLayout\<enum_TextServer_FontLCDSubpixelLayout\>\`
**FONT_LCD_SUBPIXEL_LAYOUT_VBGR** = `4`{.docutils .literal}

Vertical BGR subpixel layout.

:ref:\`FontLCDSubpixelLayout\<enum_TextServer_FontLCDSubpixelLayout\>\`
**FONT_LCD_SUBPIXEL_LAYOUT_MAX** = `5`{.docutils .literal}

Represents the size of the
:ref:\`FontLCDSubpixelLayout\<enum_TextServer_FontLCDSubpixelLayout\>\`
enum.

------------------------------------------------------------------------

enum **Direction**: :ref:\`🔗\<enum_TextServer_Direction\>\`

:ref:\`Direction\<enum_TextServer_Direction\>\` **DIRECTION_AUTO** =
`0`{.docutils .literal}

Text direction is determined based on contents and current locale.

:ref:\`Direction\<enum_TextServer_Direction\>\` **DIRECTION_LTR** =
`1`{.docutils .literal}

Text is written from left to right.

:ref:\`Direction\<enum_TextServer_Direction\>\` **DIRECTION_RTL** =
`2`{.docutils .literal}

Text is written from right to left.

:ref:\`Direction\<enum_TextServer_Direction\>\` **DIRECTION_INHERITED**
= `3`{.docutils .literal}

Text writing direction is the same as base string writing direction.
Used for BiDi override only.

------------------------------------------------------------------------

enum **Orientation**: :ref:\`🔗\<enum_TextServer_Orientation\>\`

:ref:\`Orientation\<enum_TextServer_Orientation\>\`
**ORIENTATION_HORIZONTAL** = `0`{.docutils .literal}

Text is written horizontally.

:ref:\`Orientation\<enum_TextServer_Orientation\>\`
**ORIENTATION_VERTICAL** = `1`{.docutils .literal}

Left to right text is written vertically from top to bottom.

Right to left text is written vertically from bottom to top.

------------------------------------------------------------------------

flags **JustificationFlag**:
:ref:\`🔗\<enum_TextServer_JustificationFlag\>\`

:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`
**JUSTIFICATION_NONE** = `0`{.docutils .literal}

Do not justify text.

:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`
**JUSTIFICATION_KASHIDA** = `1`{.docutils .literal}

Justify text by adding and removing kashidas.

:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`
**JUSTIFICATION_WORD_BOUND** = `2`{.docutils .literal}

Justify text by changing width of the spaces between the words.

:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`
**JUSTIFICATION_TRIM_EDGE_SPACES** = `4`{.docutils .literal}

Remove trailing and leading spaces from the justified text.

:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`
**JUSTIFICATION_AFTER_LAST_TAB** = `8`{.docutils .literal}

Only apply justification to the part of the text after the last tab.

:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`
**JUSTIFICATION_CONSTRAIN_ELLIPSIS** = `16`{.docutils .literal}

Apply justification to the trimmed line with ellipsis.

:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`
**JUSTIFICATION_SKIP_LAST_LINE** = `32`{.docutils .literal}

Do not apply justification to the last line of the paragraph.

:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`
**JUSTIFICATION_SKIP_LAST_LINE_WITH_VISIBLE_CHARS** = `64`{.docutils
.literal}

Do not apply justification to the last line of the paragraph with
visible characters (takes precedence over
:ref:\`JUSTIFICATION_SKIP_LAST_LINE\<class_TextServer_constant_JUSTIFICATION_SKIP_LAST_LINE\>\`).

:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`
**JUSTIFICATION_DO_NOT_SKIP_SINGLE_LINE** = `128`{.docutils .literal}

Always apply justification to the paragraphs with a single line
(:ref:\`JUSTIFICATION_SKIP_LAST_LINE\<class_TextServer_constant_JUSTIFICATION_SKIP_LAST_LINE\>\`
and
:ref:\`JUSTIFICATION_SKIP_LAST_LINE_WITH_VISIBLE_CHARS\<class_TextServer_constant_JUSTIFICATION_SKIP_LAST_LINE_WITH_VISIBLE_CHARS\>\`
are ignored).

------------------------------------------------------------------------

enum **AutowrapMode**: :ref:\`🔗\<enum_TextServer_AutowrapMode\>\`

:ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\` **AUTOWRAP_OFF** =
`0`{.docutils .literal}

Autowrap is disabled.

:ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`
**AUTOWRAP_ARBITRARY** = `1`{.docutils .literal}

Wraps the text inside the node\'s bounding rectangle by allowing to
break lines at arbitrary positions, which is useful when very limited
space is available.

:ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\` **AUTOWRAP_WORD**
= `2`{.docutils .literal}

Wraps the text inside the node\'s bounding rectangle by soft-breaking
between words.

:ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`
**AUTOWRAP_WORD_SMART** = `3`{.docutils .literal}

Behaves similarly to
:ref:\`AUTOWRAP_WORD\<class_TextServer_constant_AUTOWRAP_WORD\>\`, but
force-breaks a word if that single word does not fit in one line.

------------------------------------------------------------------------

flags **LineBreakFlag**: :ref:\`🔗\<enum_TextServer_LineBreakFlag\>\`

:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\` **BREAK_NONE** =
`0`{.docutils .literal}

Do not break the line.

:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`
**BREAK_MANDATORY** = `1`{.docutils .literal}

Break the line at the line mandatory break characters (e.g.
`"\n"`{.docutils .literal}).

:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`
**BREAK_WORD_BOUND** = `2`{.docutils .literal}

Break the line between the words.

:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`
**BREAK_GRAPHEME_BOUND** = `4`{.docutils .literal}

Break the line between any unconnected graphemes.

:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`
**BREAK_ADAPTIVE** = `8`{.docutils .literal}

Should be used only in conjunction with
:ref:\`BREAK_WORD_BOUND\<class_TextServer_constant_BREAK_WORD_BOUND\>\`,
break the line between any unconnected graphemes, if it\'s impossible to
break it between the words.

:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`
**BREAK_TRIM_EDGE_SPACES** = `16`{.docutils .literal}

**Deprecated:** Use
`BREAK_TRIM_START_EDGE_SPACES | BREAK_TRIM_END_EDGE_SPACES`{.docutils
.literal} instead.

Remove edge spaces from the broken line segments.

:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`
**BREAK_TRIM_INDENT** = `32`{.docutils .literal}

Subtract first line indentation width from all lines after the first
one.

:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`
**BREAK_TRIM_START_EDGE_SPACES** = `64`{.docutils .literal}

Remove spaces and line break characters from the start of broken line
segments.

E.g, after line breaking, the second segment of the following text
`test  \n  next`{.docutils .literal}, is `next`{.docutils .literal} if
the flag is set, and \`\` next\`\` if it is not.

:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`
**BREAK_TRIM_END_EDGE_SPACES** = `128`{.docutils .literal}

Remove spaces and line break characters from the end of broken line
segments.

E.g, after line breaking, the first segment of the following text
`test  \n  next`{.docutils .literal}, is `test`{.docutils .literal} if
the flag is set, and `test  \n`{.docutils .literal} if it is not.

------------------------------------------------------------------------

enum **VisibleCharactersBehavior**:
:ref:\`🔗\<enum_TextServer_VisibleCharactersBehavior\>\`

:ref:\`VisibleCharactersBehavior\<enum_TextServer_VisibleCharactersBehavior\>\`
**VC_CHARS_BEFORE_SHAPING** = `0`{.docutils .literal}

Trims text before the shaping. e.g, increasing
:ref:\`Label.visible_characters\<class_Label_property_visible_characters\>\`
or
:ref:\`RichTextLabel.visible_characters\<class_RichTextLabel_property_visible_characters\>\`
value is visually identical to typing the text.

**Note:** In this mode, trimmed text is not processed at all. It is not
accounted for in line breaking and size calculations.

:ref:\`VisibleCharactersBehavior\<enum_TextServer_VisibleCharactersBehavior\>\`
**VC_CHARS_AFTER_SHAPING** = `1`{.docutils .literal}

Displays glyphs that are mapped to the first
:ref:\`Label.visible_characters\<class_Label_property_visible_characters\>\`
or
:ref:\`RichTextLabel.visible_characters\<class_RichTextLabel_property_visible_characters\>\`
characters from the beginning of the text.

:ref:\`VisibleCharactersBehavior\<enum_TextServer_VisibleCharactersBehavior\>\`
**VC_GLYPHS_AUTO** = `2`{.docutils .literal}

Displays
:ref:\`Label.visible_ratio\<class_Label_property_visible_ratio\>\` or
:ref:\`RichTextLabel.visible_ratio\<class_RichTextLabel_property_visible_ratio\>\`
glyphs, starting from the left or from the right, depending on
:ref:\`Control.layout_direction\<class_Control_property_layout_direction\>\`
value.

:ref:\`VisibleCharactersBehavior\<enum_TextServer_VisibleCharactersBehavior\>\`
**VC_GLYPHS_LTR** = `3`{.docutils .literal}

Displays
:ref:\`Label.visible_ratio\<class_Label_property_visible_ratio\>\` or
:ref:\`RichTextLabel.visible_ratio\<class_RichTextLabel_property_visible_ratio\>\`
glyphs, starting from the left.

:ref:\`VisibleCharactersBehavior\<enum_TextServer_VisibleCharactersBehavior\>\`
**VC_GLYPHS_RTL** = `4`{.docutils .literal}

Displays
:ref:\`Label.visible_ratio\<class_Label_property_visible_ratio\>\` or
:ref:\`RichTextLabel.visible_ratio\<class_RichTextLabel_property_visible_ratio\>\`
glyphs, starting from the right.

------------------------------------------------------------------------

enum **OverrunBehavior**: :ref:\`🔗\<enum_TextServer_OverrunBehavior\>\`

:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
**OVERRUN_NO_TRIMMING** = `0`{.docutils .literal}

No text trimming is performed.

:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
**OVERRUN_TRIM_CHAR** = `1`{.docutils .literal}

Trims the text per character.

:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
**OVERRUN_TRIM_WORD** = `2`{.docutils .literal}

Trims the text per word.

:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
**OVERRUN_TRIM_ELLIPSIS** = `3`{.docutils .literal}

Trims the text per character and adds an ellipsis to indicate that parts
are hidden if trimmed text is 6 characters or longer.

:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
**OVERRUN_TRIM_WORD_ELLIPSIS** = `4`{.docutils .literal}

Trims the text per word and adds an ellipsis to indicate that parts are
hidden if trimmed text is 6 characters or longer.

:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
**OVERRUN_TRIM_ELLIPSIS_FORCE** = `5`{.docutils .literal}

Trims the text per character and adds an ellipsis to indicate that parts
are hidden regardless of trimmed text length.

:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
**OVERRUN_TRIM_WORD_ELLIPSIS_FORCE** = `6`{.docutils .literal}

Trims the text per word and adds an ellipsis to indicate that parts are
hidden regardless of trimmed text length.

------------------------------------------------------------------------

flags **TextOverrunFlag**:
:ref:\`🔗\<enum_TextServer_TextOverrunFlag\>\`

:ref:\`TextOverrunFlag\<enum_TextServer_TextOverrunFlag\>\`
**OVERRUN_NO_TRIM** = `0`{.docutils .literal}

No trimming is performed.

:ref:\`TextOverrunFlag\<enum_TextServer_TextOverrunFlag\>\`
**OVERRUN_TRIM** = `1`{.docutils .literal}

Trims the text when it exceeds the given width.

:ref:\`TextOverrunFlag\<enum_TextServer_TextOverrunFlag\>\`
**OVERRUN_TRIM_WORD_ONLY** = `2`{.docutils .literal}

Trims the text per word instead of per grapheme.

:ref:\`TextOverrunFlag\<enum_TextServer_TextOverrunFlag\>\`
**OVERRUN_ADD_ELLIPSIS** = `4`{.docutils .literal}

Determines whether an ellipsis should be added at the end of the text.

:ref:\`TextOverrunFlag\<enum_TextServer_TextOverrunFlag\>\`
**OVERRUN_ENFORCE_ELLIPSIS** = `8`{.docutils .literal}

Determines whether the ellipsis at the end of the text is enforced and
may not be hidden.

:ref:\`TextOverrunFlag\<enum_TextServer_TextOverrunFlag\>\`
**OVERRUN_JUSTIFICATION_AWARE** = `16`{.docutils .literal}

Accounts for the text being justified before attempting to trim it (see
:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`).

:ref:\`TextOverrunFlag\<enum_TextServer_TextOverrunFlag\>\`
**OVERRUN_SHORT_STRING_ELLIPSIS** = `32`{.docutils .literal}

Determines whether the ellipsis should be added regardless of the string
length, otherwise it is added only if the string is 6 characters or
longer.

------------------------------------------------------------------------

flags **GraphemeFlag**: :ref:\`🔗\<enum_TextServer_GraphemeFlag\>\`

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_VALID** = `1`{.docutils .literal}

Grapheme is supported by the font, and can be drawn.

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_RTL** = `2`{.docutils .literal}

Grapheme is part of right-to-left or bottom-to-top run.

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_VIRTUAL** = `4`{.docutils .literal}

Grapheme is not part of source text, it was added by justification
process.

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_SPACE** = `8`{.docutils .literal}

Grapheme is whitespace.

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_BREAK_HARD** = `16`{.docutils .literal}

Grapheme is mandatory break point (e.g. `"\n"`{.docutils .literal}).

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_BREAK_SOFT** = `32`{.docutils .literal}

Grapheme is optional break point (e.g. space).

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_TAB** = `64`{.docutils .literal}

Grapheme is the tabulation character.

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_ELONGATION** = `128`{.docutils .literal}

Grapheme is kashida.

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_PUNCTUATION** = `256`{.docutils .literal}

Grapheme is punctuation character.

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_UNDERSCORE** = `512`{.docutils .literal}

Grapheme is underscore character.

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_CONNECTED** = `1024`{.docutils .literal}

Grapheme is connected to the previous grapheme. Breaking line before
this grapheme is not safe.

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_SAFE_TO_INSERT_TATWEEL** = `2048`{.docutils .literal}

It is safe to insert a U+0640 before this grapheme for elongation.

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_EMBEDDED_OBJECT** = `4096`{.docutils .literal}

Grapheme is an object replacement character for the embedded object.

:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
**GRAPHEME_IS_SOFT_HYPHEN** = `8192`{.docutils .literal}

Grapheme is a soft hyphen.

------------------------------------------------------------------------

enum **Hinting**: :ref:\`🔗\<enum_TextServer_Hinting\>\`

:ref:\`Hinting\<enum_TextServer_Hinting\>\` **HINTING_NONE** =
`0`{.docutils .literal}

Disables font hinting (smoother but less crisp).

:ref:\`Hinting\<enum_TextServer_Hinting\>\` **HINTING_LIGHT** =
`1`{.docutils .literal}

Use the light font hinting mode.

:ref:\`Hinting\<enum_TextServer_Hinting\>\` **HINTING_NORMAL** =
`2`{.docutils .literal}

Use the default font hinting mode (crisper but less smooth).

**Note:** This hinting mode changes both horizontal and vertical glyph
metrics. If applied to monospace font, some glyphs might have different
width.

------------------------------------------------------------------------

enum **SubpixelPositioning**:
:ref:\`🔗\<enum_TextServer_SubpixelPositioning\>\`

:ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`
**SUBPIXEL_POSITIONING_DISABLED** = `0`{.docutils .literal}

Glyph horizontal position is rounded to the whole pixel size, each glyph
is rasterized once.

:ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`
**SUBPIXEL_POSITIONING_AUTO** = `1`{.docutils .literal}

Glyph horizontal position is rounded based on font size.

- To one quarter of the pixel size if font size is smaller or equal to
  :ref:\`SUBPIXEL_POSITIONING_ONE_QUARTER_MAX_SIZE\<class_TextServer_constant_SUBPIXEL_POSITIONING_ONE_QUARTER_MAX_SIZE\>\`.
- To one half of the pixel size if font size is smaller or equal to
  :ref:\`SUBPIXEL_POSITIONING_ONE_HALF_MAX_SIZE\<class_TextServer_constant_SUBPIXEL_POSITIONING_ONE_HALF_MAX_SIZE\>\`.
- To the whole pixel size for larger fonts.

:ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`
**SUBPIXEL_POSITIONING_ONE_HALF** = `2`{.docutils .literal}

Glyph horizontal position is rounded to one half of the pixel size, each
glyph is rasterized up to two times.

:ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`
**SUBPIXEL_POSITIONING_ONE_QUARTER** = `3`{.docutils .literal}

Glyph horizontal position is rounded to one quarter of the pixel size,
each glyph is rasterized up to four times.

:ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`
**SUBPIXEL_POSITIONING_ONE_HALF_MAX_SIZE** = `20`{.docutils .literal}

Maximum font size which will use \"one half of the pixel\" subpixel
positioning in
:ref:\`SUBPIXEL_POSITIONING_AUTO\<class_TextServer_constant_SUBPIXEL_POSITIONING_AUTO\>\`
mode.

:ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`
**SUBPIXEL_POSITIONING_ONE_QUARTER_MAX_SIZE** = `16`{.docutils .literal}

Maximum font size which will use \"one quarter of the pixel\" subpixel
positioning in
:ref:\`SUBPIXEL_POSITIONING_AUTO\<class_TextServer_constant_SUBPIXEL_POSITIONING_AUTO\>\`
mode.

------------------------------------------------------------------------

enum **Feature**: :ref:\`🔗\<enum_TextServer_Feature\>\`

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_SIMPLE_LAYOUT** =
`1`{.docutils .literal}

TextServer supports simple text layouts.

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_BIDI_LAYOUT** =
`2`{.docutils .literal}

TextServer supports bidirectional text layouts.

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_VERTICAL_LAYOUT**
= `4`{.docutils .literal}

TextServer supports vertical layouts.

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_SHAPING** =
`8`{.docutils .literal}

TextServer supports complex text shaping.

:ref:\`Feature\<enum_TextServer_Feature\>\`
**FEATURE_KASHIDA_JUSTIFICATION** = `16`{.docutils .literal}

TextServer supports justification using kashidas.

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_BREAK_ITERATORS**
= `32`{.docutils .literal}

TextServer supports complex line/word breaking rules (e.g. dictionary
based).

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_FONT_BITMAP** =
`64`{.docutils .literal}

TextServer supports loading bitmap fonts.

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_FONT_DYNAMIC** =
`128`{.docutils .literal}

TextServer supports loading dynamic (TrueType, OpeType, etc.) fonts.

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_FONT_MSDF** =
`256`{.docutils .literal}

TextServer supports multichannel signed distance field dynamic font
rendering.

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_FONT_SYSTEM** =
`512`{.docutils .literal}

TextServer supports loading system fonts.

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_FONT_VARIABLE** =
`1024`{.docutils .literal}

TextServer supports variable fonts.

:ref:\`Feature\<enum_TextServer_Feature\>\`
**FEATURE_CONTEXT_SENSITIVE_CASE_CONVERSION** = `2048`{.docutils
.literal}

TextServer supports locale dependent and context sensitive case
conversion.

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_USE_SUPPORT_DATA**
= `4096`{.docutils .literal}

TextServer require external data file for some features, see
:ref:\`load_support_data()\<class_TextServer_method_load_support_data\>\`.

:ref:\`Feature\<enum_TextServer_Feature\>\`
**FEATURE_UNICODE_IDENTIFIERS** = `8192`{.docutils .literal}

TextServer supports UAX #31 identifier validation, see
:ref:\`is_valid_identifier()\<class_TextServer_method_is_valid_identifier\>\`.

:ref:\`Feature\<enum_TextServer_Feature\>\` **FEATURE_UNICODE_SECURITY**
= `16384`{.docutils .literal}

TextServer supports [Unicode Technical Report
#36](https://unicode.org/reports/tr36/){.reference .external} and
[Unicode Technical Standard
#39](https://unicode.org/reports/tr39/){.reference .external} based
spoof detection features.

------------------------------------------------------------------------

enum **ContourPointTag**: :ref:\`🔗\<enum_TextServer_ContourPointTag\>\`

:ref:\`ContourPointTag\<enum_TextServer_ContourPointTag\>\`
**CONTOUR_CURVE_TAG_ON** = `1`{.docutils .literal}

Contour point is on the curve.

:ref:\`ContourPointTag\<enum_TextServer_ContourPointTag\>\`
**CONTOUR_CURVE_TAG_OFF_CONIC** = `0`{.docutils .literal}

Contour point isn\'t on the curve, but serves as a control point for a
conic (quadratic) Bézier arc.

:ref:\`ContourPointTag\<enum_TextServer_ContourPointTag\>\`
**CONTOUR_CURVE_TAG_OFF_CUBIC** = `2`{.docutils .literal}

Contour point isn\'t on the curve, but serves as a control point for a
cubic Bézier arc.

------------------------------------------------------------------------

enum **SpacingType**: :ref:\`🔗\<enum_TextServer_SpacingType\>\`

:ref:\`SpacingType\<enum_TextServer_SpacingType\>\` **SPACING_GLYPH** =
`0`{.docutils .literal}

Spacing for each glyph.

:ref:\`SpacingType\<enum_TextServer_SpacingType\>\` **SPACING_SPACE** =
`1`{.docutils .literal}

Spacing for the space character.

:ref:\`SpacingType\<enum_TextServer_SpacingType\>\` **SPACING_TOP** =
`2`{.docutils .literal}

Spacing at the top of the line.

:ref:\`SpacingType\<enum_TextServer_SpacingType\>\` **SPACING_BOTTOM** =
`3`{.docutils .literal}

Spacing at the bottom of the line.

:ref:\`SpacingType\<enum_TextServer_SpacingType\>\` **SPACING_MAX** =
`4`{.docutils .literal}

Represents the size of the
:ref:\`SpacingType\<enum_TextServer_SpacingType\>\` enum.

------------------------------------------------------------------------

flags **FontStyle**: :ref:\`🔗\<enum_TextServer_FontStyle\>\`

:ref:\`FontStyle\<enum_TextServer_FontStyle\>\` **FONT_BOLD** =
`1`{.docutils .literal}

Font is bold.

:ref:\`FontStyle\<enum_TextServer_FontStyle\>\` **FONT_ITALIC** =
`2`{.docutils .literal}

Font is italic or oblique.

:ref:\`FontStyle\<enum_TextServer_FontStyle\>\` **FONT_FIXED_WIDTH** =
`4`{.docutils .literal}

Font has fixed-width characters (also known as monospace).

------------------------------------------------------------------------

enum **StructuredTextParser**:
:ref:\`🔗\<enum_TextServer_StructuredTextParser\>\`

:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
**STRUCTURED_TEXT_DEFAULT** = `0`{.docutils .literal}

Use default Unicode BiDi algorithm.

:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
**STRUCTURED_TEXT_URI** = `1`{.docutils .literal}

BiDi override for URI.

:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
**STRUCTURED_TEXT_FILE** = `2`{.docutils .literal}

BiDi override for file path.

:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
**STRUCTURED_TEXT_EMAIL** = `3`{.docutils .literal}

BiDi override for email.

:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
**STRUCTURED_TEXT_LIST** = `4`{.docutils .literal}

BiDi override for lists. Structured text options: list separator
:ref:\`String\<class_String\>\`.

:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
**STRUCTURED_TEXT_GDSCRIPT** = `5`{.docutils .literal}

BiDi override for GDScript.

:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
**STRUCTURED_TEXT_CUSTOM** = `6`{.docutils .literal}

User defined structured text BiDi override function.

------------------------------------------------------------------------

enum **FixedSizeScaleMode**:
:ref:\`🔗\<enum_TextServer_FixedSizeScaleMode\>\`

:ref:\`FixedSizeScaleMode\<enum_TextServer_FixedSizeScaleMode\>\`
**FIXED_SIZE_SCALE_DISABLE** = `0`{.docutils .literal}

Bitmap font is not scaled.

:ref:\`FixedSizeScaleMode\<enum_TextServer_FixedSizeScaleMode\>\`
**FIXED_SIZE_SCALE_INTEGER_ONLY** = `1`{.docutils .literal}

Bitmap font is scaled to the closest integer multiple of the font\'s
fixed size. This is the recommended option for pixel art fonts.

:ref:\`FixedSizeScaleMode\<enum_TextServer_FixedSizeScaleMode\>\`
**FIXED_SIZE_SCALE_ENABLED** = `2`{.docutils .literal}

Bitmap font is scaled to an arbitrary (fractional) size. This is the
recommended option for non-pixel art fonts.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`RID\<class_RID\>\` **create_font**()
:ref:\`🔗\<class_TextServer_method_create_font\>\`

Creates a new, empty font cache entry resource. To free the resulting
resource, use the
:ref:\`free_rid()\<class_TextServer_method_free_rid\>\` method.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **create_font_linked_variation**(font_rid:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_TextServer_method_create_font_linked_variation\>\`

Creates a new variation existing font which is reusing the same glyph
cache and font data. To free the resulting resource, use the
:ref:\`free_rid()\<class_TextServer_method_free_rid\>\` method.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **create_shaped_text**(direction:
:ref:\`Direction\<enum_TextServer_Direction\>\` = 0, orientation:
:ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0)
:ref:\`🔗\<class_TextServer_method_create_shaped_text\>\`

Creates a new buffer for complex text layout, with the given
`direction`{.docutils .literal} and `orientation`{.docutils .literal}.
To free the resulting buffer, use
:ref:\`free_rid()\<class_TextServer_method_free_rid\>\` method.

**Note:** Direction is ignored if server does not support
:ref:\`FEATURE_BIDI_LAYOUT\<class_TextServer_constant_FEATURE_BIDI_LAYOUT\>\`
feature (supported by
:ref:\`TextServerAdvanced\<class_TextServerAdvanced\>\`).

**Note:** Orientation is ignored if server does not support
:ref:\`FEATURE_VERTICAL_LAYOUT\<class_TextServer_constant_FEATURE_VERTICAL_LAYOUT\>\`
feature (supported by
:ref:\`TextServerAdvanced\<class_TextServerAdvanced\>\`).

------------------------------------------------------------------------

\|void\| **draw_hex_code_box**(canvas: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`,
index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
\|const\| :ref:\`🔗\<class_TextServer_method_draw_hex_code_box\>\`

Draws box displaying character hexadecimal code. Used for replacing
missing characters.

------------------------------------------------------------------------

\|void\| **font_clear_glyphs**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_TextServer_method_font_clear_glyphs\>\`

Removes all rendered glyph information from the cache entry.

**Note:** This function will not remove textures associated with the
glyphs, use
:ref:\`font_remove_texture()\<class_TextServer_method_font_remove_texture\>\`
to remove them manually.

------------------------------------------------------------------------

\|void\| **font_clear_kerning_map**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_clear_kerning_map\>\`

Removes all kerning overrides.

------------------------------------------------------------------------

\|void\| **font_clear_size_cache**(font_rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_TextServer_method_font_clear_size_cache\>\`

Removes all font sizes from the cache entry.

------------------------------------------------------------------------

\|void\| **font_clear_system_fallback_cache**()
:ref:\`🔗\<class_TextServer_method_font_clear_system_fallback_cache\>\`

Frees all automatically loaded system fonts.

------------------------------------------------------------------------

\|void\| **font_clear_textures**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_TextServer_method_font_clear_textures\>\`

Removes all textures from font cache entry.

**Note:** This function will not remove glyphs associated with the
texture, use
:ref:\`font_remove_glyph()\<class_TextServer_method_font_remove_glyph\>\`
to remove them manually.

------------------------------------------------------------------------

\|void\| **font_draw_glyph**(font_rid: :ref:\`RID\<class_RID\>\`,
canvas: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, pos:
:ref:\`Vector2\<class_Vector2\>\`, index: :ref:\`int\<class_int\>\`,
color: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), oversampling:
:ref:\`float\<class_float\>\` = 0.0) \|const\|
:ref:\`🔗\<class_TextServer_method_font_draw_glyph\>\`

Draws single glyph into a canvas item at the position, using
`font_rid`{.docutils .literal} at the size `size`{.docutils .literal}.
If `oversampling`{.docutils .literal} is greater than zero, it is used
as font oversampling factor, otherwise viewport oversampling settings
are used.

**Note:** Glyph index is specific to the font, use glyphs indices
returned by
:ref:\`shaped_text_get_glyphs()\<class_TextServer_method_shaped_text_get_glyphs\>\`
or
:ref:\`font_get_glyph_index()\<class_TextServer_method_font_get_glyph_index\>\`.

**Note:** If there are pending glyphs to render, calling this function
might trigger the texture cache update.

------------------------------------------------------------------------

\|void\| **font_draw_glyph_outline**(font_rid:
:ref:\`RID\<class_RID\>\`, canvas: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`, outline_size: :ref:\`int\<class_int\>\`, pos:
:ref:\`Vector2\<class_Vector2\>\`, index: :ref:\`int\<class_int\>\`,
color: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), oversampling:
:ref:\`float\<class_float\>\` = 0.0) \|const\|
:ref:\`🔗\<class_TextServer_method_font_draw_glyph_outline\>\`

Draws single glyph outline of size `outline_size`{.docutils .literal}
into a canvas item at the position, using `font_rid`{.docutils .literal}
at the size `size`{.docutils .literal}. If `oversampling`{.docutils
.literal} is greater than zero, it is used as font oversampling factor,
otherwise viewport oversampling settings are used.

**Note:** Glyph index is specific to the font, use glyphs indices
returned by
:ref:\`shaped_text_get_glyphs()\<class_TextServer_method_shaped_text_get_glyphs\>\`
or
:ref:\`font_get_glyph_index()\<class_TextServer_method_font_get_glyph_index\>\`.

**Note:** If there are pending glyphs to render, calling this function
might trigger the texture cache update.

------------------------------------------------------------------------

:ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`
**font_get_antialiasing**(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_antialiasing\>\`

Returns font anti-aliasing mode.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **font_get_ascent**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_ascent\>\`

Returns the font ascent (number of pixels above the baseline).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **font_get_baseline_offset**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_baseline_offset\>\`

Returns extra baseline offset (as a fraction of font height).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_char_from_glyph_index**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_char_from_glyph_index\>\`

Returns character code associated with `glyph_index`{.docutils
.literal}, or `0`{.docutils .literal} if `glyph_index`{.docutils
.literal} is invalid. See
:ref:\`font_get_glyph_index()\<class_TextServer_method_font_get_glyph_index\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **font_get_descent**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_descent\>\`

Returns the font descent (number of pixels below the baseline).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**font_get_disable_embedded_bitmaps**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_disable_embedded_bitmaps\>\`

Returns whether the font\'s embedded bitmap loading is disabled.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **font_get_embolden**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_embolden\>\`

Returns font embolden strength.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_face_count**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_face_count\>\`

Returns number of faces in the TrueType / OpenType collection.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_face_index**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_face_index\>\`

Returns an active face index in the TrueType / OpenType collection.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_fixed_size**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_fixed_size\>\`

Returns bitmap font fixed size.

------------------------------------------------------------------------

:ref:\`FixedSizeScaleMode\<enum_TextServer_FixedSizeScaleMode\>\`
**font_get_fixed_size_scale_mode**(font_rid: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_font_get_fixed_size_scale_mode\>\`

Returns bitmap font scaling mode.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **font_get_generate_mipmaps**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_generate_mipmaps\>\`

Returns `true`{.docutils .literal} if font texture mipmap generation is
enabled.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **font_get_global_oversampling**()
\|const\|
:ref:\`🔗\<class_TextServer_method_font_get_global_oversampling\>\`

**Deprecated:** Use :ref:\`Viewport\<class_Viewport\>\` oversampling, or
the `oversampling`{.docutils .literal} argument of the
`draw_*`{.docutils .literal} methods instead.

This method does nothing and always returns `1.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **font_get_glyph_advance**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_glyph_advance\>\`

Returns glyph advance (offset of the next glyph).

**Note:** Advance for glyphs outlines is the same as the base glyph
advance and is not saved.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**font_get_glyph_contours**(font: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_glyph_contours\>\`

Returns outline contours of the glyph as a
:ref:\`Dictionary\<class_Dictionary\>\` with the following contents:

`points`{.docutils .literal} -
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, containing
outline points. `x`{.docutils .literal} and `y`{.docutils .literal} are
point coordinates. `z`{.docutils .literal} is the type of the point,
using the :ref:\`ContourPointTag\<enum_TextServer_ContourPointTag\>\`
values.

`contours`{.docutils .literal} -
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`, containing indices
the end points of each contour.

`orientation`{.docutils .literal} - :ref:\`bool\<class_bool\>\`, contour
orientation. If `true`{.docutils .literal}, clockwise contours must be
filled.

- Two successive
  :ref:\`CONTOUR_CURVE_TAG_ON\<class_TextServer_constant_CONTOUR_CURVE_TAG_ON\>\`
  points indicate a line segment.
- One
  :ref:\`CONTOUR_CURVE_TAG_OFF_CONIC\<class_TextServer_constant_CONTOUR_CURVE_TAG_OFF_CONIC\>\`
  point between two
  :ref:\`CONTOUR_CURVE_TAG_ON\<class_TextServer_constant_CONTOUR_CURVE_TAG_ON\>\`
  points indicates a single conic (quadratic) Bézier arc.
- Two
  :ref:\`CONTOUR_CURVE_TAG_OFF_CUBIC\<class_TextServer_constant_CONTOUR_CURVE_TAG_OFF_CUBIC\>\`
  points between two
  :ref:\`CONTOUR_CURVE_TAG_ON\<class_TextServer_constant_CONTOUR_CURVE_TAG_ON\>\`
  points indicate a single cubic Bézier arc.
- Two successive
  :ref:\`CONTOUR_CURVE_TAG_OFF_CONIC\<class_TextServer_constant_CONTOUR_CURVE_TAG_OFF_CONIC\>\`
  points indicate two successive conic (quadratic) Bézier arcs with a
  virtual
  :ref:\`CONTOUR_CURVE_TAG_ON\<class_TextServer_constant_CONTOUR_CURVE_TAG_ON\>\`
  point at their middle.
- Each contour is closed. The last point of a contour uses the first
  point of a contour as its next point, and vice versa. The first point
  can be
  :ref:\`CONTOUR_CURVE_TAG_OFF_CONIC\<class_TextServer_constant_CONTOUR_CURVE_TAG_OFF_CONIC\>\`
  point.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_glyph_index**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, char:
:ref:\`int\<class_int\>\`, variation_selector:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_glyph_index\>\`

Returns the glyph index of a `char`{.docutils .literal}, optionally
modified by the `variation_selector`{.docutils .literal}. See
:ref:\`font_get_char_from_glyph_index()\<class_TextServer_method_font_get_char_from_glyph_index\>\`.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**font_get_glyph_list**(font_rid: :ref:\`RID\<class_RID\>\`, size:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_glyph_list\>\`

Returns list of rendered glyphs in the cache entry.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **font_get_glyph_offset**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_glyph_offset\>\`

Returns glyph offset from the baseline.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **font_get_glyph_size**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_glyph_size\>\`

Returns size of the glyph.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_glyph_texture_idx**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_glyph_texture_idx\>\`

Returns index of the cache texture containing the glyph.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **font_get_glyph_texture_rid**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_glyph_texture_rid\>\`

Returns resource ID of the cache texture containing the glyph.

**Note:** If there are pending glyphs to render, calling this function
might trigger the texture cache update.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**font_get_glyph_texture_size**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_glyph_texture_size\>\`

Returns size of the cache texture containing the glyph.

**Note:** If there are pending glyphs to render, calling this function
might trigger the texture cache update.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **font_get_glyph_uv_rect**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_glyph_uv_rect\>\`

Returns rectangle in the cache texture containing the glyph.

------------------------------------------------------------------------

:ref:\`Hinting\<enum_TextServer_Hinting\>\`
**font_get_hinting**(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_hinting\>\`

Returns the font hinting mode. Used by dynamic fonts only.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**font_get_keep_rounding_remainders**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_keep_rounding_remainders\>\`

Returns glyph position rounding behavior. If set to `true`{.docutils
.literal}, when aligning glyphs to the pixel boundaries rounding
remainders are accumulated to ensure more uniform glyph distribution.
This setting has no effect if subpixel positioning is enabled.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **font_get_kerning**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_pair:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_kerning\>\`

Returns kerning for the pair of glyphs.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]
**font_get_kerning_list**(font_rid: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_kerning_list\>\`

Returns list of the kerning overrides.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**font_get_language_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextServer_method_font_get_language_support_override\>\`

Returns `true`{.docutils .literal} if support override is enabled for
the `language`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**font_get_language_support_overrides**(font_rid:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_TextServer_method_font_get_language_support_overrides\>\`

Returns list of language support overrides.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_msdf_pixel_range**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_msdf_pixel_range\>\`

Returns the width of the range around the shape between the minimum and
maximum representable signed distance.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_msdf_size**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_msdf_size\>\`

Returns source font size used to generate MSDF textures.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **font_get_name**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_name\>\`

Returns font family name.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**font_get_opentype_feature_overrides**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_opentype_feature_overrides\>\`

Returns font OpenType feature set override.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**font_get_ot_name_strings**(font_rid: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_font_get_ot_name_strings\>\`

Returns :ref:\`Dictionary\<class_Dictionary\>\` with OpenType font name
strings (localized font names, version, description, license
information, sample text, etc.).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **font_get_oversampling**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_oversampling\>\`

Returns oversampling factor override. If set to a positive value,
overrides the oversampling factor of the viewport this font is used in.
See
:ref:\`Viewport.oversampling\<class_Viewport_property_oversampling\>\`.
This value doesn\'t override the `oversampling`{.docutils .literal}
parameter of `draw_*`{.docutils .literal} methods. Used by dynamic fonts
only.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **font_get_scale**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_scale\>\`

Returns scaling factor of the color bitmap font.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**font_get_script_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextServer_method_font_get_script_support_override\>\`

Returns `true`{.docutils .literal} if support override is enabled for
the `script`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**font_get_script_support_overrides**(font_rid:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_TextServer_method_font_get_script_support_overrides\>\`

Returns list of script support overrides.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**font_get_size_cache_info**(font_rid: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_font_get_size_cache_info\>\`

Returns font cache information, each entry contains the following
fields: `Vector2i size_px`{.docutils .literal} - font size in pixels,
`float viewport_oversampling`{.docutils .literal} - viewport
oversampling factor, `int glyphs`{.docutils .literal} - number of
rendered glyphs, `int textures`{.docutils .literal} - number of used
textures, `int textures_size`{.docutils .literal} - size of texture data
in bytes.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]
**font_get_size_cache_list**(font_rid: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_font_get_size_cache_list\>\`

Returns list of the font sizes in the cache. Each size is
:ref:\`Vector2i\<class_Vector2i\>\` with font size and outline size.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_spacing**(font_rid:
:ref:\`RID\<class_RID\>\`, spacing:
:ref:\`SpacingType\<enum_TextServer_SpacingType\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_spacing\>\`

Returns the spacing for `spacing`{.docutils .literal} in pixels (not
relative to the font size).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_stretch**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_stretch\>\`

Returns font stretch amount, compared to a normal width. A percentage
value between `50%`{.docutils .literal} and `200%`{.docutils .literal}.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`FontStyle\<enum_TextServer_FontStyle\>\`\]
**font_get_style**(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_style\>\`

Returns font style flags.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **font_get_style_name**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_style_name\>\`

Returns font style name.

------------------------------------------------------------------------

:ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`
**font_get_subpixel_positioning**(font_rid: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_font_get_subpixel_positioning\>\`

Returns font subpixel glyph positioning mode.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **font_get_supported_chars**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_supported_chars\>\`

Returns a string containing all the characters available in the font.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**font_get_supported_glyphs**(font_rid: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_font_get_supported_glyphs\>\`

Returns an array containing all glyph indices in the font.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_texture_count**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`)
\|const\| :ref:\`🔗\<class_TextServer_method_font_get_texture_count\>\`

Returns number of textures used by font cache entry.

------------------------------------------------------------------------

:ref:\`Image\<class_Image\>\` **font_get_texture_image**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
texture_index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_texture_image\>\`

Returns font cache texture image data.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**font_get_texture_offsets**(font_rid: :ref:\`RID\<class_RID\>\`, size:
:ref:\`Vector2i\<class_Vector2i\>\`, texture_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_texture_offsets\>\`

Returns array containing glyph packing data.

------------------------------------------------------------------------

:ref:\`Transform2D\<class_Transform2D\>\`
**font_get_transform**(font_rid: :ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_transform\>\`

Returns 2D transform applied to the font outlines.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **font_get_underline_position**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_underline_position\>\`

Returns pixel offset of the underline below the baseline.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **font_get_underline_thickness**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_underline_thickness\>\`

Returns thickness of the underline in pixels.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**font_get_variation_coordinates**(font_rid: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_font_get_variation_coordinates\>\`

Returns variation coordinates for the specified font cache entry. See
:ref:\`font_supported_variation_list()\<class_TextServer_method_font_supported_variation_list\>\`
for more info.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_get_weight**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_get_weight\>\`

Returns weight (boldness) of the font. A value in the
[`100...999`{.docutils .literal}](.pre) range, normal font weight is
`400`{.docutils .literal}, bold font weight is `700`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **font_has_char**(font_rid:
:ref:\`RID\<class_RID\>\`, char: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_has_char\>\`

Returns `true`{.docutils .literal} if a Unicode `char`{.docutils
.literal} is available in the font.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **font_is_allow_system_fallback**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_is_allow_system_fallback\>\`

Returns `true`{.docutils .literal} if system fonts can be automatically
used as fallbacks.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **font_is_force_autohinter**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_is_force_autohinter\>\`

Returns `true`{.docutils .literal} if auto-hinting is supported and
preferred over font built-in hinting. Used by dynamic fonts only.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **font_is_language_supported**(font_rid:
:ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_font_is_language_supported\>\`

Returns `true`{.docutils .literal} if the font supports the given
language (as a [ISO
639](https://en.wikipedia.org/wiki/ISO_639-1){.reference .external}
code).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **font_is_modulate_color_glyphs**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_is_modulate_color_glyphs\>\`

Returns `true`{.docutils .literal} if color modulation is applied when
drawing the font\'s colored glyphs.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**font_is_multichannel_signed_distance_field**(font_rid:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_font_is_multichannel_signed_distance_field\>\`

Returns `true`{.docutils .literal} if glyphs of all sizes are rendered
using single multichannel signed distance field generated from the
dynamic font vector data.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **font_is_script_supported**(font_rid:
:ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_font_is_script_supported\>\`

Returns `true`{.docutils .literal} if the font supports the given script
(as a [ISO 15924](https://en.wikipedia.org/wiki/ISO_15924){.reference
.external} code).

------------------------------------------------------------------------

\|void\| **font_remove_glyph**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_remove_glyph\>\`

Removes specified rendered glyph information from the cache entry.

**Note:** This function will not remove textures associated with the
glyphs, use
:ref:\`font_remove_texture()\<class_TextServer_method_font_remove_texture\>\`
to remove them manually.

------------------------------------------------------------------------

\|void\| **font_remove_kerning**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`int\<class_int\>\`, glyph_pair:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_TextServer_method_font_remove_kerning\>\`

Removes kerning override for the pair of glyphs.

------------------------------------------------------------------------

\|void\| **font_remove_language_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextServer_method_font_remove_language_support_override\>\`

Remove language support override.

------------------------------------------------------------------------

\|void\| **font_remove_script_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextServer_method_font_remove_script_support_override\>\`

Removes script support override.

------------------------------------------------------------------------

\|void\| **font_remove_size_cache**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_TextServer_method_font_remove_size_cache\>\`

Removes specified font size from the cache entry.

------------------------------------------------------------------------

\|void\| **font_remove_texture**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_remove_texture\>\`

Removes specified texture from the cache entry.

**Note:** This function will not remove glyphs associated with the
texture, remove them manually, using
:ref:\`font_remove_glyph()\<class_TextServer_method_font_remove_glyph\>\`.

------------------------------------------------------------------------

\|void\| **font_render_glyph**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_render_glyph\>\`

Renders specified glyph to the font cache texture.

------------------------------------------------------------------------

\|void\| **font_render_range**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, start:
:ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_render_range\>\`

Renders the range of characters to the font cache texture.

------------------------------------------------------------------------

\|void\| **font_set_allow_system_fallback**(font_rid:
:ref:\`RID\<class_RID\>\`, allow_system_fallback:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_allow_system_fallback\>\`

If set to `true`{.docutils .literal}, system fonts can be automatically
used as fallbacks.

------------------------------------------------------------------------

\|void\| **font_set_antialiasing**(font_rid: :ref:\`RID\<class_RID\>\`,
antialiasing:
:ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_antialiasing\>\`

Sets font anti-aliasing mode.

------------------------------------------------------------------------

\|void\| **font_set_ascent**(font_rid: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`, ascent: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_ascent\>\`

Sets the font ascent (number of pixels above the baseline).

------------------------------------------------------------------------

\|void\| **font_set_baseline_offset**(font_rid:
:ref:\`RID\<class_RID\>\`, baseline_offset:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_baseline_offset\>\`

Sets extra baseline offset (as a fraction of font height).

------------------------------------------------------------------------

\|void\| **font_set_data**(font_rid: :ref:\`RID\<class_RID\>\`, data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_data\>\`

Sets font source data, e.g contents of the dynamic font source file.

------------------------------------------------------------------------

\|void\| **font_set_descent**(font_rid: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`, descent: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_descent\>\`

Sets the font descent (number of pixels below the baseline).

------------------------------------------------------------------------

\|void\| **font_set_disable_embedded_bitmaps**(font_rid:
:ref:\`RID\<class_RID\>\`, disable_embedded_bitmaps:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_disable_embedded_bitmaps\>\`

If set to `true`{.docutils .literal}, embedded font bitmap loading is
disabled (bitmap-only and color fonts ignore this property).

------------------------------------------------------------------------

\|void\| **font_set_embolden**(font_rid: :ref:\`RID\<class_RID\>\`,
strength: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_embolden\>\`

Sets font embolden strength. If `strength`{.docutils .literal} is not
equal to zero, emboldens the font outlines. Negative values reduce the
outline thickness.

------------------------------------------------------------------------

\|void\| **font_set_face_index**(font_rid: :ref:\`RID\<class_RID\>\`,
face_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_face_index\>\`

Sets an active face index in the TrueType / OpenType collection.

------------------------------------------------------------------------

\|void\| **font_set_fixed_size**(font_rid: :ref:\`RID\<class_RID\>\`,
fixed_size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_fixed_size\>\`

Sets bitmap font fixed size. If set to value greater than zero, same
cache entry will be used for all font sizes.

------------------------------------------------------------------------

\|void\| **font_set_fixed_size_scale_mode**(font_rid:
:ref:\`RID\<class_RID\>\`, fixed_size_scale_mode:
:ref:\`FixedSizeScaleMode\<enum_TextServer_FixedSizeScaleMode\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_fixed_size_scale_mode\>\`

Sets bitmap font scaling mode. This property is used only if
`fixed_size`{.docutils .literal} is greater than zero.

------------------------------------------------------------------------

\|void\| **font_set_force_autohinter**(font_rid:
:ref:\`RID\<class_RID\>\`, force_autohinter:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_force_autohinter\>\`

If set to `true`{.docutils .literal} auto-hinting is preferred over font
built-in hinting.

------------------------------------------------------------------------

\|void\| **font_set_generate_mipmaps**(font_rid:
:ref:\`RID\<class_RID\>\`, generate_mipmaps:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_generate_mipmaps\>\`

If set to `true`{.docutils .literal} font texture mipmap generation is
enabled.

------------------------------------------------------------------------

\|void\| **font_set_global_oversampling**(oversampling:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_global_oversampling\>\`

**Deprecated:** Use :ref:\`Viewport\<class_Viewport\>\` oversampling, or
the `oversampling`{.docutils .literal} argument of the
`draw_*`{.docutils .literal} methods instead.

This method does nothing.

------------------------------------------------------------------------

\|void\| **font_set_glyph_advance**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`int\<class_int\>\`, glyph: :ref:\`int\<class_int\>\`,
advance: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_glyph_advance\>\`

Sets glyph advance (offset of the next glyph).

**Note:** Advance for glyphs outlines is the same as the base glyph
advance and is not saved.

------------------------------------------------------------------------

\|void\| **font_set_glyph_offset**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph:
:ref:\`int\<class_int\>\`, offset: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_glyph_offset\>\`

Sets glyph offset from the baseline.

------------------------------------------------------------------------

\|void\| **font_set_glyph_size**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph:
:ref:\`int\<class_int\>\`, gl_size: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_glyph_size\>\`

Sets size of the glyph.

------------------------------------------------------------------------

\|void\| **font_set_glyph_texture_idx**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`, texture_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_glyph_texture_idx\>\`

Sets index of the cache texture containing the glyph.

------------------------------------------------------------------------

\|void\| **font_set_glyph_uv_rect**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph:
:ref:\`int\<class_int\>\`, uv_rect: :ref:\`Rect2\<class_Rect2\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_glyph_uv_rect\>\`

Sets rectangle in the cache texture containing the glyph.

------------------------------------------------------------------------

\|void\| **font_set_hinting**(font_rid: :ref:\`RID\<class_RID\>\`,
hinting: :ref:\`Hinting\<enum_TextServer_Hinting\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_hinting\>\`

Sets font hinting mode. Used by dynamic fonts only.

------------------------------------------------------------------------

\|void\| **font_set_keep_rounding_remainders**(font_rid:
:ref:\`RID\<class_RID\>\`, keep_rounding_remainders:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_keep_rounding_remainders\>\`

Sets glyph position rounding behavior. If set to `true`{.docutils
.literal}, when aligning glyphs to the pixel boundaries rounding
remainders are accumulated to ensure more uniform glyph distribution.
This setting has no effect if subpixel positioning is enabled.

------------------------------------------------------------------------

\|void\| **font_set_kerning**(font_rid: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`, glyph_pair:
:ref:\`Vector2i\<class_Vector2i\>\`, kerning:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_kerning\>\`

Sets kerning for the pair of glyphs.

------------------------------------------------------------------------

\|void\| **font_set_language_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`,
supported: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_language_support_override\>\`

Adds override for
:ref:\`font_is_language_supported()\<class_TextServer_method_font_is_language_supported\>\`.

------------------------------------------------------------------------

\|void\| **font_set_modulate_color_glyphs**(font_rid:
:ref:\`RID\<class_RID\>\`, force_autohinter:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_modulate_color_glyphs\>\`

If set to `true`{.docutils .literal}, color modulation is applied when
drawing colored glyphs, otherwise it\'s applied to the monochrome glyphs
only.

------------------------------------------------------------------------

\|void\| **font_set_msdf_pixel_range**(font_rid:
:ref:\`RID\<class_RID\>\`, msdf_pixel_range: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_msdf_pixel_range\>\`

Sets the width of the range around the shape between the minimum and
maximum representable signed distance.

------------------------------------------------------------------------

\|void\| **font_set_msdf_size**(font_rid: :ref:\`RID\<class_RID\>\`,
msdf_size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_msdf_size\>\`

Sets source font size used to generate MSDF textures.

------------------------------------------------------------------------

\|void\| **font_set_multichannel_signed_distance_field**(font_rid:
:ref:\`RID\<class_RID\>\`, msdf: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_multichannel_signed_distance_field\>\`

If set to `true`{.docutils .literal}, glyphs of all sizes are rendered
using single multichannel signed distance field generated from the
dynamic font vector data. MSDF rendering allows displaying the font at
any scaling factor without blurriness, and without incurring a CPU cost
when the font size changes (since the font no longer needs to be
rasterized on the CPU). As a downside, font hinting is not available
with MSDF. The lack of font hinting may result in less crisp and less
readable fonts at small sizes.

**Note:** MSDF font rendering does not render glyphs with overlapping
shapes correctly. Overlapping shapes are not valid per the OpenType
standard, but are still commonly found in many font files, especially
those converted by Google Fonts. To avoid issues with overlapping
glyphs, consider downloading the font file directly from the type
foundry instead of relying on Google Fonts.

------------------------------------------------------------------------

\|void\| **font_set_name**(font_rid: :ref:\`RID\<class_RID\>\`, name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_name\>\`

Sets the font family name.

------------------------------------------------------------------------

\|void\| **font_set_opentype_feature_overrides**(font_rid:
:ref:\`RID\<class_RID\>\`, overrides:
:ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_opentype_feature_overrides\>\`

Sets font OpenType feature set override.

------------------------------------------------------------------------

\|void\| **font_set_oversampling**(font_rid: :ref:\`RID\<class_RID\>\`,
oversampling: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_oversampling\>\`

If set to a positive value, overrides the oversampling factor of the
viewport this font is used in. See
:ref:\`Viewport.oversampling\<class_Viewport_property_oversampling\>\`.
This value doesn\'t override the `oversampling`{.docutils .literal}
parameter of `draw_*`{.docutils .literal} methods. Used by dynamic fonts
only.

------------------------------------------------------------------------

\|void\| **font_set_scale**(font_rid: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`, scale: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_scale\>\`

Sets scaling factor of the color bitmap font.

------------------------------------------------------------------------

\|void\| **font_set_script_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`,
supported: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_script_support_override\>\`

Adds override for
:ref:\`font_is_script_supported()\<class_TextServer_method_font_is_script_supported\>\`.

------------------------------------------------------------------------

\|void\| **font_set_spacing**(font_rid: :ref:\`RID\<class_RID\>\`,
spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_spacing\>\`

Sets the spacing for `spacing`{.docutils .literal} to `value`{.docutils
.literal} in pixels (not relative to the font size).

------------------------------------------------------------------------

\|void\| **font_set_stretch**(font_rid: :ref:\`RID\<class_RID\>\`,
weight: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_stretch\>\`

Sets font stretch amount, compared to a normal width. A percentage value
between `50%`{.docutils .literal} and `200%`{.docutils .literal}.

**Note:** This value is used for font matching only and will not affect
font rendering. Use
:ref:\`font_set_face_index()\<class_TextServer_method_font_set_face_index\>\`,
:ref:\`font_set_variation_coordinates()\<class_TextServer_method_font_set_variation_coordinates\>\`,
or
:ref:\`font_set_transform()\<class_TextServer_method_font_set_transform\>\`
instead.

------------------------------------------------------------------------

\|void\| **font_set_style**(font_rid: :ref:\`RID\<class_RID\>\`, style:
\|bitfield\|\[:ref:\`FontStyle\<enum_TextServer_FontStyle\>\`\])
:ref:\`🔗\<class_TextServer_method_font_set_style\>\`

Sets the font style flags.

**Note:** This value is used for font matching only and will not affect
font rendering. Use
:ref:\`font_set_face_index()\<class_TextServer_method_font_set_face_index\>\`,
:ref:\`font_set_variation_coordinates()\<class_TextServer_method_font_set_variation_coordinates\>\`,
:ref:\`font_set_embolden()\<class_TextServer_method_font_set_embolden\>\`,
or
:ref:\`font_set_transform()\<class_TextServer_method_font_set_transform\>\`
instead.

------------------------------------------------------------------------

\|void\| **font_set_style_name**(font_rid: :ref:\`RID\<class_RID\>\`,
name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_style_name\>\`

Sets the font style name.

------------------------------------------------------------------------

\|void\| **font_set_subpixel_positioning**(font_rid:
:ref:\`RID\<class_RID\>\`, subpixel_positioning:
:ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_subpixel_positioning\>\`

Sets font subpixel glyph positioning mode.

------------------------------------------------------------------------

\|void\| **font_set_texture_image**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index:
:ref:\`int\<class_int\>\`, image: :ref:\`Image\<class_Image\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_texture_image\>\`

Sets font cache texture image data.

------------------------------------------------------------------------

\|void\| **font_set_texture_offsets**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
texture_index: :ref:\`int\<class_int\>\`, offset:
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_texture_offsets\>\`

Sets array containing glyph packing data.

------------------------------------------------------------------------

\|void\| **font_set_transform**(font_rid: :ref:\`RID\<class_RID\>\`,
transform: :ref:\`Transform2D\<class_Transform2D\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_transform\>\`

Sets 2D transform, applied to the font outlines, can be used for
slanting, flipping, and rotating glyphs.

For example, to simulate italic typeface by slanting, apply the
following transform
`Transform2D(1.0, slant, 0.0, 1.0, 0.0, 0.0)`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **font_set_underline_position**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`,
underline_position: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_underline_position\>\`

Sets pixel offset of the underline below the baseline.

------------------------------------------------------------------------

\|void\| **font_set_underline_thickness**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`,
underline_thickness: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_underline_thickness\>\`

Sets thickness of the underline in pixels.

------------------------------------------------------------------------

\|void\| **font_set_variation_coordinates**(font_rid:
:ref:\`RID\<class_RID\>\`, variation_coordinates:
:ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_variation_coordinates\>\`

Sets variation coordinates for the specified font cache entry. See
:ref:\`font_supported_variation_list()\<class_TextServer_method_font_supported_variation_list\>\`
for more info.

------------------------------------------------------------------------

\|void\| **font_set_weight**(font_rid: :ref:\`RID\<class_RID\>\`,
weight: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_font_set_weight\>\`

Sets weight (boldness) of the font. A value in the
[`100...999`{.docutils .literal}](.pre) range, normal font weight is
`400`{.docutils .literal}, bold font weight is `700`{.docutils
.literal}.

**Note:** This value is used for font matching only and will not affect
font rendering. Use
:ref:\`font_set_face_index()\<class_TextServer_method_font_set_face_index\>\`,
:ref:\`font_set_variation_coordinates()\<class_TextServer_method_font_set_variation_coordinates\>\`,
or
:ref:\`font_set_embolden()\<class_TextServer_method_font_set_embolden\>\`
instead.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**font_supported_feature_list**(font_rid: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_font_supported_feature_list\>\`

Returns the dictionary of the supported OpenType features.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**font_supported_variation_list**(font_rid: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_font_supported_variation_list\>\`

Returns the dictionary of the supported OpenType variation coordinates.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **format_number**(number:
:ref:\`String\<class_String\>\`, language:
:ref:\`String\<class_String\>\` = \"\") \|const\|
:ref:\`🔗\<class_TextServer_method_format_number\>\`

**Deprecated:** Use
:ref:\`TranslationServer.format_number()\<class_TranslationServer_method_format_number\>\`
instead.

Converts a number from Western Arabic (0..9) to the numeral system used
in the given `language`{.docutils .literal}.

If `language`{.docutils .literal} is an empty string, the active locale
will be used.

------------------------------------------------------------------------

\|void\| **free_rid**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_TextServer_method_free_rid\>\`

Frees an object created by this **TextServer**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_features**() \|const\|
:ref:\`🔗\<class_TextServer_method_get_features\>\`

Returns text server features, see
:ref:\`Feature\<enum_TextServer_Feature\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_hex_code_box_size**(size:
:ref:\`int\<class_int\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_get_hex_code_box_size\>\`

Returns size of the replacement character (box with character
hexadecimal code that is drawn in place of invalid characters).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_name**() \|const\|
:ref:\`🔗\<class_TextServer_method_get_name\>\`

Returns the name of the server interface.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **get_support_data**()
\|const\| :ref:\`🔗\<class_TextServer_method_get_support_data\>\`

Returns default TextServer database (e.g. ICU break iterators and
dictionaries).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_support_data_filename**()
\|const\|
:ref:\`🔗\<class_TextServer_method_get_support_data_filename\>\`

Returns default TextServer database (e.g. ICU break iterators and
dictionaries) filename.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_support_data_info**() \|const\|
:ref:\`🔗\<class_TextServer_method_get_support_data_info\>\`

Returns TextServer database (e.g. ICU break iterators and dictionaries)
description.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_TextServer_method_has\>\`

Returns `true`{.docutils .literal} if `rid`{.docutils .literal} is valid
resource owned by this text server.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_feature**(feature:
:ref:\`Feature\<enum_TextServer_Feature\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_has_feature\>\`

Returns `true`{.docutils .literal} if the server supports a feature.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **is_confusable**(string:
:ref:\`String\<class_String\>\`, dict:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_is_confusable\>\`

Returns index of the first string in `dict`{.docutils .literal} which is
visually confusable with the `string`{.docutils .literal}, or
[`-1`{.docutils .literal}](.pre) if none is found.

**Note:** This method doesn\'t detect invisible characters, for spoof
detection use it in combination with
:ref:\`spoof_check()\<class_TextServer_method_spoof_check\>\`.

**Note:** Always returns [`-1`{.docutils .literal}](.pre) if the server
does not support the
:ref:\`FEATURE_UNICODE_SECURITY\<class_TextServer_constant_FEATURE_UNICODE_SECURITY\>\`
feature.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_locale_right_to_left**(locale:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_is_locale_right_to_left\>\`

Returns `true`{.docutils .literal} if locale is right-to-left.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_locale_using_support_data**(locale:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_is_locale_using_support_data\>\`

Returns `true`{.docutils .literal} if the locale requires text server
support data for line/word breaking.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_valid_identifier**(string:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_is_valid_identifier\>\`

Returns `true`{.docutils .literal} if `string`{.docutils .literal} is a
valid identifier.

If the text server supports the
:ref:\`FEATURE_UNICODE_IDENTIFIERS\<class_TextServer_constant_FEATURE_UNICODE_IDENTIFIERS\>\`
feature, a valid identifier must:

- Conform to normalization form C.
- Begin with a Unicode character of class XID_Start or `"_"`{.docutils
  .literal}.
- May contain Unicode characters of class XID_Continue in the other
  positions.
- Use UAX #31 recommended scripts only (mixed scripts are allowed).

If the
:ref:\`FEATURE_UNICODE_IDENTIFIERS\<class_TextServer_constant_FEATURE_UNICODE_IDENTIFIERS\>\`
feature is not supported, a valid identifier must:

- Begin with a Unicode character of class XID_Start or `"_"`{.docutils
  .literal}.
- May contain Unicode characters of class XID_Continue in the other
  positions.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_valid_letter**(unicode:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_is_valid_letter\>\`

Returns `true`{.docutils .literal} if the given code point is a valid
letter, i.e. it belongs to the Unicode category \"L\".

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **load_support_data**(filename:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextServer_method_load_support_data\>\`

Loads optional TextServer database (e.g. ICU break iterators and
dictionaries).

**Note:** This function should be called before any other TextServer
functions used, otherwise it won\'t have any effect.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **name_to_tag**(name:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_name_to_tag\>\`

Converts the given readable name of a feature, variation, script, or
language to an OpenType tag.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **parse_number**(number:
:ref:\`String\<class_String\>\`, language:
:ref:\`String\<class_String\>\` = \"\") \|const\|
:ref:\`🔗\<class_TextServer_method_parse_number\>\`

**Deprecated:** Use
:ref:\`TranslationServer.parse_number()\<class_TranslationServer_method_parse_number\>\`
instead.

Converts `number`{.docutils .literal} from the numeral system used in
the given `language`{.docutils .literal} to Western Arabic (0..9).

If `language`{.docutils .literal} is an empty string, the active locale
will be used.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector3i\<class_Vector3i\>\`\]
**parse_structured_text**(parser_type:
:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`,
args: :ref:\`Array\<class_Array\>\`, text:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_parse_structured_text\>\`

Default implementation of the BiDi algorithm override function.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **percent_sign**(language:
:ref:\`String\<class_String\>\` = \"\") \|const\|
:ref:\`🔗\<class_TextServer_method_percent_sign\>\`

**Deprecated:** Use
:ref:\`TranslationServer.get_percent_sign()\<class_TranslationServer_method_get_percent_sign\>\`
instead.

Returns the percent sign used in the given `language`{.docutils
.literal}.

If `language`{.docutils .literal} is an empty string, the active locale
will be used.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **save_support_data**(filename:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_save_support_data\>\`

Saves optional TextServer database (e.g. ICU break iterators and
dictionaries) to the file.

**Note:** This function is used by during project export, to include
TextServer database.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_get_run_count**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_run_count\>\`

Returns the number of uniform text runs in the buffer.

------------------------------------------------------------------------

:ref:\`Direction\<enum_TextServer_Direction\>\`
**shaped_get_run_direction**(shaped: :ref:\`RID\<class_RID\>\`, index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_run_direction\>\`

Returns the direction of the `index`{.docutils .literal} text run (in
visual order).

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **shaped_get_run_font_rid**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_run_font_rid\>\`

Returns the font RID of the `index`{.docutils .literal} text run (in
visual order).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_get_run_font_size**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_run_font_size\>\`

Returns the font size of the `index`{.docutils .literal} text run (in
visual order).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **shaped_get_run_language**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_run_language\>\`

Returns the language of the `index`{.docutils .literal} text run (in
visual order).

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **shaped_get_run_object**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_run_object\>\`

Returns the embedded object of the `index`{.docutils .literal} text run
(in visual order).

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **shaped_get_run_range**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_run_range\>\`

Returns the source text range of the `index`{.docutils .literal} text
run (in visual order).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **shaped_get_run_text**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_run_text\>\`

Returns the source text of the `index`{.docutils .literal} text run (in
visual order).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_get_span_count**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_span_count\>\`

Returns number of text spans added using
:ref:\`shaped_text_add_string()\<class_TextServer_method_shaped_text_add_string\>\`
or
:ref:\`shaped_text_add_object()\<class_TextServer_method_shaped_text_add_object\>\`.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\`
**shaped_get_span_embedded_object**(shaped: :ref:\`RID\<class_RID\>\`,
index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_span_embedded_object\>\`

Returns text embedded object key.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **shaped_get_span_meta**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_span_meta\>\`

Returns text span metadata.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **shaped_get_span_object**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_span_object\>\`

Returns the text span embedded object key.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **shaped_get_span_text**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_span_text\>\`

Returns the text span source text.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **shaped_get_text**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_get_text\>\`

Returns the text buffer source text, including object replacement
characters.

------------------------------------------------------------------------

\|void\| **shaped_set_span_update_font**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`, fonts:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], size:
:ref:\`int\<class_int\>\`, opentype_features:
:ref:\`Dictionary\<class_Dictionary\>\` = {})
:ref:\`🔗\<class_TextServer_method_shaped_set_span_update_font\>\`

Changes text span font, font size, and OpenType features, without
changing the text.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shaped_text_add_object**(shaped:
:ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`, size:
:ref:\`Vector2\<class_Vector2\>\`, inline_align:
:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\` = 5,
length: :ref:\`int\<class_int\>\` = 1, baseline:
:ref:\`float\<class_float\>\` = 0.0)
:ref:\`🔗\<class_TextServer_method_shaped_text_add_object\>\`

Adds inline object to the text buffer, `key`{.docutils .literal} must be
unique. In the text, object is represented as `length`{.docutils
.literal} object replacement characters.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shaped_text_add_string**(shaped:
:ref:\`RID\<class_RID\>\`, text: :ref:\`String\<class_String\>\`, fonts:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], size:
:ref:\`int\<class_int\>\`, opentype_features:
:ref:\`Dictionary\<class_Dictionary\>\` = {}, language:
:ref:\`String\<class_String\>\` = \"\", meta:
:ref:\`Variant\<class_Variant\>\` = null)
:ref:\`🔗\<class_TextServer_method_shaped_text_add_string\>\`

Adds text span and font to draw it to the text buffer.

------------------------------------------------------------------------

\|void\| **shaped_text_clear**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_TextServer_method_shaped_text_clear\>\`

Clears text buffer (removes text and inline objects).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_closest_character_pos**(shaped:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_closest_character_pos\>\`

Returns composite character position closest to the `pos`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **shaped_text_draw**(shaped: :ref:\`RID\<class_RID\>\`, canvas:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`,
clip_l: :ref:\`float\<class_float\>\` = -1, clip_r:
:ref:\`float\<class_float\>\` = -1, color: :ref:\`Color\<class_Color\>\`
= Color(1, 1, 1, 1), oversampling: :ref:\`float\<class_float\>\` = 0.0)
\|const\| :ref:\`🔗\<class_TextServer_method_shaped_text_draw\>\`

Draw shaped text into a canvas item at a given position, with
`color`{.docutils .literal}. `pos`{.docutils .literal} specifies the
leftmost point of the baseline (for horizontal layout) or topmost point
of the baseline (for vertical layout). If `oversampling`{.docutils
.literal} is greater than zero, it is used as font oversampling factor,
otherwise viewport oversampling settings are used.

`clip_l`{.docutils .literal} and `clip_r`{.docutils .literal} are
offsets relative to `pos`{.docutils .literal}, going to the right in
horizontal layout and downward in vertical layout. If `clip_l`{.docutils
.literal} is not negative, glyphs starting before the offset are
clipped. If `clip_r`{.docutils .literal} is not negative, glyphs ending
after the offset are clipped.

------------------------------------------------------------------------

\|void\| **shaped_text_draw_outline**(shaped: :ref:\`RID\<class_RID\>\`,
canvas: :ref:\`RID\<class_RID\>\`, pos:
:ref:\`Vector2\<class_Vector2\>\`, clip_l: :ref:\`float\<class_float\>\`
= -1, clip_r: :ref:\`float\<class_float\>\` = -1, outline_size:
:ref:\`int\<class_int\>\` = 1, color: :ref:\`Color\<class_Color\>\` =
Color(1, 1, 1, 1), oversampling: :ref:\`float\<class_float\>\` = 0.0)
\|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_draw_outline\>\`

Draw the outline of the shaped text into a canvas item at a given
position, with `color`{.docutils .literal}. `pos`{.docutils .literal}
specifies the leftmost point of the baseline (for horizontal layout) or
topmost point of the baseline (for vertical layout). If
`oversampling`{.docutils .literal} is greater than zero, it is used as
font oversampling factor, otherwise viewport oversampling settings are
used.

`clip_l`{.docutils .literal} and `clip_r`{.docutils .literal} are
offsets relative to `pos`{.docutils .literal}, going to the right in
horizontal layout and downward in vertical layout. If `clip_l`{.docutils
.literal} is not negative, glyphs starting before the offset are
clipped. If `clip_r`{.docutils .literal} is not negative, glyphs ending
after the offset are clipped.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **shaped_text_duplicate**(rid:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_TextServer_method_shaped_text_duplicate\>\`

Duplicates shaped text buffer.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **shaped_text_fit_to_width**(shaped:
:ref:\`RID\<class_RID\>\`, width: :ref:\`float\<class_float\>\`,
justification_flags:
\|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\]
= 3) :ref:\`🔗\<class_TextServer_method_shaped_text_fit_to_width\>\`

Adjusts text width to fit to specified width, returns new text width.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **shaped_text_get_ascent**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_ascent\>\`

Returns the text ascent (number of pixels above the baseline for
horizontal layout or to the left of baseline for vertical).

**Note:** Overall ascent can be higher than font ascent, if some glyphs
are displaced from the baseline.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**shaped_text_get_carets**(shaped: :ref:\`RID\<class_RID\>\`, position:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_carets\>\`

Returns shapes of the carets corresponding to the character offset
`position`{.docutils .literal} in the text. Returned caret shape is 1
pixel wide rectangle.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**shaped_text_get_character_breaks**(shaped: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_character_breaks\>\`

Returns array of the composite character boundaries.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_get_custom_ellipsis**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_custom_ellipsis\>\`

Returns ellipsis character used for text clipping.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**shaped_text_get_custom_punctuation**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_custom_punctuation\>\`

Returns custom punctuation character list, used for word breaking. If
set to empty string, server defaults are used.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **shaped_text_get_descent**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_descent\>\`

Returns the text descent (number of pixels below the baseline for
horizontal layout or to the right of baseline for vertical).

**Note:** Overall descent can be higher than font descent, if some
glyphs are displaced from the baseline.

------------------------------------------------------------------------

:ref:\`Direction\<enum_TextServer_Direction\>\`
**shaped_text_get_direction**(shaped: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_direction\>\`

Returns direction of the text.

------------------------------------------------------------------------

:ref:\`Direction\<enum_TextServer_Direction\>\`
**shaped_text_get_dominant_direction_in_range**(shaped:
:ref:\`RID\<class_RID\>\`, start: :ref:\`int\<class_int\>\`, end:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_dominant_direction_in_range\>\`

Returns dominant direction of in the range of text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**shaped_text_get_ellipsis_glyph_count**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_ellipsis_glyph_count\>\`

Returns number of glyphs in the ellipsis.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**shaped_text_get_ellipsis_glyphs**(shaped: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_ellipsis_glyphs\>\`

Returns array of the glyphs in the ellipsis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_get_ellipsis_pos**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_ellipsis_pos\>\`

Returns position of the ellipsis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_get_glyph_count**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_glyph_count\>\`

Returns number of glyphs in the buffer.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**shaped_text_get_glyphs**(shaped: :ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_glyphs\>\`

Returns an array of glyphs in the visual order.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**shaped_text_get_grapheme_bounds**(shaped: :ref:\`RID\<class_RID\>\`,
pos: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_grapheme_bounds\>\`

Returns composite character\'s bounds as offsets from the start of the
line.

------------------------------------------------------------------------

:ref:\`Direction\<enum_TextServer_Direction\>\`
**shaped_text_get_inferred_direction**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_inferred_direction\>\`

Returns direction of the text, inferred by the BiDi algorithm.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**shaped_text_get_line_breaks**(shaped: :ref:\`RID\<class_RID\>\`,
width: :ref:\`float\<class_float\>\`, start: :ref:\`int\<class_int\>\` =
0, break_flags:
\|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\]
= 3) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_line_breaks\>\`

Breaks text to the lines and returns character ranges for each line.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**shaped_text_get_line_breaks_adv**(shaped: :ref:\`RID\<class_RID\>\`,
width: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`, start:
:ref:\`int\<class_int\>\` = 0, once: :ref:\`bool\<class_bool\>\` = true,
break_flags:
\|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\]
= 3) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_line_breaks_adv\>\`

Breaks text to the lines and columns. Returns character ranges for each
segment.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_get_object_glyph**(shaped:
:ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_object_glyph\>\`

Returns the glyph index of the inline object.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\`
**shaped_text_get_object_range**(shaped: :ref:\`RID\<class_RID\>\`, key:
:ref:\`Variant\<class_Variant\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_object_range\>\`

Returns the character range of the inline object.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **shaped_text_get_object_rect**(shaped:
:ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_object_rect\>\`

Returns bounding rectangle of the inline object.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **shaped_text_get_objects**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_objects\>\`

Returns array of inline objects.

------------------------------------------------------------------------

:ref:\`Orientation\<enum_TextServer_Orientation\>\`
**shaped_text_get_orientation**(shaped: :ref:\`RID\<class_RID\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_orientation\>\`

Returns text orientation.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **shaped_text_get_parent**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_parent\>\`

Returns the parent buffer from which the substring originates.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shaped_text_get_preserve_control**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_preserve_control\>\`

Returns `true`{.docutils .literal} if text buffer is configured to
display control characters.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shaped_text_get_preserve_invalid**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_preserve_invalid\>\`

Returns `true`{.docutils .literal} if text buffer is configured to
display hexadecimal codes in place of invalid characters.

**Note:** If set to `false`{.docutils .literal}, nothing is displayed in
place of invalid characters.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **shaped_text_get_range**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_range\>\`

Returns substring buffer character range in the parent buffer.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**shaped_text_get_selection**(shaped: :ref:\`RID\<class_RID\>\`, start:
:ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_selection\>\`

Returns selection rectangles for the specified character range.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **shaped_text_get_size**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_size\>\`

Returns size of the text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_get_spacing**(shaped:
:ref:\`RID\<class_RID\>\`, spacing:
:ref:\`SpacingType\<enum_TextServer_SpacingType\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_spacing\>\`

Returns extra spacing added between glyphs or lines in pixels.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_get_trim_pos**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_trim_pos\>\`

Returns the position of the overrun trim.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**shaped_text_get_underline_position**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_underline_position\>\`

Returns pixel offset of the underline below the baseline.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**shaped_text_get_underline_thickness**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_underline_thickness\>\`

Returns thickness of the underline.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **shaped_text_get_width**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_width\>\`

Returns width (for horizontal layout) or height (for vertical) of the
text.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**shaped_text_get_word_breaks**(shaped: :ref:\`RID\<class_RID\>\`,
grapheme_flags:
\|bitfield\|\[:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`\] =
264, skip_grapheme_flags:
\|bitfield\|\[:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`\] =
4) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_get_word_breaks\>\`

Breaks text into words and returns array of character ranges. Use
`grapheme_flags`{.docutils .literal} to set what characters are used for
breaking.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shaped_text_has_object**(shaped:
:ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`)
\|const\| :ref:\`🔗\<class_TextServer_method_shaped_text_has_object\>\`

Returns `true`{.docutils .literal} if an object with `key`{.docutils
.literal} is embedded in this shaped text buffer.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shaped_text_has_visible_chars**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_has_visible_chars\>\`

Returns `true`{.docutils .literal} if text buffer contains any visible
characters.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_hit_test_grapheme**(shaped:
:ref:\`RID\<class_RID\>\`, coords: :ref:\`float\<class_float\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_hit_test_grapheme\>\`

Returns grapheme index at the specified pixel offset at the baseline, or
[`-1`{.docutils .literal}](.pre) if none is found.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_hit_test_position**(shaped:
:ref:\`RID\<class_RID\>\`, coords: :ref:\`float\<class_float\>\`)
\|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_hit_test_position\>\`

Returns caret character offset at the specified pixel offset at the
baseline. This function always returns a valid position.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shaped_text_is_ready**(shaped:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_is_ready\>\`

Returns `true`{.docutils .literal} if buffer is successfully shaped.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_next_character_pos**(shaped:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_next_character_pos\>\`

Returns composite character end position closest to the `pos`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_next_grapheme_pos**(shaped:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_next_grapheme_pos\>\`

Returns grapheme end position closest to the `pos`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **shaped_text_overrun_trim_to_width**(shaped:
:ref:\`RID\<class_RID\>\`, width: :ref:\`float\<class_float\>\` = 0,
overrun_trim_flags:
\|bitfield\|\[:ref:\`TextOverrunFlag\<enum_TextServer_TextOverrunFlag\>\`\]
= 0)
:ref:\`🔗\<class_TextServer_method_shaped_text_overrun_trim_to_width\>\`

Trims text if it exceeds the given width.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_prev_character_pos**(shaped:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_prev_character_pos\>\`

Returns composite character start position closest to the
`pos`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shaped_text_prev_grapheme_pos**(shaped:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_prev_grapheme_pos\>\`

Returns grapheme start position closest to the `pos`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shaped_text_resize_object**(shaped:
:ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`, size:
:ref:\`Vector2\<class_Vector2\>\`, inline_align:
:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\` = 5,
baseline: :ref:\`float\<class_float\>\` = 0.0)
:ref:\`🔗\<class_TextServer_method_shaped_text_resize_object\>\`

Sets new size and alignment of embedded object.

------------------------------------------------------------------------

\|void\| **shaped_text_set_bidi_override**(shaped:
:ref:\`RID\<class_RID\>\`, override: :ref:\`Array\<class_Array\>\`)
:ref:\`🔗\<class_TextServer_method_shaped_text_set_bidi_override\>\`

Overrides BiDi for the structured text.

Override ranges should cover full source text without overlaps. BiDi
algorithm will be used on each range separately.

------------------------------------------------------------------------

\|void\| **shaped_text_set_custom_ellipsis**(shaped:
:ref:\`RID\<class_RID\>\`, char: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_shaped_text_set_custom_ellipsis\>\`

Sets ellipsis character used for text clipping.

------------------------------------------------------------------------

\|void\| **shaped_text_set_custom_punctuation**(shaped:
:ref:\`RID\<class_RID\>\`, punct: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextServer_method_shaped_text_set_custom_punctuation\>\`

Sets custom punctuation character list, used for word breaking. If set
to empty string, server defaults are used.

------------------------------------------------------------------------

\|void\| **shaped_text_set_direction**(shaped:
:ref:\`RID\<class_RID\>\`, direction:
:ref:\`Direction\<enum_TextServer_Direction\>\` = 0)
:ref:\`🔗\<class_TextServer_method_shaped_text_set_direction\>\`

Sets desired text direction. If set to
:ref:\`DIRECTION_AUTO\<class_TextServer_constant_DIRECTION_AUTO\>\`,
direction will be detected based on the buffer contents and current
locale.

**Note:** Direction is ignored if server does not support
:ref:\`FEATURE_BIDI_LAYOUT\<class_TextServer_constant_FEATURE_BIDI_LAYOUT\>\`
feature (supported by
:ref:\`TextServerAdvanced\<class_TextServerAdvanced\>\`).

------------------------------------------------------------------------

\|void\| **shaped_text_set_orientation**(shaped:
:ref:\`RID\<class_RID\>\`, orientation:
:ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0)
:ref:\`🔗\<class_TextServer_method_shaped_text_set_orientation\>\`

Sets desired text orientation.

**Note:** Orientation is ignored if server does not support
:ref:\`FEATURE_VERTICAL_LAYOUT\<class_TextServer_constant_FEATURE_VERTICAL_LAYOUT\>\`
feature (supported by
:ref:\`TextServerAdvanced\<class_TextServerAdvanced\>\`).

------------------------------------------------------------------------

\|void\| **shaped_text_set_preserve_control**(shaped:
:ref:\`RID\<class_RID\>\`, enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextServer_method_shaped_text_set_preserve_control\>\`

If set to `true`{.docutils .literal} text buffer will display control
characters.

------------------------------------------------------------------------

\|void\| **shaped_text_set_preserve_invalid**(shaped:
:ref:\`RID\<class_RID\>\`, enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextServer_method_shaped_text_set_preserve_invalid\>\`

If set to `true`{.docutils .literal} text buffer will display invalid
characters as hexadecimal codes, otherwise nothing is displayed.

------------------------------------------------------------------------

\|void\| **shaped_text_set_spacing**(shaped: :ref:\`RID\<class_RID\>\`,
spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextServer_method_shaped_text_set_spacing\>\`

Sets extra spacing added between glyphs or lines in pixels.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shaped_text_shape**(shaped:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_TextServer_method_shaped_text_shape\>\`

Shapes buffer if it\'s not shaped. Returns `true`{.docutils .literal} if
the string is shaped successfully.

**Note:** It is not necessary to call this function manually, buffer
will be shaped automatically as soon as any of its output data is
requested.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**shaped_text_sort_logical**(shaped: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_TextServer_method_shaped_text_sort_logical\>\`

Returns text glyphs in the logical order.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **shaped_text_substr**(shaped:
:ref:\`RID\<class_RID\>\`, start: :ref:\`int\<class_int\>\`, length:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_shaped_text_substr\>\`

Returns text buffer for the substring of the text in the
`shaped`{.docutils .literal} text buffer (including inline objects).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **shaped_text_tab_align**(shaped:
:ref:\`RID\<class_RID\>\`, tab_stops:
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`)
:ref:\`🔗\<class_TextServer_method_shaped_text_tab_align\>\`

Aligns shaped text to the given tab-stops.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **spoof_check**(string:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_spoof_check\>\`

Returns `true`{.docutils .literal} if `string`{.docutils .literal} is
likely to be an attempt at confusing the reader.

**Note:** Always returns `false`{.docutils .literal} if the server does
not support the
:ref:\`FEATURE_UNICODE_SECURITY\<class_TextServer_constant_FEATURE_UNICODE_SECURITY\>\`
feature.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**string_get_character_breaks**(string: :ref:\`String\<class_String\>\`,
language: :ref:\`String\<class_String\>\` = \"\") \|const\|
:ref:\`🔗\<class_TextServer_method_string_get_character_breaks\>\`

Returns array of the composite character boundaries.

``` literal-block

var ts = TextServerManager.get_primary_interface()
print(ts.string_get_character_breaks("Test ❤️‍🔥 Test")) # Prints [1, 2, 3, 4, 5, 9, 10, 11, 12, 13, 14]
```

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**string_get_word_breaks**(string: :ref:\`String\<class_String\>\`,
language: :ref:\`String\<class_String\>\` = \"\", chars_per_line:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextServer_method_string_get_word_breaks\>\`

Returns an array of the word break boundaries. Elements in the returned
array are the offsets of the start and end of words. Therefore the
length of the array is always even.

When `chars_per_line`{.docutils .literal} is greater than zero, line
break boundaries are returned instead.

``` literal-block

var ts = TextServerManager.get_primary_interface()
# Corresponds to the substrings "The", "Godot", "Engine", and "4".
print(ts.string_get_word_breaks("The Godot Engine, 4")) # Prints [0, 3, 4, 9, 10, 16, 18, 19]
# Corresponds to the substrings "The", "Godot", "Engin", and "e, 4".
print(ts.string_get_word_breaks("The Godot Engine, 4", "en", 5)) # Prints [0, 3, 4, 9, 10, 15, 15, 19]
# Corresponds to the substrings "The Godot" and "Engine, 4".
print(ts.string_get_word_breaks("The Godot Engine, 4", "en", 10)) # Prints [0, 9, 10, 19]
```

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **string_to_lower**(string:
:ref:\`String\<class_String\>\`, language:
:ref:\`String\<class_String\>\` = \"\") \|const\|
:ref:\`🔗\<class_TextServer_method_string_to_lower\>\`

Returns the string converted to `lowercase`{.docutils .literal}.

**Note:** Casing is locale dependent and context sensitive if server
support
:ref:\`FEATURE_CONTEXT_SENSITIVE_CASE_CONVERSION\<class_TextServer_constant_FEATURE_CONTEXT_SENSITIVE_CASE_CONVERSION\>\`
feature (supported by
:ref:\`TextServerAdvanced\<class_TextServerAdvanced\>\`).

**Note:** The result may be longer or shorter than the original.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **string_to_title**(string:
:ref:\`String\<class_String\>\`, language:
:ref:\`String\<class_String\>\` = \"\") \|const\|
:ref:\`🔗\<class_TextServer_method_string_to_title\>\`

Returns the string converted to `Title Case`{.docutils .literal}.

**Note:** Casing is locale dependent and context sensitive if server
support
:ref:\`FEATURE_CONTEXT_SENSITIVE_CASE_CONVERSION\<class_TextServer_constant_FEATURE_CONTEXT_SENSITIVE_CASE_CONVERSION\>\`
feature (supported by
:ref:\`TextServerAdvanced\<class_TextServerAdvanced\>\`).

**Note:** The result may be longer or shorter than the original.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **string_to_upper**(string:
:ref:\`String\<class_String\>\`, language:
:ref:\`String\<class_String\>\` = \"\") \|const\|
:ref:\`🔗\<class_TextServer_method_string_to_upper\>\`

Returns the string converted to `UPPERCASE`{.docutils .literal}.

**Note:** Casing is locale dependent and context sensitive if server
support
:ref:\`FEATURE_CONTEXT_SENSITIVE_CASE_CONVERSION\<class_TextServer_constant_FEATURE_CONTEXT_SENSITIVE_CASE_CONVERSION\>\`
feature (supported by
:ref:\`TextServerAdvanced\<class_TextServerAdvanced\>\`).

**Note:** The result may be longer or shorter than the original.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **strip_diacritics**(string:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_strip_diacritics\>\`

Strips diacritics from the string.

**Note:** The result may be longer or shorter than the original.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **tag_to_name**(tag:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextServer_method_tag_to_name\>\`

Converts the given OpenType tag to the readable name of a feature,
variation, script, or language.
:::
:::::::
::::::::

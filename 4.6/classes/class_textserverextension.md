:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#textserverextension .section}
[]{#class-textserverextension}

# TextServerExtension

**Inherits:** :ref:\`TextServer\<class_TextServer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`TextServerAdvanced\<class_TextServerAdvanced\>\`,
:ref:\`TextServerDummy\<class_TextServerDummy\>\`,
:ref:\`TextServerFallback\<class_TextServerFallback\>\`

Base class for custom :ref:\`TextServer\<class_TextServer\>\`
implementations (plugins).

::: {#description .classref-introduction-group .section}
## Description

External :ref:\`TextServer\<class_TextServer\>\` implementations should
inherit from this class.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                   :ref:\`_cleanup\<class_TextServerExtension_private_method__cleanup\>\`() \|virtual\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`_create_font\<class_TextServerExtension_private_method__create_font\>\`() \|virtual\| \|required\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`_create_font_linked_variation\<class_TextServerExtension_private_method__create_font_linked_variation\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`_create_shaped_text\<class_TextServerExtension_private_method__create_shaped_text\>\`(direction: :ref:\`Direction\<enum_TextServer_Direction\>\`, orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_draw_hex_code_box\<class_TextServerExtension_private_method__draw_hex_code_box\>\`(canvas: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`) \|virtual\| \|const\|
  \|void\|                                                                   :ref:\`_font_clear_glyphs\<class_TextServerExtension_private_method__font_clear_glyphs\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_clear_kerning_map\<class_TextServerExtension_private_method__font_clear_kerning_map\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_clear_size_cache\<class_TextServerExtension_private_method__font_clear_size_cache\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_clear_system_fallback_cache\<class_TextServerExtension_private_method__font_clear_system_fallback_cache\>\`() \|virtual\|
  \|void\|                                                                   :ref:\`_font_clear_textures\<class_TextServerExtension_private_method__font_clear_textures\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_draw_glyph\<class_TextServerExtension_private_method__font_draw_glyph\>\`(font_rid: :ref:\`RID\<class_RID\>\`, canvas: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`, oversampling: :ref:\`float\<class_float\>\`) \|virtual\| \|required\| \|const\|
  \|void\|                                                                   :ref:\`_font_draw_glyph_outline\<class_TextServerExtension_private_method__font_draw_glyph_outline\>\`(font_rid: :ref:\`RID\<class_RID\>\`, canvas: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, outline_size: :ref:\`int\<class_int\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`, oversampling: :ref:\`float\<class_float\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`              :ref:\`_font_get_antialiasing\<class_TextServerExtension_private_method__font_get_antialiasing\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_font_get_ascent\<class_TextServerExtension_private_method__font_get_ascent\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_font_get_baseline_offset\<class_TextServerExtension_private_method__font_get_baseline_offset\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_char_from_glyph_index\<class_TextServerExtension_private_method__font_get_char_from_glyph_index\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_font_get_descent\<class_TextServerExtension_private_method__font_get_descent\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_get_disable_embedded_bitmaps\<class_TextServerExtension_private_method__font_get_disable_embedded_bitmaps\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_font_get_embolden\<class_TextServerExtension_private_method__font_get_embolden\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_face_count\<class_TextServerExtension_private_method__font_get_face_count\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_face_index\<class_TextServerExtension_private_method__font_get_face_index\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_fixed_size\<class_TextServerExtension_private_method__font_get_fixed_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`FixedSizeScaleMode\<enum_TextServer_FixedSizeScaleMode\>\`          :ref:\`_font_get_fixed_size_scale_mode\<class_TextServerExtension_private_method__font_get_fixed_size_scale_mode\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_get_generate_mipmaps\<class_TextServerExtension_private_method__font_get_generate_mipmaps\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_font_get_global_oversampling\<class_TextServerExtension_private_method__font_get_global_oversampling\>\`() \|virtual\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`_font_get_glyph_advance\<class_TextServerExtension_private_method__font_get_glyph_advance\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`_font_get_glyph_contours\<class_TextServerExtension_private_method__font_get_glyph_contours\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_glyph_index\<class_TextServerExtension_private_method__font_get_glyph_index\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, char: :ref:\`int\<class_int\>\`, variation_selector: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`_font_get_glyph_list\<class_TextServerExtension_private_method__font_get_glyph_list\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`_font_get_glyph_offset\<class_TextServerExtension_private_method__font_get_glyph_offset\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`_font_get_glyph_size\<class_TextServerExtension_private_method__font_get_glyph_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_glyph_texture_idx\<class_TextServerExtension_private_method__font_get_glyph_texture_idx\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`_font_get_glyph_texture_rid\<class_TextServerExtension_private_method__font_get_glyph_texture_rid\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`_font_get_glyph_texture_size\<class_TextServerExtension_private_method__font_get_glyph_texture_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                                              :ref:\`_font_get_glyph_uv_rect\<class_TextServerExtension_private_method__font_get_glyph_uv_rect\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Hinting\<enum_TextServer_Hinting\>\`                                :ref:\`_font_get_hinting\<class_TextServerExtension_private_method__font_get_hinting\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_get_keep_rounding_remainders\<class_TextServerExtension_private_method__font_get_keep_rounding_remainders\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`_font_get_kerning\<class_TextServerExtension_private_method__font_get_kerning\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_pair: :ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\| \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]       :ref:\`_font_get_kerning_list\<class_TextServerExtension_private_method__font_get_kerning_list\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_get_language_support_override\<class_TextServerExtension_private_method__font_get_language_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`) \|virtual\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_font_get_language_support_overrides\<class_TextServerExtension_private_method__font_get_language_support_overrides\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_msdf_pixel_range\<class_TextServerExtension_private_method__font_get_msdf_pixel_range\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_msdf_size\<class_TextServerExtension_private_method__font_get_msdf_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_font_get_name\<class_TextServerExtension_private_method__font_get_name\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`_font_get_opentype_feature_overrides\<class_TextServerExtension_private_method__font_get_opentype_feature_overrides\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`_font_get_ot_name_strings\<class_TextServerExtension_private_method__font_get_ot_name_strings\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_font_get_oversampling\<class_TextServerExtension_private_method__font_get_oversampling\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_font_get_scale\<class_TextServerExtension_private_method__font_get_scale\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_get_script_support_override\<class_TextServerExtension_private_method__font_get_script_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`) \|virtual\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_font_get_script_support_overrides\<class_TextServerExtension_private_method__font_get_script_support_overrides\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`_font_get_size_cache_info\<class_TextServerExtension_private_method__font_get_size_cache_info\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]       :ref:\`_font_get_size_cache_list\<class_TextServerExtension_private_method__font_get_size_cache_list\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_spacing\<class_TextServerExtension_private_method__font_get_spacing\>\`(font_rid: :ref:\`RID\<class_RID\>\`, spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_stretch\<class_TextServerExtension_private_method__font_get_stretch\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  \|bitfield\|\[:ref:\`FontStyle\<enum_TextServer_FontStyle\>\`\]            :ref:\`_font_get_style\<class_TextServerExtension_private_method__font_get_style\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_font_get_style_name\<class_TextServerExtension_private_method__font_get_style_name\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`        :ref:\`_font_get_subpixel_positioning\<class_TextServerExtension_private_method__font_get_subpixel_positioning\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_font_get_supported_chars\<class_TextServerExtension_private_method__font_get_supported_chars\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`_font_get_supported_glyphs\<class_TextServerExtension_private_method__font_get_supported_glyphs\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_texture_count\<class_TextServerExtension_private_method__font_get_texture_count\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Image\<class_Image\>\`                                              :ref:\`_font_get_texture_image\<class_TextServerExtension_private_method__font_get_texture_image\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`_font_get_texture_offsets\<class_TextServerExtension_private_method__font_get_texture_offsets\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`Transform2D\<class_Transform2D\>\`                                  :ref:\`_font_get_transform\<class_TextServerExtension_private_method__font_get_transform\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_font_get_underline_position\<class_TextServerExtension_private_method__font_get_underline_position\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_font_get_underline_thickness\<class_TextServerExtension_private_method__font_get_underline_thickness\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`_font_get_variation_coordinates\<class_TextServerExtension_private_method__font_get_variation_coordinates\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_font_get_weight\<class_TextServerExtension_private_method__font_get_weight\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_has_char\<class_TextServerExtension_private_method__font_has_char\>\`(font_rid: :ref:\`RID\<class_RID\>\`, char: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_is_allow_system_fallback\<class_TextServerExtension_private_method__font_is_allow_system_fallback\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_is_force_autohinter\<class_TextServerExtension_private_method__font_is_force_autohinter\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_is_language_supported\<class_TextServerExtension_private_method__font_is_language_supported\>\`(font_rid: :ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_is_modulate_color_glyphs\<class_TextServerExtension_private_method__font_is_modulate_color_glyphs\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_is_multichannel_signed_distance_field\<class_TextServerExtension_private_method__font_is_multichannel_signed_distance_field\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_font_is_script_supported\<class_TextServerExtension_private_method__font_is_script_supported\>\`(font_rid: :ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  \|void\|                                                                   :ref:\`_font_remove_glyph\<class_TextServerExtension_private_method__font_remove_glyph\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_remove_kerning\<class_TextServerExtension_private_method__font_remove_kerning\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_pair: :ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_remove_language_support_override\<class_TextServerExtension_private_method__font_remove_language_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_remove_script_support_override\<class_TextServerExtension_private_method__font_remove_script_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_remove_size_cache\<class_TextServerExtension_private_method__font_remove_size_cache\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_remove_texture\<class_TextServerExtension_private_method__font_remove_texture\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_render_glyph\<class_TextServerExtension_private_method__font_render_glyph\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_render_range\<class_TextServerExtension_private_method__font_render_range\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, start: :ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_allow_system_fallback\<class_TextServerExtension_private_method__font_set_allow_system_fallback\>\`(font_rid: :ref:\`RID\<class_RID\>\`, allow_system_fallback: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_antialiasing\<class_TextServerExtension_private_method__font_set_antialiasing\>\`(font_rid: :ref:\`RID\<class_RID\>\`, antialiasing: :ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_ascent\<class_TextServerExtension_private_method__font_set_ascent\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, ascent: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_baseline_offset\<class_TextServerExtension_private_method__font_set_baseline_offset\>\`(font_rid: :ref:\`RID\<class_RID\>\`, baseline_offset: :ref:\`float\<class_float\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_data\<class_TextServerExtension_private_method__font_set_data\>\`(font_rid: :ref:\`RID\<class_RID\>\`, data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_data_ptr\<class_TextServerExtension_private_method__font_set_data_ptr\>\`(font_rid: :ref:\`RID\<class_RID\>\`, data_ptr: `const uint8_t*`{.docutils .literal}, data_size: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_descent\<class_TextServerExtension_private_method__font_set_descent\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, descent: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_disable_embedded_bitmaps\<class_TextServerExtension_private_method__font_set_disable_embedded_bitmaps\>\`(font_rid: :ref:\`RID\<class_RID\>\`, disable_embedded_bitmaps: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_embolden\<class_TextServerExtension_private_method__font_set_embolden\>\`(font_rid: :ref:\`RID\<class_RID\>\`, strength: :ref:\`float\<class_float\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_face_index\<class_TextServerExtension_private_method__font_set_face_index\>\`(font_rid: :ref:\`RID\<class_RID\>\`, face_index: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_fixed_size\<class_TextServerExtension_private_method__font_set_fixed_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`, fixed_size: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_fixed_size_scale_mode\<class_TextServerExtension_private_method__font_set_fixed_size_scale_mode\>\`(font_rid: :ref:\`RID\<class_RID\>\`, fixed_size_scale_mode: :ref:\`FixedSizeScaleMode\<enum_TextServer_FixedSizeScaleMode\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_force_autohinter\<class_TextServerExtension_private_method__font_set_force_autohinter\>\`(font_rid: :ref:\`RID\<class_RID\>\`, force_autohinter: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_generate_mipmaps\<class_TextServerExtension_private_method__font_set_generate_mipmaps\>\`(font_rid: :ref:\`RID\<class_RID\>\`, generate_mipmaps: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_global_oversampling\<class_TextServerExtension_private_method__font_set_global_oversampling\>\`(oversampling: :ref:\`float\<class_float\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_glyph_advance\<class_TextServerExtension_private_method__font_set_glyph_advance\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph: :ref:\`int\<class_int\>\`, advance: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_glyph_offset\<class_TextServerExtension_private_method__font_set_glyph_offset\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`, offset: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_glyph_size\<class_TextServerExtension_private_method__font_set_glyph_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`, gl_size: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_glyph_texture_idx\<class_TextServerExtension_private_method__font_set_glyph_texture_idx\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`, texture_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_glyph_uv_rect\<class_TextServerExtension_private_method__font_set_glyph_uv_rect\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph: :ref:\`int\<class_int\>\`, uv_rect: :ref:\`Rect2\<class_Rect2\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_hinting\<class_TextServerExtension_private_method__font_set_hinting\>\`(font_rid: :ref:\`RID\<class_RID\>\`, hinting: :ref:\`Hinting\<enum_TextServer_Hinting\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_keep_rounding_remainders\<class_TextServerExtension_private_method__font_set_keep_rounding_remainders\>\`(font_rid: :ref:\`RID\<class_RID\>\`, keep_rounding_remainders: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_kerning\<class_TextServerExtension_private_method__font_set_kerning\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_pair: :ref:\`Vector2i\<class_Vector2i\>\`, kerning: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_language_support_override\<class_TextServerExtension_private_method__font_set_language_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`, supported: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_modulate_color_glyphs\<class_TextServerExtension_private_method__font_set_modulate_color_glyphs\>\`(font_rid: :ref:\`RID\<class_RID\>\`, modulate: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_msdf_pixel_range\<class_TextServerExtension_private_method__font_set_msdf_pixel_range\>\`(font_rid: :ref:\`RID\<class_RID\>\`, msdf_pixel_range: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_msdf_size\<class_TextServerExtension_private_method__font_set_msdf_size\>\`(font_rid: :ref:\`RID\<class_RID\>\`, msdf_size: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_multichannel_signed_distance_field\<class_TextServerExtension_private_method__font_set_multichannel_signed_distance_field\>\`(font_rid: :ref:\`RID\<class_RID\>\`, msdf: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_name\<class_TextServerExtension_private_method__font_set_name\>\`(font_rid: :ref:\`RID\<class_RID\>\`, name: :ref:\`String\<class_String\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_opentype_feature_overrides\<class_TextServerExtension_private_method__font_set_opentype_feature_overrides\>\`(font_rid: :ref:\`RID\<class_RID\>\`, overrides: :ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_oversampling\<class_TextServerExtension_private_method__font_set_oversampling\>\`(font_rid: :ref:\`RID\<class_RID\>\`, oversampling: :ref:\`float\<class_float\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_scale\<class_TextServerExtension_private_method__font_set_scale\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, scale: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_script_support_override\<class_TextServerExtension_private_method__font_set_script_support_override\>\`(font_rid: :ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`, supported: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_spacing\<class_TextServerExtension_private_method__font_set_spacing\>\`(font_rid: :ref:\`RID\<class_RID\>\`, spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_stretch\<class_TextServerExtension_private_method__font_set_stretch\>\`(font_rid: :ref:\`RID\<class_RID\>\`, stretch: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_style\<class_TextServerExtension_private_method__font_set_style\>\`(font_rid: :ref:\`RID\<class_RID\>\`, style: \|bitfield\|\[:ref:\`FontStyle\<enum_TextServer_FontStyle\>\`\]) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_style_name\<class_TextServerExtension_private_method__font_set_style_name\>\`(font_rid: :ref:\`RID\<class_RID\>\`, name_style: :ref:\`String\<class_String\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_subpixel_positioning\<class_TextServerExtension_private_method__font_set_subpixel_positioning\>\`(font_rid: :ref:\`RID\<class_RID\>\`, subpixel_positioning: :ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_texture_image\<class_TextServerExtension_private_method__font_set_texture_image\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index: :ref:\`int\<class_int\>\`, image: :ref:\`Image\<class_Image\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_texture_offsets\<class_TextServerExtension_private_method__font_set_texture_offsets\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index: :ref:\`int\<class_int\>\`, offset: :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_transform\<class_TextServerExtension_private_method__font_set_transform\>\`(font_rid: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform2D\<class_Transform2D\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_underline_position\<class_TextServerExtension_private_method__font_set_underline_position\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, underline_position: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_underline_thickness\<class_TextServerExtension_private_method__font_set_underline_thickness\>\`(font_rid: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, underline_thickness: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_font_set_variation_coordinates\<class_TextServerExtension_private_method__font_set_variation_coordinates\>\`(font_rid: :ref:\`RID\<class_RID\>\`, variation_coordinates: :ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_font_set_weight\<class_TextServerExtension_private_method__font_set_weight\>\`(font_rid: :ref:\`RID\<class_RID\>\`, weight: :ref:\`int\<class_int\>\`) \|virtual\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`_font_supported_feature_list\<class_TextServerExtension_private_method__font_supported_feature_list\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`_font_supported_variation_list\<class_TextServerExtension_private_method__font_supported_variation_list\>\`(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_format_number\<class_TextServerExtension_private_method__format_number\>\`(number: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  \|void\|                                                                   :ref:\`_free_rid\<class_TextServerExtension_private_method__free_rid\>\`(rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_get_features\<class_TextServerExtension_private_method__get_features\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`_get_hex_code_box_size\<class_TextServerExtension_private_method__get_hex_code_box_size\>\`(size: :ref:\`int\<class_int\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_name\<class_TextServerExtension_private_method__get_name\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`                          :ref:\`_get_support_data\<class_TextServerExtension_private_method__get_support_data\>\`() \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_support_data_filename\<class_TextServerExtension_private_method__get_support_data_filename\>\`() \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_support_data_info\<class_TextServerExtension_private_method__get_support_data_info\>\`() \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_has\<class_TextServerExtension_private_method__has\>\`(rid: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_has_feature\<class_TextServerExtension_private_method__has_feature\>\`(feature: :ref:\`Feature\<enum_TextServer_Feature\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_is_confusable\<class_TextServerExtension_private_method__is_confusable\>\`(string: :ref:\`String\<class_String\>\`, dict: :ref:\`PackedStringArray\<class_PackedStringArray\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_is_locale_right_to_left\<class_TextServerExtension_private_method__is_locale_right_to_left\>\`(locale: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_is_locale_using_support_data\<class_TextServerExtension_private_method__is_locale_using_support_data\>\`(locale: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_is_valid_identifier\<class_TextServerExtension_private_method__is_valid_identifier\>\`(string: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_is_valid_letter\<class_TextServerExtension_private_method__is_valid_letter\>\`(unicode: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_load_support_data\<class_TextServerExtension_private_method__load_support_data\>\`(filename: :ref:\`String\<class_String\>\`) \|virtual\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_name_to_tag\<class_TextServerExtension_private_method__name_to_tag\>\`(name: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_parse_number\<class_TextServerExtension_private_method__parse_number\>\`(number: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector3i\<class_Vector3i\>\`\]       :ref:\`_parse_structured_text\<class_TextServerExtension_private_method__parse_structured_text\>\`(parser_type: :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`, args: :ref:\`Array\<class_Array\>\`, text: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_percent_sign\<class_TextServerExtension_private_method__percent_sign\>\`(language: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  \|void\|                                                                   :ref:\`_reference_oversampling_level\<class_TextServerExtension_private_method__reference_oversampling_level\>\`(oversampling: :ref:\`float\<class_float\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_save_support_data\<class_TextServerExtension_private_method__save_support_data\>\`(filename: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_get_run_count\<class_TextServerExtension_private_method__shaped_get_run_count\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`Direction\<enum_TextServer_Direction\>\`                            :ref:\`_shaped_get_run_direction\<class_TextServerExtension_private_method__shaped_get_run_direction\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`_shaped_get_run_font_rid\<class_TextServerExtension_private_method__shaped_get_run_font_rid\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_get_run_font_size\<class_TextServerExtension_private_method__shaped_get_run_font_size\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_shaped_get_run_language\<class_TextServerExtension_private_method__shaped_get_run_language\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`_shaped_get_run_object\<class_TextServerExtension_private_method__shaped_get_run_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                        :ref:\`_shaped_get_run_range\<class_TextServerExtension_private_method__shaped_get_run_range\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_shaped_get_run_text\<class_TextServerExtension_private_method__shaped_get_run_text\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_get_span_count\<class_TextServerExtension_private_method__shaped_get_span_count\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`_shaped_get_span_embedded_object\<class_TextServerExtension_private_method__shaped_get_span_embedded_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`_shaped_get_span_meta\<class_TextServerExtension_private_method__shaped_get_span_meta\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`_shaped_get_span_object\<class_TextServerExtension_private_method__shaped_get_span_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_shaped_get_span_text\<class_TextServerExtension_private_method__shaped_get_span_text\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_shaped_get_text\<class_TextServerExtension_private_method__shaped_get_text\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  \|void\|                                                                   :ref:\`_shaped_set_span_update_font\<class_TextServerExtension_private_method__shaped_set_span_update_font\>\`(shaped: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`, fonts: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], size: :ref:\`int\<class_int\>\`, opentype_features: :ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_shaped_text_add_object\<class_TextServerExtension_private_method__shaped_text_add_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`, size: :ref:\`Vector2\<class_Vector2\>\`, inline_align: :ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`, length: :ref:\`int\<class_int\>\`, baseline: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_shaped_text_add_string\<class_TextServerExtension_private_method__shaped_text_add_string\>\`(shaped: :ref:\`RID\<class_RID\>\`, text: :ref:\`String\<class_String\>\`, fonts: :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], size: :ref:\`int\<class_int\>\`, opentype_features: :ref:\`Dictionary\<class_Dictionary\>\`, language: :ref:\`String\<class_String\>\`, meta: :ref:\`Variant\<class_Variant\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_shaped_text_clear\<class_TextServerExtension_private_method__shaped_text_clear\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_closest_character_pos\<class_TextServerExtension_private_method__shaped_text_closest_character_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  \|void\|                                                                   :ref:\`_shaped_text_draw\<class_TextServerExtension_private_method__shaped_text_draw\>\`(shaped: :ref:\`RID\<class_RID\>\`, canvas: :ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, clip_l: :ref:\`float\<class_float\>\`, clip_r: :ref:\`float\<class_float\>\`, color: :ref:\`Color\<class_Color\>\`, oversampling: :ref:\`float\<class_float\>\`) \|virtual\| \|const\|
  \|void\|                                                                   :ref:\`_shaped_text_draw_outline\<class_TextServerExtension_private_method__shaped_text_draw_outline\>\`(shaped: :ref:\`RID\<class_RID\>\`, canvas: :ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, clip_l: :ref:\`float\<class_float\>\`, clip_r: :ref:\`float\<class_float\>\`, outline_size: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`, oversampling: :ref:\`float\<class_float\>\`) \|virtual\| \|const\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`_shaped_text_duplicate\<class_TextServerExtension_private_method__shaped_text_duplicate\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_shaped_text_fit_to_width\<class_TextServerExtension_private_method__shaped_text_fit_to_width\>\`(shaped: :ref:\`RID\<class_RID\>\`, width: :ref:\`float\<class_float\>\`, justification_flags: \|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\]) \|virtual\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_shaped_text_get_ascent\<class_TextServerExtension_private_method__shaped_text_get_ascent\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  \|void\|                                                                   :ref:\`_shaped_text_get_carets\<class_TextServerExtension_private_method__shaped_text_get_carets\>\`(shaped: :ref:\`RID\<class_RID\>\`, position: :ref:\`int\<class_int\>\`, caret: `CaretInfo*`{.docutils .literal}) \|virtual\| \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`_shaped_text_get_character_breaks\<class_TextServerExtension_private_method__shaped_text_get_character_breaks\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_get_custom_ellipsis\<class_TextServerExtension_private_method__shaped_text_get_custom_ellipsis\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_shaped_text_get_custom_punctuation\<class_TextServerExtension_private_method__shaped_text_get_custom_punctuation\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_shaped_text_get_descent\<class_TextServerExtension_private_method__shaped_text_get_descent\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Direction\<enum_TextServer_Direction\>\`                            :ref:\`_shaped_text_get_direction\<class_TextServerExtension_private_method__shaped_text_get_direction\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_get_dominant_direction_in_range\<class_TextServerExtension_private_method__shaped_text_get_dominant_direction_in_range\>\`(shaped: :ref:\`RID\<class_RID\>\`, start: :ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_get_ellipsis_glyph_count\<class_TextServerExtension_private_method__shaped_text_get_ellipsis_glyph_count\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  `const Glyph*`{.docutils .literal}                                         :ref:\`_shaped_text_get_ellipsis_glyphs\<class_TextServerExtension_private_method__shaped_text_get_ellipsis_glyphs\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_get_ellipsis_pos\<class_TextServerExtension_private_method__shaped_text_get_ellipsis_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_get_glyph_count\<class_TextServerExtension_private_method__shaped_text_get_glyph_count\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  `const Glyph*`{.docutils .literal}                                         :ref:\`_shaped_text_get_glyphs\<class_TextServerExtension_private_method__shaped_text_get_glyphs\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`_shaped_text_get_grapheme_bounds\<class_TextServerExtension_private_method__shaped_text_get_grapheme_bounds\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`Direction\<enum_TextServer_Direction\>\`                            :ref:\`_shaped_text_get_inferred_direction\<class_TextServerExtension_private_method__shaped_text_get_inferred_direction\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`_shaped_text_get_line_breaks\<class_TextServerExtension_private_method__shaped_text_get_line_breaks\>\`(shaped: :ref:\`RID\<class_RID\>\`, width: :ref:\`float\<class_float\>\`, start: :ref:\`int\<class_int\>\`, break_flags: \|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\]) \|virtual\| \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`_shaped_text_get_line_breaks_adv\<class_TextServerExtension_private_method__shaped_text_get_line_breaks_adv\>\`(shaped: :ref:\`RID\<class_RID\>\`, width: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`, start: :ref:\`int\<class_int\>\`, once: :ref:\`bool\<class_bool\>\`, break_flags: \|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\]) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_get_object_glyph\<class_TextServerExtension_private_method__shaped_text_get_object_glyph\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                        :ref:\`_shaped_text_get_object_range\<class_TextServerExtension_private_method__shaped_text_get_object_range\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                                              :ref:\`_shaped_text_get_object_rect\<class_TextServerExtension_private_method__shaped_text_get_object_rect\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Array\<class_Array\>\`                                              :ref:\`_shaped_text_get_objects\<class_TextServerExtension_private_method__shaped_text_get_objects\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Orientation\<enum_TextServer_Orientation\>\`                        :ref:\`_shaped_text_get_orientation\<class_TextServerExtension_private_method__shaped_text_get_orientation\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`_shaped_text_get_parent\<class_TextServerExtension_private_method__shaped_text_get_parent\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_shaped_text_get_preserve_control\<class_TextServerExtension_private_method__shaped_text_get_preserve_control\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_shaped_text_get_preserve_invalid\<class_TextServerExtension_private_method__shaped_text_get_preserve_invalid\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                        :ref:\`_shaped_text_get_range\<class_TextServerExtension_private_method__shaped_text_get_range\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`                    :ref:\`_shaped_text_get_selection\<class_TextServerExtension_private_method__shaped_text_get_selection\>\`(shaped: :ref:\`RID\<class_RID\>\`, start: :ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                          :ref:\`_shaped_text_get_size\<class_TextServerExtension_private_method__shaped_text_get_size\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_get_spacing\<class_TextServerExtension_private_method__shaped_text_get_spacing\>\`(shaped: :ref:\`RID\<class_RID\>\`, spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_get_trim_pos\<class_TextServerExtension_private_method__shaped_text_get_trim_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_shaped_text_get_underline_position\<class_TextServerExtension_private_method__shaped_text_get_underline_position\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_shaped_text_get_underline_thickness\<class_TextServerExtension_private_method__shaped_text_get_underline_thickness\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_shaped_text_get_width\<class_TextServerExtension_private_method__shaped_text_get_width\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`_shaped_text_get_word_breaks\<class_TextServerExtension_private_method__shaped_text_get_word_breaks\>\`(shaped: :ref:\`RID\<class_RID\>\`, grapheme_flags: \|bitfield\|\[:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`\], skip_grapheme_flags: \|bitfield\|\[:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`\]) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_shaped_text_has_object\<class_TextServerExtension_private_method__shaped_text_has_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_hit_test_grapheme\<class_TextServerExtension_private_method__shaped_text_hit_test_grapheme\>\`(shaped: :ref:\`RID\<class_RID\>\`, coord: :ref:\`float\<class_float\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_hit_test_position\<class_TextServerExtension_private_method__shaped_text_hit_test_position\>\`(shaped: :ref:\`RID\<class_RID\>\`, coord: :ref:\`float\<class_float\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_shaped_text_is_ready\<class_TextServerExtension_private_method__shaped_text_is_ready\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_next_character_pos\<class_TextServerExtension_private_method__shaped_text_next_character_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_next_grapheme_pos\<class_TextServerExtension_private_method__shaped_text_next_grapheme_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  \|void\|                                                                   :ref:\`_shaped_text_overrun_trim_to_width\<class_TextServerExtension_private_method__shaped_text_overrun_trim_to_width\>\`(shaped: :ref:\`RID\<class_RID\>\`, width: :ref:\`float\<class_float\>\`, trim_flags: \|bitfield\|\[:ref:\`TextOverrunFlag\<enum_TextServer_TextOverrunFlag\>\`\]) \|virtual\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_prev_character_pos\<class_TextServerExtension_private_method__shaped_text_prev_character_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_shaped_text_prev_grapheme_pos\<class_TextServerExtension_private_method__shaped_text_prev_grapheme_pos\>\`(shaped: :ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_shaped_text_resize_object\<class_TextServerExtension_private_method__shaped_text_resize_object\>\`(shaped: :ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`, size: :ref:\`Vector2\<class_Vector2\>\`, inline_align: :ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`, baseline: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_shaped_text_set_bidi_override\<class_TextServerExtension_private_method__shaped_text_set_bidi_override\>\`(shaped: :ref:\`RID\<class_RID\>\`, override: :ref:\`Array\<class_Array\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_shaped_text_set_custom_ellipsis\<class_TextServerExtension_private_method__shaped_text_set_custom_ellipsis\>\`(shaped: :ref:\`RID\<class_RID\>\`, char: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_shaped_text_set_custom_punctuation\<class_TextServerExtension_private_method__shaped_text_set_custom_punctuation\>\`(shaped: :ref:\`RID\<class_RID\>\`, punct: :ref:\`String\<class_String\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_shaped_text_set_direction\<class_TextServerExtension_private_method__shaped_text_set_direction\>\`(shaped: :ref:\`RID\<class_RID\>\`, direction: :ref:\`Direction\<enum_TextServer_Direction\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_shaped_text_set_orientation\<class_TextServerExtension_private_method__shaped_text_set_orientation\>\`(shaped: :ref:\`RID\<class_RID\>\`, orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_shaped_text_set_preserve_control\<class_TextServerExtension_private_method__shaped_text_set_preserve_control\>\`(shaped: :ref:\`RID\<class_RID\>\`, enabled: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_shaped_text_set_preserve_invalid\<class_TextServerExtension_private_method__shaped_text_set_preserve_invalid\>\`(shaped: :ref:\`RID\<class_RID\>\`, enabled: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_shaped_text_set_spacing\<class_TextServerExtension_private_method__shaped_text_set_spacing\>\`(shaped: :ref:\`RID\<class_RID\>\`, spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value: :ref:\`int\<class_int\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_shaped_text_shape\<class_TextServerExtension_private_method__shaped_text_shape\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\|
  `const Glyph*`{.docutils .literal}                                         :ref:\`_shaped_text_sort_logical\<class_TextServerExtension_private_method__shaped_text_sort_logical\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\| \|required\|
  :ref:\`RID\<class_RID\>\`                                                  :ref:\`_shaped_text_substr\<class_TextServerExtension_private_method__shaped_text_substr\>\`(shaped: :ref:\`RID\<class_RID\>\`, start: :ref:\`int\<class_int\>\`, length: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_shaped_text_tab_align\<class_TextServerExtension_private_method__shaped_text_tab_align\>\`(shaped: :ref:\`RID\<class_RID\>\`, tab_stops: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_shaped_text_update_breaks\<class_TextServerExtension_private_method__shaped_text_update_breaks\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_shaped_text_update_justification_ops\<class_TextServerExtension_private_method__shaped_text_update_justification_ops\>\`(shaped: :ref:\`RID\<class_RID\>\`) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_spoof_check\<class_TextServerExtension_private_method__spoof_check\>\`(string: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`_string_get_character_breaks\<class_TextServerExtension_private_method__string_get_character_breaks\>\`(string: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                        :ref:\`_string_get_word_breaks\<class_TextServerExtension_private_method__string_get_word_breaks\>\`(string: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\`, chars_per_line: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_string_to_lower\<class_TextServerExtension_private_method__string_to_lower\>\`(string: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_string_to_title\<class_TextServerExtension_private_method__string_to_title\>\`(string: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_string_to_upper\<class_TextServerExtension_private_method__string_to_upper\>\`(string: :ref:\`String\<class_String\>\`, language: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_strip_diacritics\<class_TextServerExtension_private_method__strip_diacritics\>\`(string: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_tag_to_name\<class_TextServerExtension_private_method__tag_to_name\>\`(tag: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  \|void\|                                                                   :ref:\`_unreference_oversampling_level\<class_TextServerExtension_private_method__unreference_oversampling_level\>\`(oversampling: :ref:\`float\<class_float\>\`) \|virtual\|
  -------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

:::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_cleanup**() \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__cleanup\>\`

This method is called before text server is unregistered.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_create_font**() \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__create_font\>\`

Creates a new, empty font cache entry resource.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_create_font_linked_variation**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__create_font_linked_variation\>\`

Optional, implement if font supports extra spacing or baseline offset.

Creates a new variation existing font which is reusing the same glyph
cache and font data.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_create_shaped_text**(direction:
:ref:\`Direction\<enum_TextServer_Direction\>\`, orientation:
:ref:\`Orientation\<enum_TextServer_Orientation\>\`) \|virtual\|
\|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__create_shaped_text\>\`

Creates a new buffer for complex text layout, with the given
`direction`{.docutils .literal} and `orientation`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **_draw_hex_code_box**(canvas: :ref:\`RID\<class_RID\>\`,
size: :ref:\`int\<class_int\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`,
index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__draw_hex_code_box\>\`

Draws box displaying character hexadecimal code.

------------------------------------------------------------------------

\|void\| **_font_clear_glyphs**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_clear_glyphs\>\`

Removes all rendered glyph information from the cache entry.

------------------------------------------------------------------------

\|void\| **_font_clear_kerning_map**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_clear_kerning_map\>\`

Removes all kerning overrides.

------------------------------------------------------------------------

\|void\| **_font_clear_size_cache**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_clear_size_cache\>\`

Removes all font sizes from the cache entry.

------------------------------------------------------------------------

\|void\| **_font_clear_system_fallback_cache**() \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_clear_system_fallback_cache\>\`

Frees all automatically loaded system fonts.

------------------------------------------------------------------------

\|void\| **_font_clear_textures**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_clear_textures\>\`

Removes all textures from font cache entry.

------------------------------------------------------------------------

\|void\| **_font_draw_glyph**(font_rid: :ref:\`RID\<class_RID\>\`,
canvas: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, pos:
:ref:\`Vector2\<class_Vector2\>\`, index: :ref:\`int\<class_int\>\`,
color: :ref:\`Color\<class_Color\>\`, oversampling:
:ref:\`float\<class_float\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_draw_glyph\>\`

Draws single glyph into a canvas item at the position, using
`font_rid`{.docutils .literal} at the size `size`{.docutils .literal}.
If `oversampling`{.docutils .literal} is greater than zero, it is used
as font oversampling factor, otherwise viewport oversampling settings
are used.

------------------------------------------------------------------------

\|void\| **_font_draw_glyph_outline**(font_rid:
:ref:\`RID\<class_RID\>\`, canvas: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`, outline_size: :ref:\`int\<class_int\>\`, pos:
:ref:\`Vector2\<class_Vector2\>\`, index: :ref:\`int\<class_int\>\`,
color: :ref:\`Color\<class_Color\>\`, oversampling:
:ref:\`float\<class_float\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_draw_glyph_outline\>\`

Draws single glyph outline of size `outline_size`{.docutils .literal}
into a canvas item at the position, using `font_rid`{.docutils .literal}
at the size `size`{.docutils .literal}. If `oversampling`{.docutils
.literal} is greater than zero, it is used as font oversampling factor,
otherwise viewport oversampling settings are used.

------------------------------------------------------------------------

:ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`
**_font_get_antialiasing**(font_rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_antialiasing\>\`

Returns font anti-aliasing mode.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_font_get_ascent**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_ascent\>\`

Returns the font ascent (number of pixels above the baseline).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_font_get_baseline_offset**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_baseline_offset\>\`

Returns extra baseline offset (as a fraction of font height).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_char_from_glyph_index**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_index:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_char_from_glyph_index\>\`

Returns character code associated with `glyph_index`{.docutils
.literal}, or `0`{.docutils .literal} if `glyph_index`{.docutils
.literal} is invalid.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_font_get_descent**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_descent\>\`

Returns the font descent (number of pixels below the baseline).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**_font_get_disable_embedded_bitmaps**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_disable_embedded_bitmaps\>\`

Returns whether the font\'s embedded bitmap loading is disabled.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_font_get_embolden**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_embolden\>\`

Returns font embolden strength.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_face_count**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_face_count\>\`

Returns number of faces in the TrueType / OpenType collection.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_face_index**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_face_index\>\`

Returns an active face index in the TrueType / OpenType collection.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_fixed_size**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_fixed_size\>\`

Returns bitmap font fixed size.

------------------------------------------------------------------------

:ref:\`FixedSizeScaleMode\<enum_TextServer_FixedSizeScaleMode\>\`
**_font_get_fixed_size_scale_mode**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_fixed_size_scale_mode\>\`

Returns bitmap font scaling mode.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_font_get_generate_mipmaps**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_generate_mipmaps\>\`

Returns `true`{.docutils .literal} if font texture mipmap generation is
enabled.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_font_get_global_oversampling**()
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_global_oversampling\>\`

Returns the font oversampling factor, shared by all fonts in the
TextServer.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_font_get_glyph_advance**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_glyph_advance\>\`

Returns glyph advance (offset of the next glyph).

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**_font_get_glyph_contours**(font_rid: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_glyph_contours\>\`

Returns outline contours of the glyph.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_glyph_index**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, char:
:ref:\`int\<class_int\>\`, variation_selector:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_glyph_index\>\`

Returns the glyph index of a `char`{.docutils .literal}, optionally
modified by the `variation_selector`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_font_get_glyph_list**(font_rid: :ref:\`RID\<class_RID\>\`, size:
:ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_glyph_list\>\`

Returns list of rendered glyphs in the cache entry.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_font_get_glyph_offset**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_glyph_offset\>\`

Returns glyph offset from the baseline.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_font_get_glyph_size**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_glyph_size\>\`

Returns size of the glyph.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_glyph_texture_idx**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_glyph_texture_idx\>\`

Returns index of the cache texture containing the glyph.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_font_get_glyph_texture_rid**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_glyph_texture_rid\>\`

Returns resource ID of the cache texture containing the glyph.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**_font_get_glyph_texture_size**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_glyph_texture_size\>\`

Returns size of the cache texture containing the glyph.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **_font_get_glyph_uv_rect**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_glyph_uv_rect\>\`

Returns rectangle in the cache texture containing the glyph.

------------------------------------------------------------------------

:ref:\`Hinting\<enum_TextServer_Hinting\>\`
**_font_get_hinting**(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_hinting\>\`

Returns the font hinting mode. Used by dynamic fonts only.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**_font_get_keep_rounding_remainders**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_keep_rounding_remainders\>\`

Returns glyph position rounding behavior. If set to `true`{.docutils
.literal}, when aligning glyphs to the pixel boundaries rounding
remainders are accumulated to ensure more uniform glyph distribution.
This setting has no effect if subpixel positioning is enabled.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_font_get_kerning**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph_pair:
:ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_kerning\>\`

Returns kerning for the pair of glyphs.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]
**_font_get_kerning_list**(font_rid: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_kerning_list\>\`

Returns list of the kerning overrides.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**_font_get_language_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_language_support_override\>\`

Returns `true`{.docutils .literal} if support override is enabled for
the `language`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_font_get_language_support_overrides**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_language_support_overrides\>\`

Returns list of language support overrides.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_msdf_pixel_range**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_msdf_pixel_range\>\`

Returns the width of the range around the shape between the minimum and
maximum representable signed distance.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_msdf_size**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_msdf_size\>\`

Returns source font size used to generate MSDF textures.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_font_get_name**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_name\>\`

Returns font family name.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**_font_get_opentype_feature_overrides**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_opentype_feature_overrides\>\`

Returns font OpenType feature set override.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**_font_get_ot_name_strings**(font_rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_ot_name_strings\>\`

Returns :ref:\`Dictionary\<class_Dictionary\>\` with OpenType font name
strings (localized font names, version, description, license
information, sample text, etc.).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_font_get_oversampling**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_oversampling\>\`

Returns oversampling factor override. If set to a positive value,
overrides the oversampling factor of the viewport this font is used in.
See
:ref:\`Viewport.oversampling\<class_Viewport_property_oversampling\>\`.
This value doesn\'t override the `oversampling`{.docutils .literal}
parameter of `draw_*`{.docutils .literal} methods. Used by dynamic fonts
only.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_font_get_scale**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`) \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_scale\>\`

Returns scaling factor of the color bitmap font.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**_font_get_script_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_script_support_override\>\`

Returns `true`{.docutils .literal} if support override is enabled for
the `script`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_font_get_script_support_overrides**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_script_support_overrides\>\`

Returns list of script support overrides.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**_font_get_size_cache_info**(font_rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_size_cache_info\>\`

Returns font cache information, each entry contains the following
fields: `Vector2i size_px`{.docutils .literal} - font size in pixels,
`float viewport_oversampling`{.docutils .literal} - viewport
oversampling factor, `int glyphs`{.docutils .literal} - number of
rendered glyphs, `int textures`{.docutils .literal} - number of used
textures, `int textures_size`{.docutils .literal} - size of texture data
in bytes.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]
**_font_get_size_cache_list**(font_rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_size_cache_list\>\`

Returns list of the font sizes in the cache. Each size is
:ref:\`Vector2i\<class_Vector2i\>\` with font size and outline size.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_spacing**(font_rid:
:ref:\`RID\<class_RID\>\`, spacing:
:ref:\`SpacingType\<enum_TextServer_SpacingType\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_spacing\>\`

Returns the spacing for `spacing`{.docutils .literal} in pixels (not
relative to the font size).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_stretch**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_stretch\>\`

Returns font stretch amount, compared to a normal width. A percentage
value between `50%`{.docutils .literal} and `200%`{.docutils .literal}.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`FontStyle\<enum_TextServer_FontStyle\>\`\]
**_font_get_style**(font_rid: :ref:\`RID\<class_RID\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_style\>\`

Returns font style flags.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_font_get_style_name**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_style_name\>\`

Returns font style name.

------------------------------------------------------------------------

:ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`
**_font_get_subpixel_positioning**(font_rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_subpixel_positioning\>\`

Returns font subpixel glyph positioning mode.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_font_get_supported_chars**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_supported_chars\>\`

Returns a string containing all the characters available in the font.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_font_get_supported_glyphs**(font_rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_supported_glyphs\>\`

Returns an array containing all glyph indices in the font.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_texture_count**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_texture_count\>\`

Returns number of textures used by font cache entry.

------------------------------------------------------------------------

:ref:\`Image\<class_Image\>\` **_font_get_texture_image**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
texture_index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_texture_image\>\`

Returns font cache texture image data.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_font_get_texture_offsets**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_texture_offsets\>\`

Returns array containing glyph packing data.

------------------------------------------------------------------------

:ref:\`Transform2D\<class_Transform2D\>\`
**_font_get_transform**(font_rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_transform\>\`

Returns 2D transform applied to the font outlines.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**_font_get_underline_position**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_underline_position\>\`

Returns pixel offset of the underline below the baseline.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**_font_get_underline_thickness**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_underline_thickness\>\`

Returns thickness of the underline in pixels.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**_font_get_variation_coordinates**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_variation_coordinates\>\`

Returns variation coordinates for the specified font cache entry.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_font_get_weight**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_get_weight\>\`

Returns weight (boldness) of the font. A value in the
[`100...999`{.docutils .literal}](.pre) range, normal font weight is
`400`{.docutils .literal}, bold font weight is `700`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_font_has_char**(font_rid:
:ref:\`RID\<class_RID\>\`, char: :ref:\`int\<class_int\>\`) \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_has_char\>\`

Returns `true`{.docutils .literal} if a Unicode `char`{.docutils
.literal} is available in the font.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**_font_is_allow_system_fallback**(font_rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_is_allow_system_fallback\>\`

Returns `true`{.docutils .literal} if system fonts can be automatically
used as fallbacks.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_font_is_force_autohinter**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_is_force_autohinter\>\`

Returns `true`{.docutils .literal} if auto-hinting is supported and
preferred over font built-in hinting.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_font_is_language_supported**(font_rid:
:ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_is_language_supported\>\`

Returns `true`{.docutils .literal} if the font supports the given
language (as a [ISO
639](https://en.wikipedia.org/wiki/ISO_639-1){.reference .external}
code).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**_font_is_modulate_color_glyphs**(font_rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_is_modulate_color_glyphs\>\`

Returns `true`{.docutils .literal} if color modulation is applied when
drawing the font\'s colored glyphs.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**_font_is_multichannel_signed_distance_field**(font_rid:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_is_multichannel_signed_distance_field\>\`

Returns `true`{.docutils .literal} if glyphs of all sizes are rendered
using single multichannel signed distance field generated from the
dynamic font vector data.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_font_is_script_supported**(font_rid:
:ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_is_script_supported\>\`

Returns `true`{.docutils .literal} if the font supports the given script
(as a [ISO 15924](https://en.wikipedia.org/wiki/ISO_15924){.reference
.external} code).

------------------------------------------------------------------------

\|void\| **_font_remove_glyph**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_remove_glyph\>\`

Removes specified rendered glyph information from the cache entry.

------------------------------------------------------------------------

\|void\| **_font_remove_kerning**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`int\<class_int\>\`, glyph_pair:
:ref:\`Vector2i\<class_Vector2i\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_remove_kerning\>\`

Removes kerning override for the pair of glyphs.

------------------------------------------------------------------------

\|void\| **_font_remove_language_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_remove_language_support_override\>\`

Remove language support override.

------------------------------------------------------------------------

\|void\| **_font_remove_script_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_remove_script_support_override\>\`

Removes script support override.

------------------------------------------------------------------------

\|void\| **_font_remove_size_cache**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_remove_size_cache\>\`

Removes specified font size from the cache entry.

------------------------------------------------------------------------

\|void\| **_font_remove_texture**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, texture_index:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_remove_texture\>\`

Removes specified texture from the cache entry.

------------------------------------------------------------------------

\|void\| **_font_render_glyph**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, index:
:ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_render_glyph\>\`

Renders specified glyph to the font cache texture.

------------------------------------------------------------------------

\|void\| **_font_render_range**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, start:
:ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_render_range\>\`

Renders the range of characters to the font cache texture.

------------------------------------------------------------------------

\|void\| **_font_set_allow_system_fallback**(font_rid:
:ref:\`RID\<class_RID\>\`, allow_system_fallback:
:ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_allow_system_fallback\>\`

If set to `true`{.docutils .literal}, system fonts can be automatically
used as fallbacks.

------------------------------------------------------------------------

\|void\| **_font_set_antialiasing**(font_rid:
:ref:\`RID\<class_RID\>\`, antialiasing:
:ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_antialiasing\>\`

Sets font anti-aliasing mode.

------------------------------------------------------------------------

\|void\| **_font_set_ascent**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`int\<class_int\>\`, ascent: :ref:\`float\<class_float\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_ascent\>\`

Sets the font ascent (number of pixels above the baseline).

------------------------------------------------------------------------

\|void\| **_font_set_baseline_offset**(font_rid:
:ref:\`RID\<class_RID\>\`, baseline_offset:
:ref:\`float\<class_float\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_baseline_offset\>\`

Sets extra baseline offset (as a fraction of font height).

------------------------------------------------------------------------

\|void\| **_font_set_data**(font_rid: :ref:\`RID\<class_RID\>\`, data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_data\>\`

Sets font source data, e.g contents of the dynamic font source file.

------------------------------------------------------------------------

\|void\| **_font_set_data_ptr**(font_rid: :ref:\`RID\<class_RID\>\`,
data_ptr: `const uint8_t*`{.docutils .literal}, data_size:
:ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_data_ptr\>\`

Sets pointer to the font source data, e.g contents of the dynamic font
source file.

------------------------------------------------------------------------

\|void\| **_font_set_descent**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`int\<class_int\>\`, descent: :ref:\`float\<class_float\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_descent\>\`

Sets the font descent (number of pixels below the baseline).

------------------------------------------------------------------------

\|void\| **_font_set_disable_embedded_bitmaps**(font_rid:
:ref:\`RID\<class_RID\>\`, disable_embedded_bitmaps:
:ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_disable_embedded_bitmaps\>\`

If set to `true`{.docutils .literal}, embedded font bitmap loading is
disabled.

------------------------------------------------------------------------

\|void\| **_font_set_embolden**(font_rid: :ref:\`RID\<class_RID\>\`,
strength: :ref:\`float\<class_float\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_embolden\>\`

Sets font embolden strength. If `strength`{.docutils .literal} is not
equal to zero, emboldens the font outlines. Negative values reduce the
outline thickness.

------------------------------------------------------------------------

\|void\| **_font_set_face_index**(font_rid: :ref:\`RID\<class_RID\>\`,
face_index: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_face_index\>\`

Sets an active face index in the TrueType / OpenType collection.

------------------------------------------------------------------------

\|void\| **_font_set_fixed_size**(font_rid: :ref:\`RID\<class_RID\>\`,
fixed_size: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_fixed_size\>\`

Sets bitmap font fixed size. If set to value greater than zero, same
cache entry will be used for all font sizes.

------------------------------------------------------------------------

\|void\| **_font_set_fixed_size_scale_mode**(font_rid:
:ref:\`RID\<class_RID\>\`, fixed_size_scale_mode:
:ref:\`FixedSizeScaleMode\<enum_TextServer_FixedSizeScaleMode\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_fixed_size_scale_mode\>\`

Sets bitmap font scaling mode. This property is used only if
`fixed_size`{.docutils .literal} is greater than zero.

------------------------------------------------------------------------

\|void\| **_font_set_force_autohinter**(font_rid:
:ref:\`RID\<class_RID\>\`, force_autohinter:
:ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_force_autohinter\>\`

If set to `true`{.docutils .literal} auto-hinting is preferred over font
built-in hinting.

------------------------------------------------------------------------

\|void\| **_font_set_generate_mipmaps**(font_rid:
:ref:\`RID\<class_RID\>\`, generate_mipmaps:
:ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_generate_mipmaps\>\`

If set to `true`{.docutils .literal} font texture mipmap generation is
enabled.

------------------------------------------------------------------------

\|void\| **_font_set_global_oversampling**(oversampling:
:ref:\`float\<class_float\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_global_oversampling\>\`

Sets oversampling factor, shared by all font in the TextServer.

------------------------------------------------------------------------

\|void\| **_font_set_glyph_advance**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`, glyph:
:ref:\`int\<class_int\>\`, advance: :ref:\`Vector2\<class_Vector2\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_glyph_advance\>\`

Sets glyph advance (offset of the next glyph).

------------------------------------------------------------------------

\|void\| **_font_set_glyph_offset**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`, offset:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_glyph_offset\>\`

Sets glyph offset from the baseline.

------------------------------------------------------------------------

\|void\| **_font_set_glyph_size**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`Vector2i\<class_Vector2i\>\`, glyph:
:ref:\`int\<class_int\>\`, gl_size: :ref:\`Vector2\<class_Vector2\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_glyph_size\>\`

Sets size of the glyph.

------------------------------------------------------------------------

\|void\| **_font_set_glyph_texture_idx**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`, texture_idx:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_glyph_texture_idx\>\`

Sets index of the cache texture containing the glyph.

------------------------------------------------------------------------

\|void\| **_font_set_glyph_uv_rect**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
glyph: :ref:\`int\<class_int\>\`, uv_rect:
:ref:\`Rect2\<class_Rect2\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_glyph_uv_rect\>\`

Sets rectangle in the cache texture containing the glyph.

------------------------------------------------------------------------

\|void\| **_font_set_hinting**(font_rid: :ref:\`RID\<class_RID\>\`,
hinting: :ref:\`Hinting\<enum_TextServer_Hinting\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_hinting\>\`

Sets font hinting mode. Used by dynamic fonts only.

------------------------------------------------------------------------

\|void\| **_font_set_keep_rounding_remainders**(font_rid:
:ref:\`RID\<class_RID\>\`, keep_rounding_remainders:
:ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_keep_rounding_remainders\>\`

Sets glyph position rounding behavior. If set to `true`{.docutils
.literal}, when aligning glyphs to the pixel boundaries rounding
remainders are accumulated to ensure more uniform glyph distribution.
This setting has no effect if subpixel positioning is enabled.

------------------------------------------------------------------------

\|void\| **_font_set_kerning**(font_rid: :ref:\`RID\<class_RID\>\`,
size: :ref:\`int\<class_int\>\`, glyph_pair:
:ref:\`Vector2i\<class_Vector2i\>\`, kerning:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_kerning\>\`

Sets kerning for the pair of glyphs.

------------------------------------------------------------------------

\|void\| **_font_set_language_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`,
supported: :ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_language_support_override\>\`

Adds override for
:ref:\`_font_is_language_supported()\<class_TextServerExtension_private_method__font_is_language_supported\>\`.

------------------------------------------------------------------------

\|void\| **_font_set_modulate_color_glyphs**(font_rid:
:ref:\`RID\<class_RID\>\`, modulate: :ref:\`bool\<class_bool\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_modulate_color_glyphs\>\`

If set to `true`{.docutils .literal}, color modulation is applied when
drawing colored glyphs, otherwise it\'s applied to the monochrome glyphs
only.

------------------------------------------------------------------------

\|void\| **_font_set_msdf_pixel_range**(font_rid:
:ref:\`RID\<class_RID\>\`, msdf_pixel_range: :ref:\`int\<class_int\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_msdf_pixel_range\>\`

Sets the width of the range around the shape between the minimum and
maximum representable signed distance.

------------------------------------------------------------------------

\|void\| **_font_set_msdf_size**(font_rid: :ref:\`RID\<class_RID\>\`,
msdf_size: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_msdf_size\>\`

Sets source font size used to generate MSDF textures.

------------------------------------------------------------------------

\|void\| **_font_set_multichannel_signed_distance_field**(font_rid:
:ref:\`RID\<class_RID\>\`, msdf: :ref:\`bool\<class_bool\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_multichannel_signed_distance_field\>\`

If set to `true`{.docutils .literal}, glyphs of all sizes are rendered
using single multichannel signed distance field generated from the
dynamic font vector data. MSDF rendering allows displaying the font at
any scaling factor without blurriness, and without incurring a CPU cost
when the font size changes (since the font no longer needs to be
rasterized on the CPU). As a downside, font hinting is not available
with MSDF. The lack of font hinting may result in less crisp and less
readable fonts at small sizes.

------------------------------------------------------------------------

\|void\| **_font_set_name**(font_rid: :ref:\`RID\<class_RID\>\`, name:
:ref:\`String\<class_String\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_name\>\`

Sets the font family name.

------------------------------------------------------------------------

\|void\| **_font_set_opentype_feature_overrides**(font_rid:
:ref:\`RID\<class_RID\>\`, overrides:
:ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_opentype_feature_overrides\>\`

Sets font OpenType feature set override.

------------------------------------------------------------------------

\|void\| **_font_set_oversampling**(font_rid:
:ref:\`RID\<class_RID\>\`, oversampling: :ref:\`float\<class_float\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_oversampling\>\`

If set to a positive value, overrides the oversampling factor of the
viewport this font is used in. See
:ref:\`Viewport.oversampling\<class_Viewport_property_oversampling\>\`.
This value doesn\'t override the `oversampling`{.docutils .literal}
parameter of `draw_*`{.docutils .literal} methods. Used by dynamic fonts
only.

------------------------------------------------------------------------

\|void\| **_font_set_scale**(font_rid: :ref:\`RID\<class_RID\>\`, size:
:ref:\`int\<class_int\>\`, scale: :ref:\`float\<class_float\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_scale\>\`

Sets scaling factor of the color bitmap font.

------------------------------------------------------------------------

\|void\| **_font_set_script_support_override**(font_rid:
:ref:\`RID\<class_RID\>\`, script: :ref:\`String\<class_String\>\`,
supported: :ref:\`bool\<class_bool\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_script_support_override\>\`

Adds override for
:ref:\`_font_is_script_supported()\<class_TextServerExtension_private_method__font_is_script_supported\>\`.

------------------------------------------------------------------------

\|void\| **_font_set_spacing**(font_rid: :ref:\`RID\<class_RID\>\`,
spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value:
:ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_spacing\>\`

Sets the spacing for `spacing`{.docutils .literal} to `value`{.docutils
.literal} in pixels (not relative to the font size).

------------------------------------------------------------------------

\|void\| **_font_set_stretch**(font_rid: :ref:\`RID\<class_RID\>\`,
stretch: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_stretch\>\`

Sets font stretch amount, compared to a normal width. A percentage value
between `50%`{.docutils .literal} and `200%`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **_font_set_style**(font_rid: :ref:\`RID\<class_RID\>\`,
style: \|bitfield\|\[:ref:\`FontStyle\<enum_TextServer_FontStyle\>\`\])
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_style\>\`

Sets the font style flags.

------------------------------------------------------------------------

\|void\| **_font_set_style_name**(font_rid: :ref:\`RID\<class_RID\>\`,
name_style: :ref:\`String\<class_String\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_style_name\>\`

Sets the font style name.

------------------------------------------------------------------------

\|void\| **_font_set_subpixel_positioning**(font_rid:
:ref:\`RID\<class_RID\>\`, subpixel_positioning:
:ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_subpixel_positioning\>\`

Sets font subpixel glyph positioning mode.

------------------------------------------------------------------------

\|void\| **_font_set_texture_image**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
texture_index: :ref:\`int\<class_int\>\`, image:
:ref:\`Image\<class_Image\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_texture_image\>\`

Sets font cache texture image data.

------------------------------------------------------------------------

\|void\| **_font_set_texture_offsets**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`,
texture_index: :ref:\`int\<class_int\>\`, offset:
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_texture_offsets\>\`

Sets array containing glyph packing data.

------------------------------------------------------------------------

\|void\| **_font_set_transform**(font_rid: :ref:\`RID\<class_RID\>\`,
transform: :ref:\`Transform2D\<class_Transform2D\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_transform\>\`

Sets 2D transform, applied to the font outlines, can be used for
slanting, flipping, and rotating glyphs.

------------------------------------------------------------------------

\|void\| **_font_set_underline_position**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`,
underline_position: :ref:\`float\<class_float\>\`) \|virtual\|
\|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_underline_position\>\`

Sets pixel offset of the underline below the baseline.

------------------------------------------------------------------------

\|void\| **_font_set_underline_thickness**(font_rid:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`,
underline_thickness: :ref:\`float\<class_float\>\`) \|virtual\|
\|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_underline_thickness\>\`

Sets thickness of the underline in pixels.

------------------------------------------------------------------------

\|void\| **_font_set_variation_coordinates**(font_rid:
:ref:\`RID\<class_RID\>\`, variation_coordinates:
:ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_variation_coordinates\>\`

Sets variation coordinates for the specified font cache entry.

------------------------------------------------------------------------

\|void\| **_font_set_weight**(font_rid: :ref:\`RID\<class_RID\>\`,
weight: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_set_weight\>\`

Sets weight (boldness) of the font. A value in the
[`100...999`{.docutils .literal}](.pre) range, normal font weight is
`400`{.docutils .literal}, bold font weight is `700`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**_font_supported_feature_list**(font_rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_supported_feature_list\>\`

Returns the dictionary of the supported OpenType features.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**_font_supported_variation_list**(font_rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__font_supported_variation_list\>\`

Returns the dictionary of the supported OpenType variation coordinates.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_format_number**(number:
:ref:\`String\<class_String\>\`, language:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__format_number\>\`

**Deprecated:** Use
:ref:\`TranslationServer.format_number()\<class_TranslationServer_method_format_number\>\`
instead.

Converts a number from Western Arabic (0..9) to the numeral system used
in the given `language`{.docutils .literal}.

If `language`{.docutils .literal} is an empty string, the active locale
will be used.

------------------------------------------------------------------------

\|void\| **_free_rid**(rid: :ref:\`RID\<class_RID\>\`) \|virtual\|
\|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__free_rid\>\`

Frees an object created by this :ref:\`TextServer\<class_TextServer\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_features**() \|virtual\| \|required\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__get_features\>\`

Returns text server features, see
:ref:\`Feature\<enum_TextServer_Feature\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_get_hex_code_box_size**(size:
:ref:\`int\<class_int\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__get_hex_code_box_size\>\`

Returns size of the replacement character (box with character
hexadecimal code that is drawn in place of invalid characters).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_name**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__get_name\>\`

Returns the name of the server interface.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**_get_support_data**() \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__get_support_data\>\`

Returns default TextServer database (e.g. ICU break iterators and
dictionaries).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_support_data_filename**()
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__get_support_data_filename\>\`

Returns default TextServer database (e.g. ICU break iterators and
dictionaries) filename.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_support_data_info**()
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__get_support_data_info\>\`

Returns TextServer database (e.g. ICU break iterators and dictionaries)
description.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_has**(rid: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__has\>\`

Returns `true`{.docutils .literal} if `rid`{.docutils .literal} is valid
resource owned by this text server.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_has_feature**(feature:
:ref:\`Feature\<enum_TextServer_Feature\>\`) \|virtual\| \|required\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__has_feature\>\`

Returns `true`{.docutils .literal} if the server supports a feature.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_is_confusable**(string:
:ref:\`String\<class_String\>\`, dict:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__is_confusable\>\`

Returns index of the first string in `dict`{.docutils .literal} which is
visually confusable with the `string`{.docutils .literal}, or
[`-1`{.docutils .literal}](.pre) if none is found.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_locale_right_to_left**(locale:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__is_locale_right_to_left\>\`

Returns `true`{.docutils .literal} if locale is right-to-left.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_locale_using_support_data**(locale:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__is_locale_using_support_data\>\`

Returns `true`{.docutils .literal} if the locale requires text server
support data for line/word breaking.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_valid_identifier**(string:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__is_valid_identifier\>\`

Returns `true`{.docutils .literal} if `string`{.docutils .literal} is a
valid identifier.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_valid_letter**(unicode:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__is_valid_letter\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_load_support_data**(filename:
:ref:\`String\<class_String\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__load_support_data\>\`

Loads optional TextServer database (e.g. ICU break iterators and
dictionaries).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_name_to_tag**(name:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__name_to_tag\>\`

Converts the given readable name of a feature, variation, script, or
language to an OpenType tag.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_parse_number**(number:
:ref:\`String\<class_String\>\`, language:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__parse_number\>\`

**Deprecated:** Use
:ref:\`TranslationServer.parse_number()\<class_TranslationServer_method_parse_number\>\`
instead.

Converts `number`{.docutils .literal} from the numeral system used in
the given `language`{.docutils .literal} to Western Arabic (0..9).

If `language`{.docutils .literal} is an empty string, the active locale
will be used.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector3i\<class_Vector3i\>\`\]
**_parse_structured_text**(parser_type:
:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`,
args: :ref:\`Array\<class_Array\>\`, text:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__parse_structured_text\>\`

Default implementation of the BiDi algorithm override function.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_percent_sign**(language:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__percent_sign\>\`

**Deprecated:** Use
:ref:\`TranslationServer.get_percent_sign()\<class_TranslationServer_method_get_percent_sign\>\`
instead.

Returns percent sign used in the given `language`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **_reference_oversampling_level**(oversampling:
:ref:\`float\<class_float\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__reference_oversampling_level\>\`

Increases the reference count of the specified oversampling level. This
method is called by :ref:\`Viewport\<class_Viewport\>\`, and should not
be used directly.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_save_support_data**(filename:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__save_support_data\>\`

Saves optional TextServer database (e.g. ICU break iterators and
dictionaries) to the file.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_get_run_count**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_run_count\>\`

Returns the number of uniform text runs in the buffer.

------------------------------------------------------------------------

:ref:\`Direction\<enum_TextServer_Direction\>\`
**_shaped_get_run_direction**(shaped: :ref:\`RID\<class_RID\>\`, index:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_run_direction\>\`

Returns the direction of the `index`{.docutils .literal} text run (in
visual order).

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_shaped_get_run_font_rid**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_run_font_rid\>\`

Returns the font RID of the `index`{.docutils .literal} text run (in
visual order).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_get_run_font_size**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_run_font_size\>\`

Returns the font size of the `index`{.docutils .literal} text run (in
visual order).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_shaped_get_run_language**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_run_language\>\`

Returns the language of the `index`{.docutils .literal} text run (in
visual order).

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **_shaped_get_run_object**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_run_object\>\`

Returns the embedded object of the `index`{.docutils .literal} text run
(in visual order).

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **_shaped_get_run_range**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_run_range\>\`

Returns the source text range of the `index`{.docutils .literal} text
run (in visual order).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_shaped_get_run_text**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_run_text\>\`

Returns the source text of the `index`{.docutils .literal} text run (in
visual order).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_get_span_count**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_span_count\>\`

Returns number of text spans added using
:ref:\`_shaped_text_add_string()\<class_TextServerExtension_private_method__shaped_text_add_string\>\`
or
:ref:\`_shaped_text_add_object()\<class_TextServerExtension_private_method__shaped_text_add_object\>\`.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\`
**_shaped_get_span_embedded_object**(shaped: :ref:\`RID\<class_RID\>\`,
index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_span_embedded_object\>\`

Returns text embedded object key.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **_shaped_get_span_meta**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_span_meta\>\`

Returns text span metadata.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **_shaped_get_span_object**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_span_object\>\`

Returns the text span embedded object key.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_shaped_get_span_text**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`) \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_span_text\>\`

Returns the text span source text.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_shaped_get_text**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_get_text\>\`

Returns the text buffer source text, including object replacement
characters.

------------------------------------------------------------------------

\|void\| **_shaped_set_span_update_font**(shaped:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`, fonts:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], size:
:ref:\`int\<class_int\>\`, opentype_features:
:ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_set_span_update_font\>\`

Changes text span font, font size, and OpenType features, without
changing the text.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_shaped_text_add_object**(shaped:
:ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`, size:
:ref:\`Vector2\<class_Vector2\>\`, inline_align:
:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`, length:
:ref:\`int\<class_int\>\`, baseline: :ref:\`float\<class_float\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_add_object\>\`

Adds inline object to the text buffer, `key`{.docutils .literal} must be
unique. In the text, object is represented as `length`{.docutils
.literal} object replacement characters.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_shaped_text_add_string**(shaped:
:ref:\`RID\<class_RID\>\`, text: :ref:\`String\<class_String\>\`, fonts:
:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\], size:
:ref:\`int\<class_int\>\`, opentype_features:
:ref:\`Dictionary\<class_Dictionary\>\`, language:
:ref:\`String\<class_String\>\`, meta:
:ref:\`Variant\<class_Variant\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_add_string\>\`

Adds text span and font to draw it to the text buffer.

------------------------------------------------------------------------

\|void\| **_shaped_text_clear**(shaped: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_clear\>\`

Clears text buffer (removes text and inline objects).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**_shaped_text_closest_character_pos**(shaped:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_closest_character_pos\>\`

Returns composite character position closest to the `pos`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **_shaped_text_draw**(shaped: :ref:\`RID\<class_RID\>\`,
canvas: :ref:\`RID\<class_RID\>\`, pos:
:ref:\`Vector2\<class_Vector2\>\`, clip_l:
:ref:\`float\<class_float\>\`, clip_r: :ref:\`float\<class_float\>\`,
color: :ref:\`Color\<class_Color\>\`, oversampling:
:ref:\`float\<class_float\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_draw\>\`

Draw shaped text into a canvas item at a given position, with
`color`{.docutils .literal}. `pos`{.docutils .literal} specifies the
leftmost point of the baseline (for horizontal layout) or topmost point
of the baseline (for vertical layout). If `oversampling`{.docutils
.literal} is greater than zero, it is used as font oversampling factor,
otherwise viewport oversampling settings are used.

------------------------------------------------------------------------

\|void\| **_shaped_text_draw_outline**(shaped:
:ref:\`RID\<class_RID\>\`, canvas: :ref:\`RID\<class_RID\>\`, pos:
:ref:\`Vector2\<class_Vector2\>\`, clip_l:
:ref:\`float\<class_float\>\`, clip_r: :ref:\`float\<class_float\>\`,
outline_size: :ref:\`int\<class_int\>\`, color:
:ref:\`Color\<class_Color\>\`, oversampling:
:ref:\`float\<class_float\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_draw_outline\>\`

Draw the outline of the shaped text into a canvas item at a given
position, with `color`{.docutils .literal}. `pos`{.docutils .literal}
specifies the leftmost point of the baseline (for horizontal layout) or
topmost point of the baseline (for vertical layout). If
`oversampling`{.docutils .literal} is greater than zero, it is used as
font oversampling factor, otherwise viewport oversampling settings are
used.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_shaped_text_duplicate**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_duplicate\>\`

Duplicates shaped text buffer.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_shaped_text_fit_to_width**(shaped:
:ref:\`RID\<class_RID\>\`, width: :ref:\`float\<class_float\>\`,
justification_flags:
\|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\])
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_fit_to_width\>\`

Adjusts text width to fit to specified width, returns new text width.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_shaped_text_get_ascent**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_ascent\>\`

Returns the text ascent (number of pixels above the baseline for
horizontal layout or to the left of baseline for vertical).

------------------------------------------------------------------------

\|void\| **_shaped_text_get_carets**(shaped: :ref:\`RID\<class_RID\>\`,
position: :ref:\`int\<class_int\>\`, caret: `CaretInfo*`{.docutils
.literal}) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_carets\>\`

Returns shapes of the carets corresponding to the character offset
`position`{.docutils .literal} in the text. Returned caret shape is 1
pixel wide rectangle.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_shaped_text_get_character_breaks**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_character_breaks\>\`

Returns array of the composite character boundaries.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_get_custom_ellipsis**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_custom_ellipsis\>\`

Returns ellipsis character used for text clipping.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**_shaped_text_get_custom_punctuation**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_custom_punctuation\>\`

Returns custom punctuation character list, used for word breaking. If
set to empty string, server defaults are used.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_shaped_text_get_descent**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_descent\>\`

Returns the text descent (number of pixels below the baseline for
horizontal layout or to the right of baseline for vertical).

------------------------------------------------------------------------

:ref:\`Direction\<enum_TextServer_Direction\>\`
**_shaped_text_get_direction**(shaped: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_direction\>\`

Returns direction of the text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**_shaped_text_get_dominant_direction_in_range**(shaped:
:ref:\`RID\<class_RID\>\`, start: :ref:\`int\<class_int\>\`, end:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_dominant_direction_in_range\>\`

Returns dominant direction of in the range of text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**_shaped_text_get_ellipsis_glyph_count**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_ellipsis_glyph_count\>\`

Returns number of glyphs in the ellipsis.

------------------------------------------------------------------------

`const Glyph*`{.docutils .literal}
**_shaped_text_get_ellipsis_glyphs**(shaped: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_ellipsis_glyphs\>\`

Returns array of the glyphs in the ellipsis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_get_ellipsis_pos**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_ellipsis_pos\>\`

Returns position of the ellipsis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_get_glyph_count**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_glyph_count\>\`

Returns number of glyphs in the buffer.

------------------------------------------------------------------------

`const Glyph*`{.docutils .literal} **_shaped_text_get_glyphs**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_glyphs\>\`

Returns an array of glyphs in the visual order.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**_shaped_text_get_grapheme_bounds**(shaped: :ref:\`RID\<class_RID\>\`,
pos: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_grapheme_bounds\>\`

Returns composite character\'s bounds as offsets from the start of the
line.

------------------------------------------------------------------------

:ref:\`Direction\<enum_TextServer_Direction\>\`
**_shaped_text_get_inferred_direction**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_inferred_direction\>\`

Returns direction of the text, inferred by the BiDi algorithm.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_shaped_text_get_line_breaks**(shaped: :ref:\`RID\<class_RID\>\`,
width: :ref:\`float\<class_float\>\`, start: :ref:\`int\<class_int\>\`,
break_flags:
\|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\])
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_line_breaks\>\`

Breaks text to the lines and returns character ranges for each line.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_shaped_text_get_line_breaks_adv**(shaped: :ref:\`RID\<class_RID\>\`,
width: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`, start:
:ref:\`int\<class_int\>\`, once: :ref:\`bool\<class_bool\>\`,
break_flags:
\|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\])
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_line_breaks_adv\>\`

Breaks text to the lines and columns. Returns character ranges for each
segment.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_get_object_glyph**(shaped:
:ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_object_glyph\>\`

Returns the glyph index of the inline object.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\`
**_shaped_text_get_object_range**(shaped: :ref:\`RID\<class_RID\>\`,
key: :ref:\`Variant\<class_Variant\>\`) \|virtual\| \|required\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_object_range\>\`

Returns the character range of the inline object.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **_shaped_text_get_object_rect**(shaped:
:ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_object_rect\>\`

Returns bounding rectangle of the inline object.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **_shaped_text_get_objects**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_objects\>\`

Returns array of inline objects.

------------------------------------------------------------------------

:ref:\`Orientation\<enum_TextServer_Orientation\>\`
**_shaped_text_get_orientation**(shaped: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_orientation\>\`

Returns text orientation.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_shaped_text_get_parent**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_parent\>\`

Returns the parent buffer from which the substring originates.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**_shaped_text_get_preserve_control**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_preserve_control\>\`

Returns `true`{.docutils .literal} if text buffer is configured to
display control characters.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**_shaped_text_get_preserve_invalid**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_preserve_invalid\>\`

Returns `true`{.docutils .literal} if text buffer is configured to
display hexadecimal codes in place of invalid characters.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **_shaped_text_get_range**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_range\>\`

Returns substring buffer character range in the parent buffer.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**_shaped_text_get_selection**(shaped: :ref:\`RID\<class_RID\>\`,
start: :ref:\`int\<class_int\>\`, end: :ref:\`int\<class_int\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_selection\>\`

Returns selection rectangles for the specified character range.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_shaped_text_get_size**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_size\>\`

Returns size of the text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_get_spacing**(shaped:
:ref:\`RID\<class_RID\>\`, spacing:
:ref:\`SpacingType\<enum_TextServer_SpacingType\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_spacing\>\`

Returns extra spacing added between glyphs or lines in pixels.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_get_trim_pos**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_trim_pos\>\`

Returns the position of the overrun trim.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**_shaped_text_get_underline_position**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_underline_position\>\`

Returns pixel offset of the underline below the baseline.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**_shaped_text_get_underline_thickness**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_underline_thickness\>\`

Returns thickness of the underline.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_shaped_text_get_width**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_width\>\`

Returns width (for horizontal layout) or height (for vertical) of the
text.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_shaped_text_get_word_breaks**(shaped: :ref:\`RID\<class_RID\>\`,
grapheme_flags:
\|bitfield\|\[:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`\],
skip_grapheme_flags:
\|bitfield\|\[:ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`\])
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_get_word_breaks\>\`

Breaks text into words and returns array of character ranges. Use
`grapheme_flags`{.docutils .literal} to set what characters are used for
breaking.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_shaped_text_has_object**(shaped:
:ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_has_object\>\`

Returns `true`{.docutils .literal} if an object with `key`{.docutils
.literal} is embedded in this shaped text buffer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_hit_test_grapheme**(shaped:
:ref:\`RID\<class_RID\>\`, coord: :ref:\`float\<class_float\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_hit_test_grapheme\>\`

Returns grapheme index at the specified pixel offset at the baseline, or
[`-1`{.docutils .literal}](.pre) if none is found.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_hit_test_position**(shaped:
:ref:\`RID\<class_RID\>\`, coord: :ref:\`float\<class_float\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_hit_test_position\>\`

Returns caret character offset at the specified pixel offset at the
baseline. This function always returns a valid position.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_shaped_text_is_ready**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_is_ready\>\`

Returns `true`{.docutils .literal} if buffer is successfully shaped.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_next_character_pos**(shaped:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_next_character_pos\>\`

Returns composite character end position closest to the `pos`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_next_grapheme_pos**(shaped:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_next_grapheme_pos\>\`

Returns grapheme end position closest to the `pos`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **_shaped_text_overrun_trim_to_width**(shaped:
:ref:\`RID\<class_RID\>\`, width: :ref:\`float\<class_float\>\`,
trim_flags:
\|bitfield\|\[:ref:\`TextOverrunFlag\<enum_TextServer_TextOverrunFlag\>\`\])
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_overrun_trim_to_width\>\`

Trims text if it exceeds the given width.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_prev_character_pos**(shaped:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_prev_character_pos\>\`

Returns composite character start position closest to the
`pos`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_shaped_text_prev_grapheme_pos**(shaped:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_prev_grapheme_pos\>\`

Returns grapheme start position closest to the `pos`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_shaped_text_resize_object**(shaped:
:ref:\`RID\<class_RID\>\`, key: :ref:\`Variant\<class_Variant\>\`, size:
:ref:\`Vector2\<class_Vector2\>\`, inline_align:
:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`,
baseline: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_resize_object\>\`

Sets new size and alignment of embedded object.

------------------------------------------------------------------------

\|void\| **_shaped_text_set_bidi_override**(shaped:
:ref:\`RID\<class_RID\>\`, override: :ref:\`Array\<class_Array\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_set_bidi_override\>\`

Overrides BiDi for the structured text.

------------------------------------------------------------------------

\|void\| **_shaped_text_set_custom_ellipsis**(shaped:
:ref:\`RID\<class_RID\>\`, char: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_set_custom_ellipsis\>\`

Sets ellipsis character used for text clipping.

------------------------------------------------------------------------

\|void\| **_shaped_text_set_custom_punctuation**(shaped:
:ref:\`RID\<class_RID\>\`, punct: :ref:\`String\<class_String\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_set_custom_punctuation\>\`

Sets custom punctuation character list, used for word breaking. If set
to empty string, server defaults are used.

------------------------------------------------------------------------

\|void\| **_shaped_text_set_direction**(shaped:
:ref:\`RID\<class_RID\>\`, direction:
:ref:\`Direction\<enum_TextServer_Direction\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_set_direction\>\`

Sets desired text direction. If set to
:ref:\`TextServer.DIRECTION_AUTO\<class_TextServer_constant_DIRECTION_AUTO\>\`,
direction will be detected based on the buffer contents and current
locale.

------------------------------------------------------------------------

\|void\| **_shaped_text_set_orientation**(shaped:
:ref:\`RID\<class_RID\>\`, orientation:
:ref:\`Orientation\<enum_TextServer_Orientation\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_set_orientation\>\`

Sets desired text orientation.

------------------------------------------------------------------------

\|void\| **_shaped_text_set_preserve_control**(shaped:
:ref:\`RID\<class_RID\>\`, enabled: :ref:\`bool\<class_bool\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_set_preserve_control\>\`

If set to `true`{.docutils .literal} text buffer will display control
characters.

------------------------------------------------------------------------

\|void\| **_shaped_text_set_preserve_invalid**(shaped:
:ref:\`RID\<class_RID\>\`, enabled: :ref:\`bool\<class_bool\>\`)
\|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_set_preserve_invalid\>\`

If set to `true`{.docutils .literal} text buffer will display invalid
characters as hexadecimal codes, otherwise nothing is displayed.

------------------------------------------------------------------------

\|void\| **_shaped_text_set_spacing**(shaped:
:ref:\`RID\<class_RID\>\`, spacing:
:ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value:
:ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_set_spacing\>\`

Sets extra spacing added between glyphs or lines in pixels.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_shaped_text_shape**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_shape\>\`

Shapes buffer if it\'s not shaped. Returns `true`{.docutils .literal} if
the string is shaped successfully.

------------------------------------------------------------------------

`const Glyph*`{.docutils .literal}
**_shaped_text_sort_logical**(shaped: :ref:\`RID\<class_RID\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_sort_logical\>\`

Returns text glyphs in the logical order.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_shaped_text_substr**(shaped:
:ref:\`RID\<class_RID\>\`, start: :ref:\`int\<class_int\>\`, length:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_substr\>\`

Returns text buffer for the substring of the text in the
`shaped`{.docutils .literal} text buffer (including inline objects).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_shaped_text_tab_align**(shaped:
:ref:\`RID\<class_RID\>\`, tab_stops:
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_tab_align\>\`

Aligns shaped text to the given tab-stops.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_shaped_text_update_breaks**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_update_breaks\>\`

Updates break points in the shaped text. This method is called by
default implementation of text breaking functions.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**_shaped_text_update_justification_ops**(shaped:
:ref:\`RID\<class_RID\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__shaped_text_update_justification_ops\>\`

Updates justification points in the shaped text. This method is called
by default implementation of text justification functions.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_spoof_check**(string:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__spoof_check\>\`

Returns `true`{.docutils .literal} if `string`{.docutils .literal} is
likely to be an attempt at confusing the reader.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_string_get_character_breaks**(string:
:ref:\`String\<class_String\>\`, language:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__string_get_character_breaks\>\`

Returns array of the composite character boundaries.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**_string_get_word_breaks**(string: :ref:\`String\<class_String\>\`,
language: :ref:\`String\<class_String\>\`, chars_per_line:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__string_get_word_breaks\>\`

Returns an array of the word break boundaries. Elements in the returned
array are the offsets of the start and end of words. Therefore the
length of the array is always even.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_string_to_lower**(string:
:ref:\`String\<class_String\>\`, language:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__string_to_lower\>\`

Returns the string converted to `lowercase`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_string_to_title**(string:
:ref:\`String\<class_String\>\`, language:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__string_to_title\>\`

Returns the string converted to `Title Case`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_string_to_upper**(string:
:ref:\`String\<class_String\>\`, language:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__string_to_upper\>\`

Returns the string converted to `UPPERCASE`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_strip_diacritics**(string:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__strip_diacritics\>\`

Strips diacritics from the string.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_tag_to_name**(tag:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_TextServerExtension_private_method__tag_to_name\>\`

Converts the given OpenType tag to the readable name of a feature,
variation, script, or language.

------------------------------------------------------------------------

\|void\| **_unreference_oversampling_level**(oversampling:
:ref:\`float\<class_float\>\`) \|virtual\|
:ref:\`🔗\<class_TextServerExtension_private_method__unreference_oversampling_level\>\`

Decreases the reference count of the specified oversampling level, and
frees the font cache for oversampling level when the reference count
reaches zero. This method is called by
:ref:\`Viewport\<class_Viewport\>\`, and should not be used directly.
::::
:::::::
::::::::

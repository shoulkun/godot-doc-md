::::::::::::::::::::: document
+-----------+-----------+
| article_outdated:     |
+-----------+-----------+
|           | True      |
+-----------+-----------+

:::::::::::::::::::: {#default-editor-shortcuts .section}
[]{#doc-default-key-mapping}

# Default editor shortcuts

Many Godot editor functions can be executed with keyboard shortcuts.
This page lists functions which have associated shortcuts by default,
but many others are available for customization in editor settings as
well. To change keys associated with these and other actions navigate to
**Editor \> Editor Settings \> Shortcuts**.

While some actions are universal, a lot of shortcuts are specific to
individual tools. For this reason it is possible for some key
combinations to be assigned to more than one function. The correct
action will be performed depending on the context.

::: {.admonition .note}
Note

While Windows and Linux builds of the editor share most of the default
settings, some shortcuts may differ for macOS version. This is done for
better integration of the editor into macOS ecosystem. Users fluent with
standard shortcuts on that OS should find Godot Editor\'s default key
mapping intuitive.
:::

::: {#general-editor-actions .section}
## General editor actions

  ---------------------------------------------------------------------------------------------
  Action name   Windows, Linux     macOS             Editor setting
  ------------- ------------------ ----------------- ------------------------------------------
  Open 2D       :kbd:\`Ctrl + F1\` :kbd:\`Cmd +      `editor/editor_2d`{.docutils .literal}
  Workspace                        Ctrl + 1\`        

  Open 3D       :kbd:\`Ctrl + F2\` :kbd:\`Cmd +      `editor/editor_3d`{.docutils .literal}
  Workspace                        Ctrl + 2\`        

  Open Script   :kbd:\`Ctrl + F3\` :kbd:\`Cmd +      `editor/editor_script`{.docutils .literal}
  Editor                           Ctrl + 3\`        

  Search Help   :kbd:\`F1\`        :kbd:\`Opt +      `editor/editor_help`{.docutils .literal}
                                   Space\`           

  Distraction   :kbd:\`Ctrl +      :kbd:\`Cmd +      `editor/distraction_free_mode`{.docutils
  Free Mode     Shift + F11\`      Shift + D\`       .literal}

  Next Scene    :kbd:\`Ctrl +      :kbd:\`Ctrl +     `editor/next_tab`{.docutils .literal}
  Tab           Tab\`              Tab\`             

  Previous      :kbd:\`Ctrl +      :kbd:\`Ctrl +     `editor/prev_tab`{.docutils .literal}
  Scene Tab     Shift + Tab\`      Shift + Tab\`     

  Filter Files  :kbd:\`Ctrl +      :kbd:\`Opt +      `editor/filter_files`{.docutils .literal}
                Alt + P\`          Cmd + P\`         

  Open Scene    :kbd:\`Ctrl + O\`  :kbd:\`Cmd + O\`  `editor/open_scene`{.docutils .literal}

  Close Scene   :kbd:\`Ctrl +      :kbd:\`Cmd + W\`  `editor/close_scene`{.docutils .literal}
                Shift + W\`                          

  Reopen Closed :kbd:\`Ctrl +      :kbd:\`Cmd +      `editor/reopen_closed_scene`{.docutils
  Scene         Shift + T\`        Shift + T\`       .literal}

  Save Scene    :kbd:\`Ctrl + S\`  :kbd:\`Cmd + S\`  `editor/save_scene`{.docutils .literal}

  Save Scene As :kbd:\`Ctrl +      :kbd:\`Cmd +      `editor/save_scene_as`{.docutils .literal}
                Shift + S\`        Shift + S\`       

  Save All      :kbd:\`Ctrl +      :kbd:\`Cmd +      `editor/save_all_scenes`{.docutils
  Scenes        Shift + Alt + S\`  Shift + Opt + S\` .literal}

  Quick Open    :kbd:\`Shift +     :kbd:\`Cmd +      `editor/quick_open`{.docutils .literal}
                Alt + O\`          Ctrl + O\`        

  Quick Open    :kbd:\`Ctrl +      :kbd:\`Cmd +      `editor/quick_open_scene`{.docutils
  Scene         Shift + O\`        Shift + O\`       .literal}

  Quick Open    :kbd:\`Ctrl +      :kbd:\`Opt +      `editor/quick_open_script`{.docutils
  Script        Alt + O\`          Cmd + O\`         .literal}

  Undo          :kbd:\`Ctrl + Z\`  :kbd:\`Cmd + Z\`  `editor/undo`{.docutils .literal}

  Redo          :kbd:\`Ctrl +      :kbd:\`Cmd +      `editor/redo`{.docutils .literal}
                Shift + Z\`        Shift + Z\`       

  Quit          :kbd:\`Ctrl + Q\`  :kbd:\`Cmd + Q\`  `editor/file_quit`{.docutils .literal}

  Quit to       :kbd:\`Ctrl +      :kbd:\`Shift +    `editor/quit_to_project_list`{.docutils
  Project List  Shift + Q\`        Opt + Q\`         .literal}

  Take          :kbd:\`Ctrl +      :kbd:\`Cmd +      `editor/take_screenshot`{.docutils
  Screenshot    F12\`              F12\`             .literal}

  Toggle        :kbd:\`Shift +     :kbd:\`Cmd +      `editor/fullscreen_mode`{.docutils
  Fullscreen    F11\`              Ctrl + F\`        .literal}

  Play          :kbd:\`F5\`        :kbd:\`Cmd + B\`  `editor/play`{.docutils .literal}

  Pause Scene   :kbd:\`F7\`        :kbd:\`Cmd +      `editor/pause_scene`{.docutils .literal}
                                   Ctrl + Y\`        

  Stop          :kbd:\`F8\`        :kbd:\`Cmd + .\`  `editor/stop`{.docutils .literal}

  Play Scene    :kbd:\`F6\`        :kbd:\`Cmd + R\`  `editor/play_scene`{.docutils .literal}

  Play Custom   :kbd:\`Ctrl +      :kbd:\`Cmd +      `editor/play_custom_scene`{.docutils
  Scene         Shift + F5\`       Shift + R\`       .literal}

  Expand Bottom :kbd:\`Shift +     :kbd:\`Shift +    `editor/bottom_panel_expand`{.docutils
  Panel         F12\`              F12\`             .literal}

  Command       :kbd:\`Ctrl +      :kbd:\`Cmd +      `editor/command_palette`{.docutils
  Palette       Shift + P\`        Shift + P\`       .literal}
  ---------------------------------------------------------------------------------------------
:::

::: {#bottom-panels .section}
## Bottom panels

Only bottom panels that are always available have a default shortcut
assigned. Others must be manually bound in the Editor Settings if
desired.

  ------------------------------------------------------------------------------------------------------------------
  Action name          Windows, Linux  macOS           Editor setting
  -------------------- --------------- --------------- -------------------------------------------------------------
  Toggle Last Opened   :kbd:\`Ctrl +   :kbd:\`Ctrl +   `editor/toggle_last_opened_bottom_panel`{.docutils .literal}
  Panel                J\`             J\`             

  Toggle Animation     :kbd:\`Alt +    :kbd:\`Alt +    `bottom_panels/toggle_animation_bottom_panel`{.docutils
  Bottom Panel         N\`             N\`             .literal}

  Toggle Audio Bottom  :kbd:\`Alt +    :kbd:\`Alt +    `bottom_panels/toggle_audio_bottom_panel`{.docutils .literal}
  Panel                A\`             A\`             

  Toggle Debugger      :kbd:\`Alt +    :kbd:\`Alt +    `bottom_panels/toggle_debugger_bottom_panel`{.docutils
  Bottom Panel         D\`             D\`             .literal}

  Toggle FileSystem    :kbd:\`Alt +    :kbd:\`Alt +    `bottom_panels/toggle_filesystem_bottom_panel`{.docutils
  Bottom Panel         F\`             F\`             .literal}

  Toggle Output Bottom :kbd:\`Alt +    :kbd:\`Alt +    `bottom_panels/toggle_output_bottom_panel`{.docutils
  Panel                O\`             O\`             .literal}

  Toggle Shader Editor :kbd:\`Alt +    :kbd:\`Alt +    `bottom_panels/toggle_shader_editor_bottom_panel`{.docutils
  Bottom Panel         S\`             S\`             .literal}
  ------------------------------------------------------------------------------------------------------------------
:::

::: {#d-canvasitem-editor .section}
## 2D / CanvasItem editor

  ------------------------------------------------------------------------------------------------------------------
  Action name     Windows, Linux   macOS            Editor setting
  --------------- ---------------- ---------------- ----------------------------------------------------------------
  Zoom In         :kbd:\`Ctrl +    :kbd:\`Cmd + =\` `canvas_item_editor/zoom_plus`{.docutils .literal}
                  =\`                               

  Zoom Out        :kbd:\`Ctrl +    :kbd:\`Cmd + -\` `canvas_item_editor/zoom_minus`{.docutils .literal}
                  -\`                               

  Zoom Reset      :kbd:\`Ctrl +    :kbd:\`Cmd + 0\` `canvas_item_editor/zoom_reset`{.docutils .literal}
                  0\`                               

  Pan View        :kbd:\`Space\`   :kbd:\`Space\`   `canvas_item_editor/pan_view`{.docutils .literal}

  Select Mode     :kbd:\`Q\`       :kbd:\`Q\`       `canvas_item_editor/select_mode`{.docutils .literal}

  Move Mode       :kbd:\`W\`       :kbd:\`W\`       `canvas_item_editor/move_mode`{.docutils .literal}

  Rotate Mode     :kbd:\`E\`       :kbd:\`E\`       `canvas_item_editor/rotate_mode`{.docutils .literal}

  Scale Mode      :kbd:\`S\`       :kbd:\`S\`       `canvas_item_editor/scale_mode`{.docutils .literal}

  Ruler Mode      :kbd:\`R\`       :kbd:\`R\`       `canvas_item_editor/ruler_mode`{.docutils .literal}

  Use Smart Snap  :kbd:\`Shift +   :kbd:\`Shift +   `canvas_item_editor/use_smart_snap`{.docutils .literal}
                  S\`              S\`              

  Use Grid Snap   :kbd:\`Shift +   :kbd:\`Shift +   `canvas_item_editor/use_grid_snap`{.docutils .literal}
                  G\`              G\`              

  Multiply grid   :kbd:\`Num \*\`  :kbd:\`Num \*\`  `canvas_item_editor/multiply_grid_step`{.docutils .literal}
  step by 2                                         

  Divide grid     :kbd:\`Num /\`   :kbd:\`Num /\`   `canvas_item_editor/divide_grid_step`{.docutils .literal}
  step by 2                                         

  Always Show     :kbd:\`G\`       :kbd:\`G\`       `canvas_item_editor/show_grid`{.docutils .literal}
  Grid                                              

  Show Helpers    :kbd:\`H\`       :kbd:\`H\`       `canvas_item_editor/show_helpers`{.docutils .literal}

  Show Guides     :kbd:\`Y\`       :kbd:\`Y\`       `canvas_item_editor/show_guides`{.docutils .literal}

  Center          :kbd:\`F\`       :kbd:\`F\`       `canvas_item_editor/center_selection`{.docutils .literal}
  Selection                                         

  Frame Selection :kbd:\`Shift +   :kbd:\`Shift +   `canvas_item_editor/frame_selection`{.docutils .literal}
                  F\`              F\`              

  Preview Canvas  :kbd:\`Ctrl +    :kbd:\`Cmd +     `canvas_item_editor/preview_canvas_scale`{.docutils .literal}
  Scale           Shift + P\`      Shift + P\`      

  Insert Key      :kbd:\`Ins\`     :kbd:\`Ins\`     `canvas_item_editor/anim_insert_key`{.docutils .literal}

  Insert Key      :kbd:\`Ctrl +    :kbd:\`Cmd +     `canvas_item_editor/anim_insert_key_existing_tracks`{.docutils
  (Existing       Ins\`            Ins\`            .literal}
  Tracks)                                           

  Make Custom     :kbd:\`Ctrl +    :kbd:\`Cmd +     `canvas_item_editor/skeleton_make_bones`{.docutils .literal}
  Bones from      Shift + B\`      Shift + B\`      
  Nodes                                             

  Clear Pose      :kbd:\`Shift +   :kbd:\`Shift +   `canvas_item_editor/anim_clear_pose`{.docutils .literal}
                  K\`              K\`              
  ------------------------------------------------------------------------------------------------------------------
:::

::: {#d-spatial-editor .section}
[]{#doc-default-key-mapping-shortcuts-spatial-editor}

## 3D / Spatial editor

  -----------------------------------------------------------------------------------------------------------------------
  Action name              Windows, Linux    macOS             Editor setting
  ------------------------ ----------------- ----------------- ----------------------------------------------------------
  Toggle Freelook          :kbd:\`Shift +    :kbd:\`Shift +    `spatial_editor/freelook_toggle`{.docutils .literal}
                           F\`               F\`               

  Freelook Left            :kbd:\`A\`        :kbd:\`A\`        `spatial_editor/freelook_left`{.docutils .literal}

  Freelook Right           :kbd:\`D\`        :kbd:\`D\`        `spatial_editor/freelook_right`{.docutils .literal}

  Freelook Forward         :kbd:\`W\`        :kbd:\`W\`        `spatial_editor/freelook_forward`{.docutils .literal}

  Freelook Backwards       :kbd:\`S\`        :kbd:\`S\`        `spatial_editor/freelook_backwards`{.docutils .literal}

  Freelook Up              :kbd:\`E\`        :kbd:\`E\`        `spatial_editor/freelook_up`{.docutils .literal}

  Freelook Down            :kbd:\`Q\`        :kbd:\`Q\`        `spatial_editor/freelook_down`{.docutils .literal}

  Freelook Speed Modifier  :kbd:\`Shift\`    :kbd:\`Shift\`    `spatial_editor/freelook_speed_modifier`{.docutils
                                                               .literal}

  Freelook Slow Modifier   :kbd:\`Alt\`      :kbd:\`Opt\`      `spatial_editor/freelook_slow_modifier`{.docutils
                                                               .literal}

  Select Mode              :kbd:\`Q\`        :kbd:\`Q\`        `spatial_editor/tool_select`{.docutils .literal}

  Move Mode                :kbd:\`W\`        :kbd:\`W\`        `spatial_editor/tool_move`{.docutils .literal}

  Rotate Mode              :kbd:\`E\`        :kbd:\`E\`        `spatial_editor/tool_rotate`{.docutils .literal}

  Scale Mode               :kbd:\`R\`        :kbd:\`R\`        `spatial_editor/tool_scale`{.docutils .literal}

  Use Local Space          :kbd:\`T\`        :kbd:\`T\`        `spatial_editor/local_coords`{.docutils .literal}

  Use Snap                 :kbd:\`Y\`        :kbd:\`Y\`        `spatial_editor/snap`{.docutils .literal}

  Snap Object to Floor     :kbd:\`PgDown\`   :kbd:\`PgDown\`   `spatial_editor/snap_to_floor`{.docutils .literal}

  Top View                 :kbd:\`Num 7\`    :kbd:\`Num 7\`    `spatial_editor/top_view`{.docutils .literal}

  Bottom View              :kbd:\`Alt + Num  :kbd:\`Opt + Num  `spatial_editor/bottom_view`{.docutils .literal}
                           7\`               7\`               

  Front View               :kbd:\`Num 1\`    :kbd:\`Num 1\`    `spatial_editor/front_view`{.docutils .literal}

  Rear View                :kbd:\`Alt + Num  :kbd:\`Opt + Num  `spatial_editor/rear_view`{.docutils .literal}
                           1\`               1\`               

  Right View               :kbd:\`Num 3\`    :kbd:\`Num 3\`    `spatial_editor/right_view`{.docutils .literal}

  Left View                :kbd:\`Alt + Num  :kbd:\`Opt + Num  `spatial_editor/left_view`{.docutils .literal}
                           3\`               3\`               

  Switch                   :kbd:\`Num 5\`    :kbd:\`Num 5\`    `spatial_editor/switch_perspective_orthogonal`{.docutils
  Perspective/Orthogonal                                       .literal}
  View                                                         

  Insert Animation Key     :kbd:\`K\`        :kbd:\`K\`        `spatial_editor/insert_anim_key`{.docutils .literal}

  Focus Origin             :kbd:\`O\`        :kbd:\`O\`        `spatial_editor/focus_origin`{.docutils .literal}

  Focus Selection          :kbd:\`F\`        :kbd:\`F\`        `spatial_editor/focus_selection`{.docutils .literal}

  Align Transform with     :kbd:\`Ctrl +     :kbd:\`Opt +      `spatial_editor/align_transform_with_view`{.docutils
  View                     Alt + M\`         Cmd + M\`         .literal}

  Align Rotation with View :kbd:\`Ctrl +     :kbd:\`Opt +      `spatial_editor/align_rotation_with_view`{.docutils
                           Alt + F\`         Cmd + F\`         .literal}

  1 Viewport               :kbd:\`Ctrl + 1\` :kbd:\`Cmd + 1\`  `spatial_editor/1_viewport`{.docutils .literal}

  2 Viewports              :kbd:\`Ctrl + 2\` :kbd:\`Cmd + 2\`  `spatial_editor/2_viewports`{.docutils .literal}

  2 Viewports (Alt)        :kbd:\`Ctrl +     :kbd:\`Opt +      `spatial_editor/2_viewports_alt`{.docutils .literal}
                           Alt + 2\`         Cmd + 2\`         

  3 Viewports              :kbd:\`Ctrl + 3\` :kbd:\`Cmd + 3\`  `spatial_editor/3_viewports`{.docutils .literal}

  3 Viewports (Alt)        :kbd:\`Ctrl +     :kbd:\`Opt +      `spatial_editor/3_viewports_alt`{.docutils .literal}
                           Alt + 3\`         Cmd + 3\`         

  4 Viewports              :kbd:\`Ctrl + 4\` :kbd:\`Cmd + 4\`  `spatial_editor/4_viewports`{.docutils .literal}
  -----------------------------------------------------------------------------------------------------------------------
:::

::: {#text-editor .section}
[]{#doc-default-key-mapping-shortcuts-text-editor}

## Text editor

  --------------------------------------------------------------------------------------------------------------
  Action name   Windows, Linux   macOS            Editor setting
  ------------- ---------------- ---------------- --------------------------------------------------------------
  Cut           :kbd:\`Ctrl +    :kbd:\`Cmd + X\` `script_text_editor/cut`{.docutils .literal}
                X\`                               

  Copy          :kbd:\`Ctrl +    :kbd:\`Cmd + C\` `script_text_editor/copy`{.docutils .literal}
                C\`                               

  Paste         :kbd:\`Ctrl +    :kbd:\`Cmd + V\` `script_text_editor/paste`{.docutils .literal}
                V\`                               

  Select All    :kbd:\`Ctrl +    :kbd:\`Cmd + A\` `script_text_editor/select_all`{.docutils .literal}
                A\`                               

  Find          :kbd:\`Ctrl +    :kbd:\`Cmd + F\` `script_text_editor/find`{.docutils .literal}
                F\`                               

  Find Next     :kbd:\`F3\`      :kbd:\`Cmd + G\` `script_text_editor/find_next`{.docutils .literal}

  Find Previous :kbd:\`Shift +   :kbd:\`Cmd +     `script_text_editor/find_previous`{.docutils .literal}
                F3\`             Shift + G\`      

  Find in Files :kbd:\`Ctrl +    :kbd:\`Cmd +     `script_text_editor/find_in_files`{.docutils .literal}
                Shift + F\`      Shift + F\`      

  Replace       :kbd:\`Ctrl +    :kbd:\`Opt +     `script_text_editor/replace`{.docutils .literal}
                R\`              Cmd + F\`        

  Replace in    :kbd:\`Ctrl +    :kbd:\`Cmd +     `script_text_editor/replace_in_files`{.docutils .literal}
  Files         Shift + R\`      Shift + R\`      

  Undo          :kbd:\`Ctrl +    :kbd:\`Cmd + Z\` `script_text_editor/undo`{.docutils .literal}
                Z\`                               

  Redo          :kbd:\`Ctrl +    :kbd:\`Cmd + Y\` `script_text_editor/redo`{.docutils .literal}
                Y\`                               

  Move Up       :kbd:\`Alt + Up  :kbd:\`Opt + Up  `script_text_editor/move_up`{.docutils .literal}
                Arrow\`          Arrow\`          

  Move Down     :kbd:\`Alt +     :kbd:\`Opt +     `script_text_editor/move_down`{.docutils .literal}
                Down Arrow\`     Down Arrow\`     

  Delete Line   :kbd:\`Ctrl +    :kbd:\`Cmd +     `script_text_editor/delete_line`{.docutils .literal}
                Shift + K\`      Shift + K\`      

  Toggle        :kbd:\`Ctrl +    :kbd:\`Cmd + K\` `script_text_editor/toggle_comment`{.docutils .literal}
  Comment       K\`                               

  Fold/Unfold   :kbd:\`Alt + F\` :kbd:\`Ctrl +    `script_text_editor/toggle_fold_line`{.docutils .literal}
  Line                           Cmd + F\`        

  Duplicate     :kbd:\`Ctrl +    :kbd:\`Cmd +     `script_text_editor/duplicate_lines`{.docutils .literal}
  Lines         Alt + Down       Shift + Down     
                Arrow\`          Arrow\`          

  Duplicate     :kbd:\`Ctrl +    :kbd:\`Cmd +     `script_text_editor/duplicate_selection`{.docutils .literal}
  Selection     Shift + D\`      Shift + C\`      

  Select Down   :kbd:\`Ctrl +    :kbd:\`Shift +   `common/ui_text_caret_add_below`{.docutils .literal}
                Shift + Down     Opt + Down       
                Arrow\`          Arrow\`          

  Select Up     :kbd:\`Ctrl +    :kbd:\`Shift +   `common/ui_text_caret_add_above`{.docutils .literal}
                Shift + Up       Opt + Up Arrow\` 
                Arrow\`                           

  Select Next   :kbd:\`Ctrl +    :kbd:\`Cmd + D\` `common/ui_text_add_selection_for_next_occurrence`{.docutils
  Occurrence    D\`                               .literal}

  Complete      :kbd:\`Ctrl +    :kbd:\`Ctrl +    `script_text_editor/complete_symbol`{.docutils .literal}
  Symbol        Space\`          Space\`          

  Evaluate      :kbd:\`Ctrl +    :kbd:\`Cmd +     `script_text_editor/evaluate_selection`{.docutils .literal}
  Selection     Shift + E\`      Shift + E\`      

  Trim Trailing :kbd:\`Ctrl +    :kbd:\`Opt +     `script_text_editor/trim_trailing_whitespace`{.docutils
  Whitespace    Alt + T\`        Cmd + T\`        .literal}

  Uppercase     :kbd:\`Shift +   :kbd:\`Shift +   `script_text_editor/convert_to_uppercase`{.docutils .literal}
                F4\`             F4\`             

  Lowercase     :kbd:\`Shift +   :kbd:\`Shift +   `script_text_editor/convert_to_lowercase`{.docutils .literal}
                F5\`             F5\`             

  Capitalize    :kbd:\`Shift +   :kbd:\`Shift +   `script_text_editor/capitalize`{.docutils .literal}
                F6\`             F6\`             

  Convert       :kbd:\`Ctrl +    :kbd:\`Cmd +     `script_text_editor/convert_indent_to_spaces`{.docutils
  Indent to     Shift + Y\`      Shift + Y\`      .literal}
  Spaces                                          

  Convert       :kbd:\`Ctrl +    :kbd:\`Cmd +     `script_text_editor/convert_indent_to_tabs`{.docutils
  Indent to     Shift + I\`      Shift + I\`      .literal}
  Tabs                                            

  Auto Indent   :kbd:\`Ctrl +    :kbd:\`Cmd + I\` `script_text_editor/auto_indent`{.docutils .literal}
                I\`                               

  Toggle        :kbd:\`Ctrl +    :kbd:\`Opt +     `script_text_editor/toggle_bookmark`{.docutils .literal}
  Bookmark      Alt + B\`        Cmd + B\`        

  Go to Next    :kbd:\`Ctrl +    :kbd:\`Cmd + B\` `script_text_editor/goto_next_bookmark`{.docutils .literal}
  Bookmark      B\`                               

  Go to         :kbd:\`Ctrl +    :kbd:\`Cmd +     `script_text_editor/goto_previous_bookmark`{.docutils
  Previous      Shift + B\`      Shift + B\`      .literal}
  Bookmark                                        

  Go to         :kbd:\`Ctrl +    :kbd:\`Ctrl +    `script_text_editor/goto_function`{.docutils .literal}
  Function      Alt + F\`        Cmd + J\`        

  Go to Line    :kbd:\`Ctrl +    :kbd:\`Cmd + L\` `script_text_editor/goto_line`{.docutils .literal}
                G\`                               

  Toggle        :kbd:\`F9\`      :kbd:\`Cmd +     `script_text_editor/toggle_breakpoint`{.docutils .literal}
  Breakpoint                     Shift + B\`      

  Remove All    :kbd:\`Ctrl +    :kbd:\`Cmd +     `script_text_editor/remove_all_breakpoints`{.docutils
  Breakpoints   Shift + F9\`     Shift + F9\`     .literal}

  Go to Next    :kbd:\`Ctrl +    :kbd:\`Cmd + .\` `script_text_editor/goto_next_breakpoint`{.docutils .literal}
  Breakpoint    .\`                               

  Go to         :kbd:\`Ctrl +    :kbd:\`Cmd + ,\` `script_text_editor/goto_previous_breakpoint`{.docutils
  Previous      ,\`                               .literal}
  Breakpoint                                      

  Contextual    :kbd:\`Alt +     :kbd:\`Opt +     `script_text_editor/contextual_help`{.docutils .literal}
  Help          F1\`             Shift + Space\`  
  --------------------------------------------------------------------------------------------------------------
:::

::: {#script-editor .section}
## Script editor

  ---------------------------------------------------------------------------------------------------
  Action name  Windows, Linux     macOS              Editor setting
  ------------ ------------------ ------------------ ------------------------------------------------
  Find         :kbd:\`Ctrl + F\`  :kbd:\`Cmd + F\`   `script_editor/find`{.docutils .literal}

  Find Next    :kbd:\`F3\`        :kbd:\`F3\`        `script_editor/find_next`{.docutils .literal}

  Find         :kbd:\`Shift +     :kbd:\`Shift +     `script_editor/find_previous`{.docutils
  Previous     F3\`               F3\`               .literal}

  Find in      :kbd:\`Ctrl +      :kbd:\`Cmd +       `script_editor/find_in_files`{.docutils
  Files        Shift + F\`        Shift + F\`        .literal}

  Move Up      :kbd:\`Shift +     :kbd:\`Shift +     `script_editor/window_move_up`{.docutils
               Alt + Up Arrow\`   Opt + Up Arrow\`   .literal}

  Move Down    :kbd:\`Shift +     :kbd:\`Shift +     `script_editor/window_move_down`{.docutils
               Alt + Down Arrow\` Opt + Down Arrow\` .literal}

  Next Script  :kbd:\`Ctrl +      :kbd:\`Cmd +       `script_editor/next_script`{.docutils .literal}
               Shift + .\`        Shift + .\`        

  Previous     :kbd:\`Ctrl +      :kbd:\`Cmd +       `script_editor/prev_script`{.docutils .literal}
  Script       Shift + ,\`        Shift + ,\`        

  Reopen       :kbd:\`Ctrl +      :kbd:\`Cmd +       `script_editor/reopen_closed_script`{.docutils
  Closed       Shift + T\`        Shift + T\`        .literal}
  Script                                             

  Save         :kbd:\`Ctrl +      :kbd:\`Opt + Cmd + `script_editor/save`{.docutils .literal}
               Alt + S\`          S\`                

  Save All     :kbd:\`Ctrl +      :kbd:\`Cmd +       `script_editor/save_all`{.docutils .literal}
               Shift + Alt + S\`  Shift + Opt + S\`  

  Soft Reload  :kbd:\`Ctrl +      :kbd:\`Cmd +       `script_editor/reload_script_soft`{.docutils
  Script       Shift + R\`        Shift + R\`        .literal}

  History      :kbd:\`Alt + Left  :kbd:\`Opt + Left  `script_editor/history_previous`{.docutils
  Previous     Arrow\`            Arrow\`            .literal}

  History Next :kbd:\`Alt + Right :kbd:\`Opt + Right `script_editor/history_next`{.docutils .literal}
               Arrow\`            Arrow\`            

  Close        :kbd:\`Ctrl + W\`  :kbd:\`Cmd + W\`   `script_editor/close_file`{.docutils .literal}

  Run          :kbd:\`Ctrl +      :kbd:\`Cmd +       `script_editor/run_file`{.docutils .literal}
               Shift + X\`        Shift + X\`        

  Toggle       :kbd:\`Ctrl +      :kbd:\`Cmd +       `script_editor/toggle_scripts_panel`{.docutils
  Scripts      \\\\\`             \\\\\`             .literal}
  Panel                                              

  Zoom In      :kbd:\`Ctrl + =\`  :kbd:\`Cmd + =\`   `script_editor/zoom_in`{.docutils .literal}

  Zoom Out     :kbd:\`Ctrl + -\`  :kbd:\`Cmd + -\`   `script_editor/zoom_out`{.docutils .literal}

  Reset Zoom   :kbd:\`Ctrl + 0\`  :kbd:\`Cmd + 0\`   `script_editor/reset_zoom`{.docutils .literal}
  ---------------------------------------------------------------------------------------------------
:::

::: {#editor-output .section}
## Editor output

  --------------------------------------------------------------------------------------
  Action name  Windows, Linux      macOS               Editor setting
  ------------ ------------------- ------------------- ---------------------------------
  Copy         :kbd:\`Ctrl + C\`   :kbd:\`Cmd + C\`    `editor/copy_output`{.docutils
  Selection                                            .literal}

  Clear Output :kbd:\`Ctrl +       :kbd:\`Cmd +        `editor/clear_output`{.docutils
               Shift + K\`         Shift + K\`         .literal}
  --------------------------------------------------------------------------------------
:::

::: {#debugger .section}
## Debugger

  --------------------------------------------------------------------------------
  Action name    Windows, Linux    macOS          Editor setting
  -------------- ----------------- -------------- --------------------------------
  Step Into      :kbd:\`F11\`      :kbd:\`F11\`   `debugger/step_into`{.docutils
                                                  .literal}

  Step Over      :kbd:\`F10\`      :kbd:\`F10\`   `debugger/step_over`{.docutils
                                                  .literal}

  Continue       :kbd:\`F12\`      :kbd:\`F12\`   `debugger/continue`{.docutils
                                                  .literal}
  --------------------------------------------------------------------------------
:::

::: {#file-dialog .section}
## File dialog

  -----------------------------------------------------------------------------------------------
  Action name   Windows, Linux    macOS             Editor setting
  ------------- ----------------- ----------------- ---------------------------------------------
  Go Back       :kbd:\`Alt + Left :kbd:\`Opt + Left `file_dialog/go_back`{.docutils .literal}
                Arrow\`           Arrow\`           

  Go Forward    :kbd:\`Alt +      :kbd:\`Opt +      `file_dialog/go_forward`{.docutils .literal}
                Right Arrow\`     Right Arrow\`     

  Go Up         :kbd:\`Alt + Up   :kbd:\`Opt + Up   `file_dialog/go_up`{.docutils .literal}
                Arrow\`           Arrow\`           

  Refresh       :kbd:\`F5\`       :kbd:\`F5\`       `file_dialog/refresh`{.docutils .literal}

  Toggle Hidden :kbd:\`Ctrl + H\` :kbd:\`Cmd + H\`  `file_dialog/toggle_hidden_files`{.docutils
  Files                                             .literal}

  Toggle        :kbd:\`Alt + F\`  :kbd:\`Opt + F\`  `file_dialog/toggle_favorite`{.docutils
  Favorite                                          .literal}

  Toggle Mode   :kbd:\`Alt + V\`  :kbd:\`Opt + V\`  `file_dialog/toggle_mode`{.docutils .literal}

  Create Folder :kbd:\`Ctrl + N\` :kbd:\`Cmd + N\`  `file_dialog/create_folder`{.docutils
                                                    .literal}

  Delete        :kbd:\`Del\`      :kbd:\`Cmd +      `file_dialog/delete`{.docutils .literal}
                                  BkSp\`            

  Focus Path    :kbd:\`Ctrl + L\` :kbd:\`Cmd +      `file_dialog/focus_path`{.docutils .literal}
                                  Shift + G\`       

  Move Favorite :kbd:\`Ctrl + Up  :kbd:\`Cmd + Up   `file_dialog/move_favorite_up`{.docutils
  Up            Arrow\`           Arrow\`           .literal}

  Move Favorite :kbd:\`Ctrl +     :kbd:\`Cmd + Down `file_dialog/move_favorite_down`{.docutils
  Down          Down Arrow\`      Arrow\`           .literal}
  -----------------------------------------------------------------------------------------------
:::

::: {#filesystem-dock .section}
## FileSystem dock

  -------------------------------------------------------------------------------------
  Action name Windows, Linux  macOS             Editor setting
  ----------- --------------- ----------------- ---------------------------------------
  Copy Path   :kbd:\`Ctrl +   :kbd:\`Cmd + C\`  `filesystem_dock/copy_path`{.docutils
              C\`                               .literal}

  Duplicate   :kbd:\`Ctrl +   :kbd:\`Cmd + D\`  `filesystem_dock/duplicate`{.docutils
              D\`                               .literal}

  Delete      :kbd:\`Del\`    :kbd:\`Cmd +      `filesystem_dock/delete`{.docutils
                              BkSp\`            .literal}
  -------------------------------------------------------------------------------------
:::

::: {#scene-tree-dock .section}
## Scene tree dock

  -------------------------------------------------------------------------------------------
  Action name Windows, Linux     macOS             Editor setting
  ----------- ------------------ ----------------- ------------------------------------------
  Add Child   :kbd:\`Ctrl + A\`  :kbd:\`Cmd + A\`  `scene_tree/add_child_node`{.docutils
  Node                                             .literal}

  Batch       :kbd:\`Ctrl + F2\` :kbd:\`Cmd + F2\` `scene_tree/batch_rename`{.docutils
  Rename                                           .literal}

  Copy Node   :kbd:\`Ctrl +      :kbd:\`Cmd +      `scene_tree/copy_node_path`{.docutils
  Path        Shift + C\`        Shift + C\`       .literal}

  Delete      :kbd:\`Del\`       :kbd:\`Cmd +      `scene_tree/delete`{.docutils .literal}
                                 BkSp\`            

  Force       :kbd:\`Shift +     :kbd:\`Shift +    `scene_tree/delete_no_confirm`{.docutils
  Delete      Del\`              Del\`             .literal}

  Duplicate   :kbd:\`Ctrl + D\`  :kbd:\`Cmd + D\`  `scene_tree/duplicate`{.docutils .literal}

  Move Up     :kbd:\`Ctrl + Up   :kbd:\`Cmd + Up   `scene_tree/move_up`{.docutils .literal}
              Arrow\`            Arrow\`           

  Move Down   :kbd:\`Ctrl + Down :kbd:\`Cmd + Down `scene_tree/move_down`{.docutils .literal}
              Arrow\`            Arrow\`           
  -------------------------------------------------------------------------------------------
:::

::: {#animation-track-editor .section}
## Animation track editor

  ---------------------------------------------------------------------------------------------------------
  Action name  Windows, Linux  macOS          Editor setting
  ------------ --------------- -------------- -------------------------------------------------------------
  Duplicate    :kbd:\`Ctrl +   :kbd:\`Cmd +   `animation_editor/duplicate_selection`{.docutils .literal}
  Selection    D\`             D\`            

  Duplicate    :kbd:\`Ctrl +   :kbd:\`Cmd +   `animation_editor/duplicate_selection_transposed`{.docutils
  Transposed   Shift + D\`     Shift + D\`    .literal}

  Delete       :kbd:\`Del\`    :kbd:\`Cmd +   `animation_editor/delete_selection`{.docutils .literal}
  Selection                    BkSp\`         

  Go to Next   :kbd:\`Ctrl +   :kbd:\`Cmd +   `animation_editor/goto_next_step`{.docutils .literal}
  Step         Right Arrow\`   Right Arrow\`  

  Go to        :kbd:\`Ctrl +   :kbd:\`Cmd +   `animation_editor/goto_prev_step`{.docutils .literal}
  Previous     Left Arrow\`    Left Arrow\`   
  Step                                        
  ---------------------------------------------------------------------------------------------------------
:::

::: {#tilemap-editor .section}
## TileMap editor

  ---------------------------------------------------------------------------------------------
  Action name    Windows, Linux  macOS          Editor setting
  -------------- --------------- -------------- -----------------------------------------------
  Select         :kbd:\`S\`      :kbd:\`S\`     `tiles_editor/selection_tool`{.docutils
                                                .literal}

  Cut Selection  :kbd:\`Ctrl +   :kbd:\`Cmd +   `tiles_editor/cut`{.docutils .literal}
                 X\`             X\`            

  Copy Selection :kbd:\`Ctrl +   :kbd:\`Cmd +   `tiles_editor/copy`{.docutils .literal}
                 C\`             C\`            

  Paste          :kbd:\`Ctrl +   :kbd:\`Cmd +   `tiles_editor/paste`{.docutils .literal}
  Selection      V\`             V\`            

  Delete         :kbd:\`Del\`    :kbd:\`Cmd +   `tiles_editor/delete`{.docutils .literal}
  Selection                      BkSp\`         

  Cancel         :kbd:\`Esc\`    :kbd:\`Esc\`   `tiles_editor/cancel`{.docutils .literal}

  Paint          :kbd:\`D\`      :kbd:\`D\`     `tiles_editor/paint_tool`{.docutils .literal}

  Line           :kbd:\`L\`      :kbd:\`L\`     `tiles_editor/line_tool`{.docutils .literal}

  Rect           :kbd:\`R\`      :kbd:\`R\`     `tiles_editor/rect_tool`{.docutils .literal}

  Bucket         :kbd:\`B\`      :kbd:\`B\`     `tiles_editor/bucket_tool`{.docutils .literal}

  Picker         :kbd:\`P\`      :kbd:\`P\`     `tiles_editor/picker`{.docutils .literal}

  Eraser         :kbd:\`E\`      :kbd:\`E\`     `tiles_editor/eraser`{.docutils .literal}

  Flip           :kbd:\`C\`      :kbd:\`C\`     `tiles_editor/flip_tile_horizontal`{.docutils
  Horizontally                                  .literal}

  Flip           :kbd:\`V\`      :kbd:\`V\`     `tiles_editor/flip_tile_vertical`{.docutils
  Vertically                                    .literal}

  Rotate Left    :kbd:\`Z\`      :kbd:\`Z\`     `tiles_editor/rotate_tile_left`{.docutils
                                                .literal}

  Rotate Right   :kbd:\`X\`      :kbd:\`X\`     `tiles_editor/rotate_tile_right`{.docutils
                                                .literal}
  ---------------------------------------------------------------------------------------------
:::

::: {#tileset-editor .section}
## TileSet Editor

  -----------------------------------------------------------------------------------------------------
  Action name      Windows, Linux    macOS             Editor setting
  ---------------- ----------------- ----------------- ------------------------------------------------
  Next Coordinate  :kbd:\`PgDown\`   :kbd:\`PgDown\`   `tileset_editor/next_shape`{.docutils .literal}

  Previous         :kbd:\`PgUp\`     :kbd:\`PgUp\`     `tileset_editor/previous_shape`{.docutils
  Coordinate                                           .literal}

  Region Mode      :kbd:\`1\`        :kbd:\`1\`        `tileset_editor/editmode_region`{.docutils
                                                       .literal}

  Collision Mode   :kbd:\`2\`        :kbd:\`2\`        `tileset_editor/editmode_collision`{.docutils
                                                       .literal}

  Occlusion Mode   :kbd:\`3\`        :kbd:\`3\`        `tileset_editor/editmode_occlusion`{.docutils
                                                       .literal}

  Navigation Mode  :kbd:\`4\`        :kbd:\`4\`        `tileset_editor/editmode_navigation`{.docutils
                                                       .literal}

  Bitmask Mode     :kbd:\`5\`        :kbd:\`5\`        `tileset_editor/editmode_bitmask`{.docutils
                                                       .literal}

  Priority Mode    :kbd:\`6\`        :kbd:\`6\`        `tileset_editor/editmode_priority`{.docutils
                                                       .literal}

  Icon Mode        :kbd:\`7\`        :kbd:\`7\`        `tileset_editor/editmode_icon`{.docutils
                                                       .literal}

  Z Index Mode     :kbd:\`8\`        :kbd:\`8\`        `tileset_editor/editmode_z_index`{.docutils
                                                       .literal}
  -----------------------------------------------------------------------------------------------------
:::

::: {#gridmap-editor .section}
## GridMap Editor

  ---------------------------------------------------------------------------------------
  Action name    Windows, Linux   macOS            Editor setting
  -------------- ---------------- ---------------- --------------------------------------
  Previous Floor :kbd:\`1\`       :kbd:\`1\`       `grid_map/previous_floor`{.docutils
                                                   .literal}

  Next Floor     :kbd:\`3\`       :kbd:\`3\`       `grid_map/next_floor`{.docutils
                                                   .literal}

  Edit X Axis    :kbd:\`Shift +   :kbd:\`Shift +   `grid_map/edit_x_axis`{.docutils
                 Z\`              Z\`              .literal}

  Edit Y Axis    :kbd:\`Shift +   :kbd:\`Shift +   `grid_map/edit_y_axis`{.docutils
                 X\`              X\`              .literal}

  Edit Z Axis    :kbd:\`Shift +   :kbd:\`Shift +   `grid_map/edit_z_axis`{.docutils
                 C\`              C\`              .literal}

  Transform      :kbd:\`T\`       :kbd:\`T\`       `grid_map/transform_tool`{.docutils
                                                   .literal}

  Selection      :kbd:\`Q\`       :kbd:\`Q\`       `grid_map/selection_tool`{.docutils
                                                   .literal}

  Erase          :kbd:\`W\`       :kbd:\`W\`       `grid_map/erase_tool`{.docutils
                                                   .literal}

  Paint          :kbd:\`E\`       :kbd:\`E\`       `grid_map/paint_tool`{.docutils
                                                   .literal}

  Pick           :kbd:\`R\`       :kbd:\`R\`       `grid_map/pick_tool`{.docutils
                                                   .literal}

  Fill           :kbd:\`Z\`       :kbd:\`Z\`       `grid_map/fill_tool`{.docutils
                                                   .literal}

  Move           :kbd:\`X\`       :kbd:\`X\`       `grid_map/move_tool`{.docutils
                                                   .literal}

  Duplicate      :kbd:\`C\`       :kbd:\`C\`       `grid_map/duplicate_tool`{.docutils
                                                   .literal}

  Delete         :kbd:\`V\`       :kbd:\`V\`       `grid_map/delete_tool`{.docutils
                                                   .literal}

  Cursor Rotate  :kbd:\`A\`       :kbd:\`A\`       `grid_map/cursor_rotate_x`{.docutils
  X                                                .literal}

  Cursor Rotate  :kbd:\`S\`       :kbd:\`S\`       `grid_map/cursor_rotate_y`{.docutils
  Y                                                .literal}

  Cursor Rotate  :kbd:\`D\`       :kbd:\`D\`       `grid_map/cursor_rotate_z`{.docutils
  Z                                                .literal}
  ---------------------------------------------------------------------------------------
:::

::: {#project-manager .section}
## Project manager

  ------------------------------------------------------------------------------------------------
  Action name      Windows, Linux    macOS            Editor setting
  ---------------- ----------------- ---------------- --------------------------------------------
  New Project      :kbd:\`Ctrl + N\` :kbd:\`Cmd + N\` `project_manager/new_project`{.docutils
                                                      .literal}

  Import Project   :kbd:\`Ctrl + I\` :kbd:\`Cmd + I\` `project_manager/import_project`{.docutils
                                                      .literal}

  Scan for         :kbd:\`Ctrl + S\` :kbd:\`Cmd + S\` `project_manager/scan_projects`{.docutils
  Projects                                            .literal}

  Edit Project     :kbd:\`Ctrl + E\` :kbd:\`Cmd + E\` `project_manager/edit_project`{.docutils
                                                      .literal}

  Run Project      :kbd:\`Ctrl + R\` :kbd:\`Cmd + R\` `project_manager/run_project`{.docutils
                                                      .literal}

  Rename Project   :kbd:\`F2\`       :kbd:\`Enter\`   `project_manager/rename_project`{.docutils
                                                      .literal}

  Remove Project   :kbd:\`Delete\`   :kbd:\`Cmd +     `project_manager/remove_project`{.docutils
                                     BkSp\`           .literal}
  ------------------------------------------------------------------------------------------------
:::
::::::::::::::::::::
:::::::::::::::::::::

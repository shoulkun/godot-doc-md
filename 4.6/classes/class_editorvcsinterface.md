::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#editorvcsinterface .section}
[]{#class-editorvcsinterface}

# EditorVCSInterface

**Inherits:** :ref:\`Object\<class_Object\>\`

Version Control System (VCS) interface, which reads and writes to the
local VCS in use.

::: {#description .classref-introduction-group .section}
## Description

Defines the API that the editor uses to extract information from the
underlying VCS. The implementation of this API is included in VCS
plugins, which are GDExtension plugins that inherit
**EditorVCSInterface** and are attached (on demand) to the singleton
instance of **EditorVCSInterface**. Instead of performing the task
themselves, all the virtual functions listed below are calling the
internally overridden functions in the VCS plugins to provide a
plug-n-play experience. A custom VCS plugin is supposed to inherit from
**EditorVCSInterface** and override each of these virtual functions.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Version control systems
  \<../tutorials/best_practices/version_control_systems\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_checkout_branch\<class_EditorVCSInterface_private_method__checkout_branch\>\`(branch_name: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_commit\<class_EditorVCSInterface_private_method__commit\>\`(msg: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_create_branch\<class_EditorVCSInterface_private_method__create_branch\>\`(branch_name: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_create_remote\<class_EditorVCSInterface_private_method__create_remote\>\`(remote_name: :ref:\`String\<class_String\>\`, remote_url: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_discard_file\<class_EditorVCSInterface_private_method__discard_file\>\`(file_path: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_fetch\<class_EditorVCSInterface_private_method__fetch\>\`(remote: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\]           :ref:\`_get_branch_list\<class_EditorVCSInterface_private_method__get_branch_list\>\`() \|virtual\| \|required\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_current_branch_name\<class_EditorVCSInterface_private_method__get_current_branch_name\>\`() \|virtual\| \|required\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`_get_diff\<class_EditorVCSInterface_private_method__get_diff\>\`(identifier: :ref:\`String\<class_String\>\`, area: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`_get_line_diff\<class_EditorVCSInterface_private_method__get_line_diff\>\`(file_path: :ref:\`String\<class_String\>\`, text: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`_get_modified_files_data\<class_EditorVCSInterface_private_method__get_modified_files_data\>\`() \|virtual\| \|required\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`_get_previous_commits\<class_EditorVCSInterface_private_method__get_previous_commits\>\`(max_commits: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\]           :ref:\`_get_remotes\<class_EditorVCSInterface_private_method__get_remotes\>\`() \|virtual\| \|required\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_vcs_name\<class_EditorVCSInterface_private_method__get_vcs_name\>\`() \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_initialize\<class_EditorVCSInterface_private_method__initialize\>\`(project_path: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_pull\<class_EditorVCSInterface_private_method__pull\>\`(remote: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_push\<class_EditorVCSInterface_private_method__push\>\`(remote: :ref:\`String\<class_String\>\`, force: :ref:\`bool\<class_bool\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_remove_branch\<class_EditorVCSInterface_private_method__remove_branch\>\`(branch_name: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_remove_remote\<class_EditorVCSInterface_private_method__remove_remote\>\`(remote_name: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_set_credentials\<class_EditorVCSInterface_private_method__set_credentials\>\`(username: :ref:\`String\<class_String\>\`, password: :ref:\`String\<class_String\>\`, ssh_public_key_path: :ref:\`String\<class_String\>\`, ssh_private_key_path: :ref:\`String\<class_String\>\`, ssh_passphrase: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_shut_down\<class_EditorVCSInterface_private_method__shut_down\>\`() \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_stage_file\<class_EditorVCSInterface_private_method__stage_file\>\`(file_path: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_unstage_file\<class_EditorVCSInterface_private_method__unstage_file\>\`(file_path: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`add_diff_hunks_into_diff_file\<class_EditorVCSInterface_method_add_diff_hunks_into_diff_file\>\`(diff_file: :ref:\`Dictionary\<class_Dictionary\>\`, diff_hunks: :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\])
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`add_line_diffs_into_diff_hunk\<class_EditorVCSInterface_method_add_line_diffs_into_diff_hunk\>\`(diff_hunk: :ref:\`Dictionary\<class_Dictionary\>\`, line_diffs: :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\])
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`create_commit\<class_EditorVCSInterface_method_create_commit\>\`(msg: :ref:\`String\<class_String\>\`, author: :ref:\`String\<class_String\>\`, id: :ref:\`String\<class_String\>\`, unix_timestamp: :ref:\`int\<class_int\>\`, offset_minutes: :ref:\`int\<class_int\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`create_diff_file\<class_EditorVCSInterface_method_create_diff_file\>\`(new_file: :ref:\`String\<class_String\>\`, old_file: :ref:\`String\<class_String\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`create_diff_hunk\<class_EditorVCSInterface_method_create_diff_hunk\>\`(old_start: :ref:\`int\<class_int\>\`, new_start: :ref:\`int\<class_int\>\`, old_lines: :ref:\`int\<class_int\>\`, new_lines: :ref:\`int\<class_int\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`create_diff_line\<class_EditorVCSInterface_method_create_diff_line\>\`(new_line_no: :ref:\`int\<class_int\>\`, old_line_no: :ref:\`int\<class_int\>\`, content: :ref:\`String\<class_String\>\`, status: :ref:\`String\<class_String\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`create_status_file\<class_EditorVCSInterface_method_create_status_file\>\`(file_path: :ref:\`String\<class_String\>\`, change_type: :ref:\`ChangeType\<enum_EditorVCSInterface_ChangeType\>\`, area: :ref:\`TreeArea\<enum_EditorVCSInterface_TreeArea\>\`)
  \|void\|                                                                   :ref:\`popup_error\<class_EditorVCSInterface_method_popup_error\>\`(msg: :ref:\`String\<class_String\>\`)
  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ChangeType**: :ref:\`🔗\<enum_EditorVCSInterface_ChangeType\>\`

:ref:\`ChangeType\<enum_EditorVCSInterface_ChangeType\>\`
**CHANGE_TYPE_NEW** = `0`{.docutils .literal}

A new file has been added.

:ref:\`ChangeType\<enum_EditorVCSInterface_ChangeType\>\`
**CHANGE_TYPE_MODIFIED** = `1`{.docutils .literal}

An earlier added file has been modified.

:ref:\`ChangeType\<enum_EditorVCSInterface_ChangeType\>\`
**CHANGE_TYPE_RENAMED** = `2`{.docutils .literal}

An earlier added file has been renamed.

:ref:\`ChangeType\<enum_EditorVCSInterface_ChangeType\>\`
**CHANGE_TYPE_DELETED** = `3`{.docutils .literal}

An earlier added file has been deleted.

:ref:\`ChangeType\<enum_EditorVCSInterface_ChangeType\>\`
**CHANGE_TYPE_TYPECHANGE** = `4`{.docutils .literal}

An earlier added file has been typechanged.

:ref:\`ChangeType\<enum_EditorVCSInterface_ChangeType\>\`
**CHANGE_TYPE_UNMERGED** = `5`{.docutils .literal}

A file is left unmerged.

------------------------------------------------------------------------

enum **TreeArea**: :ref:\`🔗\<enum_EditorVCSInterface_TreeArea\>\`

:ref:\`TreeArea\<enum_EditorVCSInterface_TreeArea\>\`
**TREE_AREA_COMMIT** = `0`{.docutils .literal}

A commit is encountered from the commit area.

:ref:\`TreeArea\<enum_EditorVCSInterface_TreeArea\>\`
**TREE_AREA_STAGED** = `1`{.docutils .literal}

A file is encountered from the staged area.

:ref:\`TreeArea\<enum_EditorVCSInterface_TreeArea\>\`
**TREE_AREA_UNSTAGED** = `2`{.docutils .literal}

A file is encountered from the unstaged area.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_checkout_branch**(branch_name:
:ref:\`String\<class_String\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__checkout_branch\>\`

Checks out a `branch_name`{.docutils .literal} in the VCS.

------------------------------------------------------------------------

\|void\| **_commit**(msg: :ref:\`String\<class_String\>\`) \|virtual\|
\|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__commit\>\`

Commits the currently staged changes and applies the commit
`msg`{.docutils .literal} to the resulting commit.

------------------------------------------------------------------------

\|void\| **_create_branch**(branch_name:
:ref:\`String\<class_String\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__create_branch\>\`

Creates a new branch named `branch_name`{.docutils .literal} in the VCS.

------------------------------------------------------------------------

\|void\| **_create_remote**(remote_name:
:ref:\`String\<class_String\>\`, remote_url:
:ref:\`String\<class_String\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__create_remote\>\`

Creates a new remote destination with name `remote_name`{.docutils
.literal} and points it to `remote_url`{.docutils .literal}. This can be
an HTTPS remote or an SSH remote.

------------------------------------------------------------------------

\|void\| **_discard_file**(file_path: :ref:\`String\<class_String\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__discard_file\>\`

Discards the changes made in a file present at `file_path`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **_fetch**(remote: :ref:\`String\<class_String\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__fetch\>\`

Fetches new changes from the `remote`{.docutils .literal}, but doesn\'t
write changes to the current working directory. Equivalent to
`git fetch`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\]
**_get_branch_list**() \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__get_branch_list\>\`

Gets an instance of an :ref:\`Array\<class_Array\>\` of
:ref:\`String\<class_String\>\`s containing available branch names in
the VCS.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_current_branch_name**()
\|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__get_current_branch_name\>\`

Gets the current branch name defined in the VCS.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**_get_diff**(identifier: :ref:\`String\<class_String\>\`, area:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__get_diff\>\`

Returns an array of :ref:\`Dictionary\<class_Dictionary\>\` items (see
:ref:\`create_diff_file()\<class_EditorVCSInterface_method_create_diff_file\>\`,
:ref:\`create_diff_hunk()\<class_EditorVCSInterface_method_create_diff_hunk\>\`,
:ref:\`create_diff_line()\<class_EditorVCSInterface_method_create_diff_line\>\`,
:ref:\`add_line_diffs_into_diff_hunk()\<class_EditorVCSInterface_method_add_line_diffs_into_diff_hunk\>\`
and
:ref:\`add_diff_hunks_into_diff_file()\<class_EditorVCSInterface_method_add_diff_hunks_into_diff_file\>\`),
each containing information about a diff. If `identifier`{.docutils
.literal} is a file path, returns a file diff, and if it is a commit
identifier, then returns a commit diff.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**_get_line_diff**(file_path: :ref:\`String\<class_String\>\`, text:
:ref:\`String\<class_String\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__get_line_diff\>\`

Returns an :ref:\`Array\<class_Array\>\` of
:ref:\`Dictionary\<class_Dictionary\>\` items (see
:ref:\`create_diff_hunk()\<class_EditorVCSInterface_method_create_diff_hunk\>\`),
each containing a line diff between a file at `file_path`{.docutils
.literal} and the `text`{.docutils .literal} which is passed in.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**_get_modified_files_data**() \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__get_modified_files_data\>\`

Returns an :ref:\`Array\<class_Array\>\` of
:ref:\`Dictionary\<class_Dictionary\>\` items (see
:ref:\`create_status_file()\<class_EditorVCSInterface_method_create_status_file\>\`),
each containing the status data of every modified file in the project
folder.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**_get_previous_commits**(max_commits: :ref:\`int\<class_int\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__get_previous_commits\>\`

Returns an :ref:\`Array\<class_Array\>\` of
:ref:\`Dictionary\<class_Dictionary\>\` items (see
:ref:\`create_commit()\<class_EditorVCSInterface_method_create_commit\>\`),
each containing the data for a past commit.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\]
**_get_remotes**() \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__get_remotes\>\`

Returns an :ref:\`Array\<class_Array\>\` of
:ref:\`String\<class_String\>\`s, each containing the name of a remote
configured in the VCS.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_vcs_name**() \|virtual\|
\|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__get_vcs_name\>\`

Returns the name of the underlying VCS provider.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_initialize**(project_path:
:ref:\`String\<class_String\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__initialize\>\`

Initializes the VCS plugin when called from the editor. Returns whether
or not the plugin was successfully initialized. A VCS project is
initialized at `project_path`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **_pull**(remote: :ref:\`String\<class_String\>\`) \|virtual\|
\|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__pull\>\`

Pulls changes from the remote. This can give rise to merge conflicts.

------------------------------------------------------------------------

\|void\| **_push**(remote: :ref:\`String\<class_String\>\`, force:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__push\>\`

Pushes changes to the `remote`{.docutils .literal}. If `force`{.docutils
.literal} is `true`{.docutils .literal}, a force push will override the
change history already present on the remote.

------------------------------------------------------------------------

\|void\| **_remove_branch**(branch_name:
:ref:\`String\<class_String\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__remove_branch\>\`

Remove a branch from the local VCS.

------------------------------------------------------------------------

\|void\| **_remove_remote**(remote_name:
:ref:\`String\<class_String\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__remove_remote\>\`

Remove a remote from the local VCS.

------------------------------------------------------------------------

\|void\| **_set_credentials**(username:
:ref:\`String\<class_String\>\`, password:
:ref:\`String\<class_String\>\`, ssh_public_key_path:
:ref:\`String\<class_String\>\`, ssh_private_key_path:
:ref:\`String\<class_String\>\`, ssh_passphrase:
:ref:\`String\<class_String\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__set_credentials\>\`

Set user credentials in the underlying VCS. `username`{.docutils
.literal} and `password`{.docutils .literal} are used only during HTTPS
authentication unless not already mentioned in the remote URL.
`ssh_public_key_path`{.docutils .literal},
`ssh_private_key_path`{.docutils .literal}, and
`ssh_passphrase`{.docutils .literal} are only used during SSH
authentication.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_shut_down**() \|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__shut_down\>\`

Shuts down VCS plugin instance. Called when the user either closes the
editor or shuts down the VCS plugin through the editor UI.

------------------------------------------------------------------------

\|void\| **_stage_file**(file_path: :ref:\`String\<class_String\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__stage_file\>\`

Stages the file present at `file_path`{.docutils .literal} to the staged
area.

------------------------------------------------------------------------

\|void\| **_unstage_file**(file_path: :ref:\`String\<class_String\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_EditorVCSInterface_private_method__unstage_file\>\`

Unstages the file present at `file_path`{.docutils .literal} from the
staged area to the unstaged area.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**add_diff_hunks_into_diff_file**(diff_file:
:ref:\`Dictionary\<class_Dictionary\>\`, diff_hunks:
:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\])
:ref:\`🔗\<class_EditorVCSInterface_method_add_diff_hunks_into_diff_file\>\`

Helper function to add an array of `diff_hunks`{.docutils .literal} into
a `diff_file`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**add_line_diffs_into_diff_hunk**(diff_hunk:
:ref:\`Dictionary\<class_Dictionary\>\`, line_diffs:
:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\])
:ref:\`🔗\<class_EditorVCSInterface_method_add_line_diffs_into_diff_hunk\>\`

Helper function to add an array of `line_diffs`{.docutils .literal} into
a `diff_hunk`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **create_commit**(msg:
:ref:\`String\<class_String\>\`, author:
:ref:\`String\<class_String\>\`, id: :ref:\`String\<class_String\>\`,
unix_timestamp: :ref:\`int\<class_int\>\`, offset_minutes:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_EditorVCSInterface_method_create_commit\>\`

Helper function to create a commit
:ref:\`Dictionary\<class_Dictionary\>\` item. `msg`{.docutils .literal}
is the commit message of the commit. `author`{.docutils .literal} is a
single human-readable string containing all the author\'s details, e.g.
the email and name configured in the VCS. `id`{.docutils .literal} is
the identifier of the commit, in whichever format your VCS may provide
an identifier to commits. `unix_timestamp`{.docutils .literal} is the
UTC Unix timestamp of when the commit was created.
`offset_minutes`{.docutils .literal} is the timezone offset in minutes,
recorded from the system timezone where the commit was created.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **create_diff_file**(new_file:
:ref:\`String\<class_String\>\`, old_file:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorVCSInterface_method_create_diff_file\>\`

Helper function to create a :ref:\`Dictionary\<class_Dictionary\>\` for
storing old and new diff file paths.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **create_diff_hunk**(old_start:
:ref:\`int\<class_int\>\`, new_start: :ref:\`int\<class_int\>\`,
old_lines: :ref:\`int\<class_int\>\`, new_lines:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_EditorVCSInterface_method_create_diff_hunk\>\`

Helper function to create a :ref:\`Dictionary\<class_Dictionary\>\` for
storing diff hunk data. `old_start`{.docutils .literal} is the starting
line number in old file. `new_start`{.docutils .literal} is the starting
line number in new file. `old_lines`{.docutils .literal} is the number
of lines in the old file. `new_lines`{.docutils .literal} is the number
of lines in the new file.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**create_diff_line**(new_line_no: :ref:\`int\<class_int\>\`,
old_line_no: :ref:\`int\<class_int\>\`, content:
:ref:\`String\<class_String\>\`, status:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorVCSInterface_method_create_diff_line\>\`

Helper function to create a :ref:\`Dictionary\<class_Dictionary\>\` for
storing a line diff. `new_line_no`{.docutils .literal} is the line
number in the new file (can be [`-1`{.docutils .literal}](.pre) if the
line is deleted). `old_line_no`{.docutils .literal} is the line number
in the old file (can be [`-1`{.docutils .literal}](.pre) if the line is
added). `content`{.docutils .literal} is the diff text.
`status`{.docutils .literal} is a single character string which stores
the line origin.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**create_status_file**(file_path: :ref:\`String\<class_String\>\`,
change_type: :ref:\`ChangeType\<enum_EditorVCSInterface_ChangeType\>\`,
area: :ref:\`TreeArea\<enum_EditorVCSInterface_TreeArea\>\`)
:ref:\`🔗\<class_EditorVCSInterface_method_create_status_file\>\`

Helper function to create a :ref:\`Dictionary\<class_Dictionary\>\` used
by editor to read the status of a file.

------------------------------------------------------------------------

\|void\| **popup_error**(msg: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorVCSInterface_method_popup_error\>\`

Pops up an error message in the editor which is shown as coming from the
underlying VCS. Use this to show VCS specific error messages.
:::
::::::::
:::::::::

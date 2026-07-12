::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#rdattachmentformat .section}
[]{#class-rdattachmentformat}

# RDAttachmentFormat

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Attachment format (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

This object is used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- ----------------------------------------------------------------------- --------------------------
  :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`           :ref:\`format\<class_RDAttachmentFormat_property_format\>\`             `36`{.docutils .literal}
  :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`   :ref:\`samples\<class_RDAttachmentFormat_property_samples\>\`           `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                        :ref:\`usage_flags\<class_RDAttachmentFormat_property_usage_flags\>\`   `0`{.docutils .literal}
  ---------------------------------------------------------------- ----------------------------------------------------------------------- --------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\` **format** =
`36`{.docutils .literal}
:ref:\`🔗\<class_RDAttachmentFormat_property_format\>\`

- \|void\| **set_format**(value:
  :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`)
- :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
  **get_format**()

The attachment\'s data format.

------------------------------------------------------------------------

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**samples** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDAttachmentFormat_property_samples\>\`

- \|void\| **set_samples**(value:
  :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`)
- :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
  **get_samples**()

The number of samples used when sampling the attachment.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **usage_flags** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDAttachmentFormat_property_usage_flags\>\`

- \|void\| **set_usage_flags**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_usage_flags**()

The attachment\'s usage flags, which determine what can be done with it.
:::
::::::
:::::::

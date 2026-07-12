github_url
:   hide

# EditorExportPlatformVisionOS {#class_EditorExportPlatformVisionOS}

**Inherits:** [EditorExportPlatformAppleEmbedded](#class_EditorExportPlatformAppleEmbedded) **\<** [EditorExportPlatform](#class_EditorExportPlatform) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Exporter for visionOS.

## Tutorials

- [Exporting for iOS](tutorials/export/exporting_for_ios.md)
- [iOS plugins documentation index](tutorials/platform/ios/index.md)

## Properties

------------------------------------------------------------------------

## Property Descriptions

::: {#class_EditorExportPlatformVisionOS_property_application/additional_plist_content}
:::

[String](#class_String) **application/additional_plist_content** [🔗](#class_EditorExportPlatformVisionOS_property_application/additional_plist_content)

Additional data added to the root `<dict>` section of the [Info.plist](https://developer.apple.com/documentation/bundleresources/information_property_list) file. The value should be an XML section with pairs of key-value elements, e.g.:

``` text
<key>key_name</key>
<string>value</string>
```

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/app_store_team_id}
:::

[String](#class_String) **application/app_store_team_id** [🔗](#class_EditorExportPlatformVisionOS_property_application/app_store_team_id)

Apple Team ID, unique 10-character string. To locate your Team ID check \"Membership details\" section in your Apple developer account dashboard, or \"Organizational Unit\" of your code signing certificate. See [Locate your Team ID](https://developer.apple.com/help/account/manage-your-team/locate-your-team-id).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/bundle_identifier}
:::

[String](#class_String) **application/bundle_identifier** [🔗](#class_EditorExportPlatformVisionOS_property_application/bundle_identifier)

Unique application identifier in a reverse-DNS format, can only contain alphanumeric characters (`A-Z`, `a-z`, and `0-9`), hyphens (`-`), and periods (`.`).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/code_sign_identity_debug}
:::

[String](#class_String) **application/code_sign_identity_debug** [🔗](#class_EditorExportPlatformVisionOS_property_application/code_sign_identity_debug)

The \"Full Name\", \"Common Name\" or SHA-1 hash of the signing identity used for debug export.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/code_sign_identity_release}
:::

[String](#class_String) **application/code_sign_identity_release** [🔗](#class_EditorExportPlatformVisionOS_property_application/code_sign_identity_release)

The \"Full Name\", \"Common Name\" or SHA-1 hash of the signing identity used for release export.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/delete_old_export_files_unconditionally}
:::

[bool](#class_bool) **application/delete_old_export_files_unconditionally** [🔗](#class_EditorExportPlatformVisionOS_property_application/delete_old_export_files_unconditionally)

If `true`, existing \"project name\" and \"project name.xcodeproj\" in the export destination directory will be unconditionally deleted during export.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/export_method_debug}
:::

[int](#class_int) **application/export_method_debug** [🔗](#class_EditorExportPlatformVisionOS_property_application/export_method_debug)

Application distribution target (debug export).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/export_method_release}
:::

[int](#class_int) **application/export_method_release** [🔗](#class_EditorExportPlatformVisionOS_property_application/export_method_release)

Application distribution target (release export).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/export_project_only}
:::

[bool](#class_bool) **application/export_project_only** [🔗](#class_EditorExportPlatformVisionOS_property_application/export_project_only)

If `true`, exports iOS project files without building an XCArchive or `.ipa` file. If `false`, exports iOS project files and builds an XCArchive and `.ipa` file at the same time. When combining Godot with Fastlane or other build pipelines, you may want to set this to `true`.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/icon_interpolation}
:::

[int](#class_int) **application/icon_interpolation** [🔗](#class_EditorExportPlatformVisionOS_property_application/icon_interpolation)

Interpolation method used to resize application icon.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/min_visionos_version}
:::

[String](#class_String) **application/min_visionos_version** [🔗](#class_EditorExportPlatformVisionOS_property_application/min_visionos_version)

::: {.container .contribute}
There is currently no description for this property. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/provisioning_profile_specifier_debug}
:::

[String](#class_String) **application/provisioning_profile_specifier_debug** [🔗](#class_EditorExportPlatformVisionOS_property_application/provisioning_profile_specifier_debug)

Name of the provisioning profile. Sets XCode PROVISIONING_PROFILE_SPECIFIER for debug. [Used for manual provisioning](https://developer.apple.com/documentation/xcode/build-settings-reference#Provisioning-Profile).

Can be overridden with the environment variable `GODOT_APPLE_PLATFORM_PROFILE_SPECIFIER_DEBUG`.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/provisioning_profile_specifier_release}
:::

[String](#class_String) **application/provisioning_profile_specifier_release** [🔗](#class_EditorExportPlatformVisionOS_property_application/provisioning_profile_specifier_release)

Name of the provisioning profile. Sets XCode PROVISIONING_PROFILE_SPECIFIER for release. [Used for manual provisioning](https://developer.apple.com/documentation/xcode/build-settings-reference#Provisioning-Profile).

Can be overridden with the environment variable `GODOT_APPLE_PLATFORM_PROFILE_SPECIFIER_RELEASE`.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/provisioning_profile_uuid_debug}
:::

[String](#class_String) **application/provisioning_profile_uuid_debug** [🔗](#class_EditorExportPlatformVisionOS_property_application/provisioning_profile_uuid_debug)

UUID of the provisioning profile. If left empty, Xcode will download or create a provisioning profile automatically. See [Edit, download, or delete provisioning profiles](https://developer.apple.com/help/account/manage-profiles/edit-download-or-delete-profiles).

Can be overridden with the environment variable `GODOT_APPLE_PLATFORM_PROVISIONING_PROFILE_UUID_DEBUG`.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/provisioning_profile_uuid_release}
:::

[String](#class_String) **application/provisioning_profile_uuid_release** [🔗](#class_EditorExportPlatformVisionOS_property_application/provisioning_profile_uuid_release)

UUID of the provisioning profile. If left empty, Xcode will download or create a provisioning profile automatically. See [Edit, download, or delete provisioning profiles](https://developer.apple.com/help/account/manage-profiles/edit-download-or-delete-profiles).

Can be overridden with the environment variable `GODOT_APPLE_PLATFORM_PROVISIONING_PROFILE_UUID_RELEASE`.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/short_version}
:::

[String](#class_String) **application/short_version** [🔗](#class_EditorExportPlatformVisionOS_property_application/short_version)

Application version visible to the user. Can only contain numeric characters (`0-9`) and periods (`.`). Falls back to [ProjectSettings.application/config/version](#class_ProjectSettings_property_application/config/version) if left empty.

\*\*Note:\*\* This value is used for the *Identity \> Version* value in the generated Xcode project.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/signature}
:::

[String](#class_String) **application/signature** [🔗](#class_EditorExportPlatformVisionOS_property_application/signature)

A four-character creator code that is specific to the bundle. Optional.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_application/version}
:::

[String](#class_String) **application/version** [🔗](#class_EditorExportPlatformVisionOS_property_application/version)

Machine-readable application version in the `major.minor.patch` format. Can only contain numeric characters (`0-9`) and periods (`.`). This must be incremented with every new release pushed to the App Store. Falls back to [ProjectSettings.application/config/version](#class_ProjectSettings_property_application/config/version) if left empty.

\*\*Note:\*\* This value is used for the *Identity \> Build* value in the generated Xcode project.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_architectures/arm64}
:::

[bool](#class_bool) **architectures/arm64** [🔗](#class_EditorExportPlatformVisionOS_property_architectures/arm64)

If `true`, `arm64` binaries are included into exported project.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_capabilities/access_wifi}
:::

[bool](#class_bool) **capabilities/access_wifi** [🔗](#class_EditorExportPlatformVisionOS_property_capabilities/access_wifi)

If `true`, networking features related to Wi-Fi access are enabled. See [Required Device Capabilities](https://developer.apple.com/support/required-device-capabilities/).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_capabilities/additional}
:::

[PackedStringArray](#class_PackedStringArray) **capabilities/additional** [🔗](#class_EditorExportPlatformVisionOS_property_capabilities/additional)

Additional data added to the `UIRequiredDeviceCapabilities` array of the `Info.plist` file.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedStringArray](#class_PackedStringArray) for more details.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_capabilities/performance_a12}
:::

[bool](#class_bool) **capabilities/performance_a12** [🔗](#class_EditorExportPlatformVisionOS_property_capabilities/performance_a12)

Requires the graphics performance and features of the A12 Bionic and later chips (devices supporting all Vulkan renderer features).

Enabling this option limits supported devices to: iPhone XS, iPhone XR, iPad Mini (5th gen.), iPad Air (3rd gen.), iPad (8th gen) and newer.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_capabilities/performance_gaming_tier}
:::

[bool](#class_bool) **capabilities/performance_gaming_tier** [🔗](#class_EditorExportPlatformVisionOS_property_capabilities/performance_gaming_tier)

Requires the graphics performance and features of the A17 Pro and later chips.

Enabling this option limits supported devices to: iPhone 15 Pro and newer.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_custom_template/debug}
:::

[String](#class_String) **custom_template/debug** [🔗](#class_EditorExportPlatformVisionOS_property_custom_template/debug)

Path to the custom export template. If left empty, default template is used.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_custom_template/release}
:::

[String](#class_String) **custom_template/release** [🔗](#class_EditorExportPlatformVisionOS_property_custom_template/release)

Path to the custom export template. If left empty, default template is used.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_entitlements/additional}
:::

[String](#class_String) **entitlements/additional** [🔗](#class_EditorExportPlatformVisionOS_property_entitlements/additional)

Additional data added to the root `<dict>` section of the [.entitlements](https://developer.apple.com/documentation/bundleresources/entitlements) file. The value should be an XML section with pairs of key-value elements, for example:

``` text
<key>key_name</key>
<string>value</string>
```

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_entitlements/game_center}
:::

[bool](#class_bool) **entitlements/game_center** [🔗](#class_EditorExportPlatformVisionOS_property_entitlements/game_center)

If `true`, allows access to Game Center features. See [com.apple.developer.game-center](https://developer.apple.com/documentation/bundleresources/entitlements/com_apple_developer_game-center).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_entitlements/increased_memory_limit}
:::

[bool](#class_bool) **entitlements/increased_memory_limit** [🔗](#class_EditorExportPlatformVisionOS_property_entitlements/increased_memory_limit)

If `true`, hints that the app might perform better with a higher memory limit. See [com.apple.developer.kernel.increased-memory-limit](https://developer.apple.com/documentation/bundleresources/entitlements/com_apple_developer_kernel_increased-memory-limit).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_entitlements/push_notifications}
:::

[String](#class_String) **entitlements/push_notifications** [🔗](#class_EditorExportPlatformVisionOS_property_entitlements/push_notifications)

Environment for Apple Push Notification service. See [aps-environment](https://developer.apple.com/documentation/bundleresources/entitlements/aps-environment).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_icons/icon_1024x1024}
:::

[String](#class_String) **icons/icon_1024x1024** [🔗](#class_EditorExportPlatformVisionOS_property_icons/icon_1024x1024)

Base application icon used to generate other icons. If left empty, it will fallback to [ProjectSettings.application/config/icon](#class_ProjectSettings_property_application/config/icon). See [App icons](https://developer.apple.com/design/human-interface-guidelines/foundations/app-icons).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_icons/icon_1024x1024_dark}
:::

[String](#class_String) **icons/icon_1024x1024_dark** [🔗](#class_EditorExportPlatformVisionOS_property_icons/icon_1024x1024_dark)

Base application icon used to generate other icons, dark version. See [App icons](https://developer.apple.com/design/human-interface-guidelines/foundations/app-icons).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_icons/icon_1024x1024_tinted}
:::

[String](#class_String) **icons/icon_1024x1024_tinted** [🔗](#class_EditorExportPlatformVisionOS_property_icons/icon_1024x1024_tinted)

Base application icon used to generate other icons, tinted version. See [App icons](https://developer.apple.com/design/human-interface-guidelines/foundations/app-icons).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_modules/camera}
:::

[bool](#class_bool) **modules/camera** [🔗](#class_EditorExportPlatformVisionOS_property_modules/camera)

If `true`, [CameraServer](#class_CameraServer) module is added to the exported project.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/active_keyboard_access_reasons}
:::

[int](#class_int) **privacy/active_keyboard_access_reasons** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/active_keyboard_access_reasons)

The reasons your app use active keyboard API. See [Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/camera_usage_description}
:::

[String](#class_String) **privacy/camera_usage_description** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/camera_usage_description)

A message displayed when requesting access to the device\'s camera (in English).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/camera_usage_description_localized}
:::

[Dictionary](#class_Dictionary) **privacy/camera_usage_description_localized** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/camera_usage_description_localized)

A message displayed when requesting access to the device\'s camera (localized).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/advertising_data/collected}
:::

[bool](#class_bool) **privacy/collected_data/advertising_data/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/advertising_data/collected)

Indicates whether your app collects advertising data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/advertising_data/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/advertising_data/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/advertising_data/collection_purposes)

The reasons your app collects advertising data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/advertising_data/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/advertising_data/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/advertising_data/linked_to_user)

Indicates whether your app links advertising data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/advertising_data/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/advertising_data/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/advertising_data/used_for_tracking)

Indicates whether your app uses advertising data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/audio_data/collected}
:::

[bool](#class_bool) **privacy/collected_data/audio_data/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/audio_data/collected)

Indicates whether your app collects audio data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/audio_data/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/audio_data/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/audio_data/collection_purposes)

The reasons your app collects audio data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/audio_data/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/audio_data/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/audio_data/linked_to_user)

Indicates whether your app links audio data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/audio_data/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/audio_data/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/audio_data/used_for_tracking)

Indicates whether your app uses audio data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/browsing_history/collected}
:::

[bool](#class_bool) **privacy/collected_data/browsing_history/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/browsing_history/collected)

Indicates whether your app collects browsing history.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/browsing_history/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/browsing_history/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/browsing_history/collection_purposes)

The reasons your app collects browsing history. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/browsing_history/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/browsing_history/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/browsing_history/linked_to_user)

Indicates whether your app links browsing history to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/browsing_history/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/browsing_history/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/browsing_history/used_for_tracking)

Indicates whether your app uses browsing history for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/coarse_location/collected}
:::

[bool](#class_bool) **privacy/collected_data/coarse_location/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/coarse_location/collected)

Indicates whether your app collects coarse location data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/coarse_location/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/coarse_location/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/coarse_location/collection_purposes)

The reasons your app collects coarse location data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/coarse_location/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/coarse_location/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/coarse_location/linked_to_user)

Indicates whether your app links coarse location data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/coarse_location/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/coarse_location/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/coarse_location/used_for_tracking)

Indicates whether your app uses coarse location data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/contacts/collected}
:::

[bool](#class_bool) **privacy/collected_data/contacts/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/contacts/collected)

Indicates whether your app collects contacts.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/contacts/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/contacts/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/contacts/collection_purposes)

The reasons your app collects contacts. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/contacts/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/contacts/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/contacts/linked_to_user)

Indicates whether your app links contacts to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/contacts/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/contacts/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/contacts/used_for_tracking)

Indicates whether your app uses contacts for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/crash_data/collected}
:::

[bool](#class_bool) **privacy/collected_data/crash_data/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/crash_data/collected)

Indicates whether your app collects crash data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/crash_data/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/crash_data/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/crash_data/collection_purposes)

The reasons your app collects crash data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/crash_data/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/crash_data/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/crash_data/linked_to_user)

Indicates whether your app links crash data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/crash_data/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/crash_data/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/crash_data/used_for_tracking)

Indicates whether your app uses crash data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/credit_info/collected}
:::

[bool](#class_bool) **privacy/collected_data/credit_info/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/credit_info/collected)

Indicates whether your app collects credit information.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/credit_info/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/credit_info/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/credit_info/collection_purposes)

The reasons your app collects credit information. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/credit_info/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/credit_info/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/credit_info/linked_to_user)

Indicates whether your app links credit information to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/credit_info/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/credit_info/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/credit_info/used_for_tracking)

Indicates whether your app uses credit information for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/customer_support/collected}
:::

[bool](#class_bool) **privacy/collected_data/customer_support/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/customer_support/collected)

Indicates whether your app collects customer support data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/customer_support/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/customer_support/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/customer_support/collection_purposes)

The reasons your app collects customer support data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/customer_support/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/customer_support/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/customer_support/linked_to_user)

Indicates whether your app links customer support data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/customer_support/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/customer_support/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/customer_support/used_for_tracking)

Indicates whether your app uses customer support data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/device_id/collected}
:::

[bool](#class_bool) **privacy/collected_data/device_id/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/device_id/collected)

Indicates whether your app collects device IDs.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/device_id/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/device_id/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/device_id/collection_purposes)

The reasons your app collects device IDs. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/device_id/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/device_id/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/device_id/linked_to_user)

Indicates whether your app links device IDs to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/device_id/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/device_id/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/device_id/used_for_tracking)

Indicates whether your app uses device IDs for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/email_address/collected}
:::

[bool](#class_bool) **privacy/collected_data/email_address/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/email_address/collected)

Indicates whether your app collects email address.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/email_address/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/email_address/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/email_address/collection_purposes)

The reasons your app collects email address. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/email_address/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/email_address/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/email_address/linked_to_user)

Indicates whether your app links email address to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/email_address/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/email_address/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/email_address/used_for_tracking)

Indicates whether your app uses email address for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/emails_or_text_messages/collected}
:::

[bool](#class_bool) **privacy/collected_data/emails_or_text_messages/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/emails_or_text_messages/collected)

Indicates whether your app collects emails or text messages.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/emails_or_text_messages/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/emails_or_text_messages/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/emails_or_text_messages/collection_purposes)

The reasons your app collects emails or text messages. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/emails_or_text_messages/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/emails_or_text_messages/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/emails_or_text_messages/linked_to_user)

Indicates whether your app links emails or text messages to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/emails_or_text_messages/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/emails_or_text_messages/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/emails_or_text_messages/used_for_tracking)

Indicates whether your app uses emails or text messages for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/environment_scanning/collected}
:::

[bool](#class_bool) **privacy/collected_data/environment_scanning/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/environment_scanning/collected)

Indicates whether your app collects environment scanning data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/environment_scanning/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/environment_scanning/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/environment_scanning/collection_purposes)

The reasons your app collects environment scanning data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/environment_scanning/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/environment_scanning/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/environment_scanning/linked_to_user)

Indicates whether your app links environment scanning data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/environment_scanning/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/environment_scanning/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/environment_scanning/used_for_tracking)

Indicates whether your app uses environment scanning data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/fitness/collected}
:::

[bool](#class_bool) **privacy/collected_data/fitness/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/fitness/collected)

Indicates whether your app collects fitness and exercise data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/fitness/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/fitness/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/fitness/collection_purposes)

The reasons your app collects fitness and exercise data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/fitness/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/fitness/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/fitness/linked_to_user)

Indicates whether your app links fitness and exercise data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/fitness/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/fitness/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/fitness/used_for_tracking)

Indicates whether your app uses fitness and exercise data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/gameplay_content/collected}
:::

[bool](#class_bool) **privacy/collected_data/gameplay_content/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/gameplay_content/collected)

Indicates whether your app collects gameplay content.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/gameplay_content/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/gameplay_content/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/gameplay_content/collection_purposes)

The reasons your app collects gameplay content. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/gameplay_content/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/gameplay_content/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/gameplay_content/linked_to_user)

Indicates whether your app links gameplay content to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/gameplay_content/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/gameplay_content/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/gameplay_content/used_for_tracking)

Indicates whether your app uses gameplay content for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/hands/collected}
:::

[bool](#class_bool) **privacy/collected_data/hands/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/hands/collected)

Indicates whether your app collects user\'s hand structure and hand movements.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/hands/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/hands/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/hands/collection_purposes)

The reasons your app collects user\'s hand structure and hand movements. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/hands/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/hands/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/hands/linked_to_user)

Indicates whether your app links user\'s hand structure and hand movements to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/hands/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/hands/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/hands/used_for_tracking)

Indicates whether your app uses user\'s hand structure and hand movements for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/head/collected}
:::

[bool](#class_bool) **privacy/collected_data/head/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/head/collected)

Indicates whether your app collects user\'s head movement.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/head/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/head/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/head/collection_purposes)

The reasons your app collects user\'s head movement. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/head/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/head/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/head/linked_to_user)

Indicates whether your app links user\'s head movement to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/head/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/head/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/head/used_for_tracking)

Indicates whether your app uses user\'s head movement for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/health/collected}
:::

[bool](#class_bool) **privacy/collected_data/health/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/health/collected)

Indicates whether your app collects health and medical data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/health/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/health/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/health/collection_purposes)

The reasons your app collects health and medical data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/health/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/health/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/health/linked_to_user)

Indicates whether your app links health and medical data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/health/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/health/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/health/used_for_tracking)

Indicates whether your app uses health and medical data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/name/collected}
:::

[bool](#class_bool) **privacy/collected_data/name/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/name/collected)

Indicates whether your app collects user\'s name.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/name/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/name/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/name/collection_purposes)

The reasons your app collects user\'s name. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/name/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/name/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/name/linked_to_user)

Indicates whether your app links user\'s name to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/name/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/name/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/name/used_for_tracking)

Indicates whether your app uses user\'s name for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_contact_info/collected}
:::

[bool](#class_bool) **privacy/collected_data/other_contact_info/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_contact_info/collected)

Indicates whether your app collects any other contact information.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_contact_info/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/other_contact_info/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_contact_info/collection_purposes)

The reasons your app collects any other contact information. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_contact_info/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/other_contact_info/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_contact_info/linked_to_user)

Indicates whether your app links any other contact information to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_contact_info/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/other_contact_info/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_contact_info/used_for_tracking)

Indicates whether your app uses any other contact information for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_data_types/collected}
:::

[bool](#class_bool) **privacy/collected_data/other_data_types/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_data_types/collected)

Indicates whether your app collects any other data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_data_types/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/other_data_types/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_data_types/collection_purposes)

The reasons your app collects any other data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_data_types/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/other_data_types/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_data_types/linked_to_user)

Indicates whether your app links any other data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_data_types/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/other_data_types/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_data_types/used_for_tracking)

Indicates whether your app uses any other data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_diagnostic_data/collected}
:::

[bool](#class_bool) **privacy/collected_data/other_diagnostic_data/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_diagnostic_data/collected)

Indicates whether your app collects any other diagnostic data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_diagnostic_data/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/other_diagnostic_data/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_diagnostic_data/collection_purposes)

The reasons your app collects any other diagnostic data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_diagnostic_data/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/other_diagnostic_data/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_diagnostic_data/linked_to_user)

Indicates whether your app links any other diagnostic data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_diagnostic_data/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/other_diagnostic_data/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_diagnostic_data/used_for_tracking)

Indicates whether your app uses any other diagnostic data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_financial_info/collected}
:::

[bool](#class_bool) **privacy/collected_data/other_financial_info/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_financial_info/collected)

Indicates whether your app collects any other financial information.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_financial_info/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/other_financial_info/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_financial_info/collection_purposes)

The reasons your app collects any other financial information. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_financial_info/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/other_financial_info/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_financial_info/linked_to_user)

Indicates whether your app links any other financial information to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_financial_info/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/other_financial_info/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_financial_info/used_for_tracking)

Indicates whether your app uses any other financial information for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_usage_data/collected}
:::

[bool](#class_bool) **privacy/collected_data/other_usage_data/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_usage_data/collected)

Indicates whether your app collects any other usage data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_usage_data/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/other_usage_data/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_usage_data/collection_purposes)

The reasons your app collects any other usage data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_usage_data/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/other_usage_data/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_usage_data/linked_to_user)

Indicates whether your app links any other usage data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_usage_data/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/other_usage_data/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_usage_data/used_for_tracking)

Indicates whether your app uses any other usage data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_user_content/collected}
:::

[bool](#class_bool) **privacy/collected_data/other_user_content/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_user_content/collected)

Indicates whether your app collects any other user generated content.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_user_content/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/other_user_content/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_user_content/collection_purposes)

The reasons your app collects any other user generated content. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_user_content/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/other_user_content/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_user_content/linked_to_user)

Indicates whether your app links any other user generated content to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_user_content/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/other_user_content/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/other_user_content/used_for_tracking)

Indicates whether your app uses any other user generated content for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/payment_info/collected}
:::

[bool](#class_bool) **privacy/collected_data/payment_info/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/payment_info/collected)

Indicates whether your app collects payment information.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/payment_info/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/payment_info/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/payment_info/collection_purposes)

The reasons your app collects payment information. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/payment_info/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/payment_info/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/payment_info/linked_to_user)

Indicates whether your app links payment information to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/payment_info/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/payment_info/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/payment_info/used_for_tracking)

Indicates whether your app uses payment information for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/performance_data/collected}
:::

[bool](#class_bool) **privacy/collected_data/performance_data/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/performance_data/collected)

Indicates whether your app collects performance data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/performance_data/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/performance_data/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/performance_data/collection_purposes)

The reasons your app collects performance data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/performance_data/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/performance_data/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/performance_data/linked_to_user)

Indicates whether your app links performance data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/performance_data/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/performance_data/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/performance_data/used_for_tracking)

Indicates whether your app uses performance data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/phone_number/collected}
:::

[bool](#class_bool) **privacy/collected_data/phone_number/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/phone_number/collected)

Indicates whether your app collects phone number.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/phone_number/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/phone_number/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/phone_number/collection_purposes)

The reasons your app collects phone number. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/phone_number/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/phone_number/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/phone_number/linked_to_user)

Indicates whether your app links phone number to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/phone_number/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/phone_number/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/phone_number/used_for_tracking)

Indicates whether your app uses phone number for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/photos_or_videos/collected}
:::

[bool](#class_bool) **privacy/collected_data/photos_or_videos/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/photos_or_videos/collected)

Indicates whether your app collects photos or videos.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/photos_or_videos/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/photos_or_videos/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/photos_or_videos/collection_purposes)

The reasons your app collects photos or videos. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/photos_or_videos/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/photos_or_videos/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/photos_or_videos/linked_to_user)

Indicates whether your app links photos or videos to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/photos_or_videos/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/photos_or_videos/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/photos_or_videos/used_for_tracking)

Indicates whether your app uses photos or videos for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/physical_address/collected}
:::

[bool](#class_bool) **privacy/collected_data/physical_address/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/physical_address/collected)

Indicates whether your app collects physical address.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/physical_address/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/physical_address/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/physical_address/collection_purposes)

The reasons your app collects physical address. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/physical_address/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/physical_address/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/physical_address/linked_to_user)

Indicates whether your app links physical address to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/physical_address/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/physical_address/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/physical_address/used_for_tracking)

Indicates whether your app uses physical address for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/precise_location/collected}
:::

[bool](#class_bool) **privacy/collected_data/precise_location/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/precise_location/collected)

Indicates whether your app collects precise location data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/precise_location/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/precise_location/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/precise_location/collection_purposes)

The reasons your app collects precise location data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/precise_location/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/precise_location/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/precise_location/linked_to_user)

Indicates whether your app links precise location data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/precise_location/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/precise_location/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/precise_location/used_for_tracking)

Indicates whether your app uses precise location data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/product_interaction/collected}
:::

[bool](#class_bool) **privacy/collected_data/product_interaction/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/product_interaction/collected)

Indicates whether your app collects product interaction data.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/product_interaction/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/product_interaction/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/product_interaction/collection_purposes)

The reasons your app collects product interaction data. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/product_interaction/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/product_interaction/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/product_interaction/linked_to_user)

Indicates whether your app links product interaction data to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/product_interaction/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/product_interaction/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/product_interaction/used_for_tracking)

Indicates whether your app uses product interaction data for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/purchase_history/collected}
:::

[bool](#class_bool) **privacy/collected_data/purchase_history/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/purchase_history/collected)

Indicates whether your app collects purchase history.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/purchase_history/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/purchase_history/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/purchase_history/collection_purposes)

The reasons your app collects purchase history. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/purchase_history/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/purchase_history/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/purchase_history/linked_to_user)

Indicates whether your app links purchase history to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/purchase_history/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/purchase_history/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/purchase_history/used_for_tracking)

Indicates whether your app uses purchase history for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/search_history/collected}
:::

[bool](#class_bool) **privacy/collected_data/search_history/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/search_history/collected)

Indicates whether your app collects search history.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/search_history/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/search_history/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/search_history/collection_purposes)

The reasons your app collects search history. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/search_history/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/search_history/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/search_history/linked_to_user)

Indicates whether your app links search history to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/search_history/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/search_history/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/search_history/used_for_tracking)

Indicates whether your app uses search history for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/sensitive_info/collected}
:::

[bool](#class_bool) **privacy/collected_data/sensitive_info/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/sensitive_info/collected)

Indicates whether your app collects sensitive user information.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/sensitive_info/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/sensitive_info/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/sensitive_info/collection_purposes)

The reasons your app collects sensitive user information. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/sensitive_info/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/sensitive_info/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/sensitive_info/linked_to_user)

Indicates whether your app links sensitive user information to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/sensitive_info/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/sensitive_info/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/sensitive_info/used_for_tracking)

Indicates whether your app uses sensitive user information for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/user_id/collected}
:::

[bool](#class_bool) **privacy/collected_data/user_id/collected** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/user_id/collected)

Indicates whether your app collects user IDs.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/user_id/collection_purposes}
:::

[int](#class_int) **privacy/collected_data/user_id/collection_purposes** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/user_id/collection_purposes)

The reasons your app collects user IDs. See [Describing data use in privacy manifests](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/user_id/linked_to_user}
:::

[bool](#class_bool) **privacy/collected_data/user_id/linked_to_user** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/user_id/linked_to_user)

Indicates whether your app links user IDs to the user\'s identity.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/collected_data/user_id/used_for_tracking}
:::

[bool](#class_bool) **privacy/collected_data/user_id/used_for_tracking** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/collected_data/user_id/used_for_tracking)

Indicates whether your app uses user IDs for tracking.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/disk_space_access_reasons}
:::

[int](#class_int) **privacy/disk_space_access_reasons** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/disk_space_access_reasons)

The reasons your app use free disk space API. See [Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/file_timestamp_access_reasons}
:::

[int](#class_int) **privacy/file_timestamp_access_reasons** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/file_timestamp_access_reasons)

The reasons your app use file timestamp/metadata API. See [Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/microphone_usage_description}
:::

[String](#class_String) **privacy/microphone_usage_description** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/microphone_usage_description)

A message displayed when requesting access to the device\'s microphone (in English).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/microphone_usage_description_localized}
:::

[Dictionary](#class_Dictionary) **privacy/microphone_usage_description_localized** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/microphone_usage_description_localized)

A message displayed when requesting access to the device\'s microphone (localized).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/photolibrary_usage_description}
:::

[String](#class_String) **privacy/photolibrary_usage_description** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/photolibrary_usage_description)

A message displayed when requesting access to the user\'s photo library (in English).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/photolibrary_usage_description_localized}
:::

[Dictionary](#class_Dictionary) **privacy/photolibrary_usage_description_localized** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/photolibrary_usage_description_localized)

A message displayed when requesting access to the user\'s photo library (localized).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/system_boot_time_access_reasons}
:::

[int](#class_int) **privacy/system_boot_time_access_reasons** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/system_boot_time_access_reasons)

The reasons your app use system boot time / absolute time API. See [Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/tracking_domains}
:::

[PackedStringArray](#class_PackedStringArray) **privacy/tracking_domains** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/tracking_domains)

The list of internet domains your app connects to that engage in tracking. See [Privacy manifest files](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files).

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedStringArray](#class_PackedStringArray) for more details.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/tracking_enabled}
:::

[bool](#class_bool) **privacy/tracking_enabled** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/tracking_enabled)

Indicates whether your app uses data for tracking. See [Privacy manifest files](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_privacy/user_defaults_access_reasons}
:::

[int](#class_int) **privacy/user_defaults_access_reasons** [🔗](#class_EditorExportPlatformVisionOS_property_privacy/user_defaults_access_reasons)

The reasons your app use user defaults API. See [Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_shader_baker/enabled}
:::

[bool](#class_bool) **shader_baker/enabled** [🔗](#class_EditorExportPlatformVisionOS_property_shader_baker/enabled)

If `true`, shaders will be compiled and embedded in the application. This option is only supported when using the Forward+ and Mobile renderers.

\*\*Note:\*\* When exporting as a dedicated server, the shader baker is always disabled since no rendering is performed.

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_user_data/accessible_from_files_app}
:::

[bool](#class_bool) **user_data/accessible_from_files_app** [🔗](#class_EditorExportPlatformVisionOS_property_user_data/accessible_from_files_app)

If `true`, the app \"Documents\" folder can be accessed via \"Files\" app. See [LSSupportsOpeningDocumentsInPlace](https://developer.apple.com/documentation/bundleresources/information_property_list/lssupportsopeningdocumentsinplace).

------------------------------------------------------------------------

::: {#class_EditorExportPlatformVisionOS_property_user_data/accessible_from_itunes_sharing}
:::

[bool](#class_bool) **user_data/accessible_from_itunes_sharing** [🔗](#class_EditorExportPlatformVisionOS_property_user_data/accessible_from_itunes_sharing)

If `true`, the app \"Documents\" folder can be accessed via iTunes file sharing. See [UIFileSharingEnabled](https://developer.apple.com/documentation/bundleresources/information_property_list/uifilesharingenabled).

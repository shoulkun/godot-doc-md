:::::::::::::::::::::::: {#exporting-for-macos .document}
[]{#doc-exporting-for-macos}

# Exporting for macOS {#exporting-for-macos .title}

macOS apps exported with the official export templates are exported as a
single \"Universal 2\" binary `.app`{.docutils .literal} bundle, a
folder with a specific structure which stores the executable, libraries
and all the project files. This bundle can be exported as is, packed in
a ZIP archive, or packed in a DMG disk image (only supported when
exporting from macOS). [Universal binaries for macOS support both Intel
x86_64 and ARM64 (Apple Silicon)
architectures](https://developer.apple.com/documentation/apple-silicon/building-a-universal-macos-binary){.reference
.external}.

::: {.admonition .warning}
Warning

Due to file system limitations, `.app`{.docutils .literal} bundles
exported from Windows lack the `executable`{.docutils .literal} flag and
won\'t run on macOS. Projects exported as `.zip`{.docutils .literal} are
not affected by this issue. To run `.app`{.docutils .literal} bundles
exported from Windows on macOS, transfer the `.app`{.docutils .literal}
to a device running macOS or Linux and use the
`chmod +x {executable_name}`{.docutils .literal} terminal command to add
the `executable`{.docutils .literal} permission. The main executable
located in the `Contents/MacOS/`{.docutils .literal} subfolder, as well
as optional helper executables in the `Contents/Helpers/`{.docutils
.literal} subfolder, should have the `executable`{.docutils .literal}
permission for the `.app`{.docutils .literal} bundle to be valid.
:::

:::: {#requirements .section}
# Requirements

- Download the Godot export templates. Use the Godot menu:
  `Editor > Manage Export Templates`{.docutils .literal}.
- A valid and unique `Bundle identifier`{.docutils .literal} should be
  set in the `Application`{.docutils .literal} section of the export
  options.

::: {.admonition .warning}
Warning

Projects exported without code signing and notarization will be blocked
by Gatekeeper if they are downloaded from unknown sources, see the
:ref:\`Running Godot apps on macOS \<doc_running_on_macos\>\` page for
more information.
:::
::::

::::::::::::: {#code-signing-and-notarization .section}
# Code signing and notarization

By default, macOS will run only applications that are signed and
notarized. If you use any other signing configuration, see
:ref:\`Running Godot apps on macOS \<doc_running_on_macos\>\` for
workarounds.

To notarize an app, you **must** have a valid [Apple Developer ID
Certificate](https://developer.apple.com/){.reference .external}.

::::: {#if-you-have-an-apple-developer-id-certificate-and-exporting-from-macos .section}
## If you have an Apple Developer ID Certificate and exporting from macOS

Install [Xcode](https://developer.apple.com/xcode/){.reference
.external} command line tools and open Xcode at least once or run the
`sudo xcodebuild `{.docutils .literal}[`-license`{.docutils
.literal}](.pre)` accept`{.docutils .literal} command to accept license
agreement.

::: {#to-sign-exported-app .section}
### To sign exported app

- Select `Xcode codesign`{.docutils .literal} in the
  `Code Signing > Codesign`{.docutils .literal} option.
- Set valid Apple ID certificate identity (certificate \"Common Name\")
  in the `Code Signing > Identity`{.docutils .literal} section.
:::

::: {#to-notarize-exported-app .section}
### To notarize exported app

- Select `Xcode altool`{.docutils .literal} in the
  `Notarization > Notarization`{.docutils .literal} option.
- Disable the `Debugging`{.docutils .literal} entitlement.
- Set valid Apple ID login / app. specific password or [App Store
  Connect](https://developer.apple.com/documentation/appstoreconnectapi){.reference
  .external} API UUID / Key in the `Notarization`{.docutils .literal}
  section.

You can use the `xcrun notarytool history`{.docutils .literal} command
to check notarization status and use the
`xcrun notarytool log {ID}`{.docutils .literal} command to download the
notarization log.

If you encounter notarization issues, see [Resolving common notarization
issues](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution/resolving_common_notarization_issues){.reference
.external} for more info.

After notarization is completed, [staple the
ticket](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution/customizing_the_notarization_workflow){.reference
.external} to the exported project.
:::
:::::

::::: {#if-you-have-an-apple-developer-id-certificate-and-exporting-from-linux-or-windows .section}
## If you have an Apple Developer ID Certificate and exporting from Linux or Windows

Install [PyOxidizer
rcodesign](https://github.com/indygreg/apple-platform-rs/tree/main/apple-codesign){.reference
.external}, and configure the path to `rcodesign`{.docutils .literal} in
the `Editor Settings > Export > macOS > rcodesign`{.docutils .literal}.

::: {#to-sign-exported-app-1 .section}
### To sign exported app

- Select `PyOxidizer rcodesign`{.docutils .literal} in the
  `Code Signing > Codesign`{.docutils .literal} option.
- Set valid Apple ID PKCS #12 certificate file and password in the
  `Code Signing`{.docutils .literal} section.
:::

::: {#to-notarize-exported-app-1 .section}
### To notarize exported app

- Select `PyOxidizer rcodesign`{.docutils .literal} in the
  `Notarization > Notarization`{.docutils .literal} option.
- Disable the `Debugging`{.docutils .literal} entitlement.
- Set valid [App Store
  Connect](https://developer.apple.com/documentation/appstoreconnectapi){.reference
  .external} API UUID / Key in the `Notarization`{.docutils .literal}
  section.

You can use the `rcodesign `{.docutils .literal}[`notary-log`{.docutils
.literal}](.pre) command to check notarization status.

After notarization is completed, use the `rcodesign staple`{.docutils
.literal} command to staple the ticket to the exported project.
:::
:::::

::: {#if-you-do-not-have-an-apple-developer-id-certificate .section}
## If you do not have an Apple Developer ID Certificate

- Select [`Built-in`{.docutils .literal}](.pre)` `{.docutils
  .literal}[`(ad-hoc`{.docutils .literal}](.pre)` only)`{.docutils
  .literal} in the `Code Signing > Codesign`{.docutils .literal} option.
- Select `Disabled`{.docutils .literal} in the
  `Notarization > Notarization`{.docutils .literal} option.

In this case Godot will use an ad-hoc signature, which will make running
an exported app easier for the end users, see the :ref:\`Running Godot
apps on macOS \<doc_running_on_macos\>\` page for more information.
:::

::: {#signing-options .section}
## Signing Options

  -----------------------------------------------------------------------
  Option           Description
  ---------------- ------------------------------------------------------
  Codesign         Tool to use for code signing.

  Identity         The \"Full Name\" or \"Common Name\" of the signing
                   identity, store in the macOS keychain.
                   [\[1\]](#footnote-1){#footnote-reference-1
                   .footnote-reference}

  Certificate File The PKCS #12 certificate file.
                   [\[2\]](#footnote-2){#footnote-reference-2
                   .footnote-reference}

  Certificate      Password for the certificate file.
  Password         [\[2\]](#footnote-2){#footnote-reference-3
                   .footnote-reference}

  Custom Options   Array of command line arguments passed to the code
                   signing tool.
  -----------------------------------------------------------------------

  --------------------------------------------- ---------------------------------------------------------------
  [\[1\]](#footnote-reference-1){.fn-backref}   This option is visible only when signing with Xcode codesign.
  --------------------------------------------- ---------------------------------------------------------------

  ------- -------------------------------------------------------------------------------------------------------------------------------------------------------------
  \[2\]   *([1](#footnote-reference-2){.fn-backref}, [2](#footnote-reference-3){.fn-backref})* These options are visible only when signing with PyOxidizer rcodesign.
  ------- -------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

:::: {#notarization-options .section}
## Notarization Options

  --------------------------------------------------------------------------------------------------
  Option         Description
  -------------- -----------------------------------------------------------------------------------
  Notarization   Tool to use for notarization.

  Apple ID Name  Apple ID account name (email address). [\[3\]](#footnote-3){#footnote-reference-4
                 .footnote-reference}

  Apple ID       Apple ID app-specific password. See [Using app-specific
  Password       passwords](https://support.apple.com/en-us/HT204397){.reference .external} to
                 enable two-factor authentication and create app password.
                 [\[3\]](#footnote-3){#footnote-reference-5 .footnote-reference}

  Apple Team ID  Team ID (\"Organization Unit\"), if your Apple ID belongs to multiple teams
                 (optional). [\[3\]](#footnote-3){#footnote-reference-6 .footnote-reference}

  API UUID       Apple [App Store
                 Connect](https://developer.apple.com/documentation/appstoreconnectapi){.reference
                 .external} API issuer UUID.

  API Key        Apple [App Store
                 Connect](https://developer.apple.com/documentation/appstoreconnectapi){.reference
                 .external} API key.
  --------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

You should set either Apple ID Name/Password or App Store Connect API
UUID/Key.
:::

  ------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \[3\]   *([1](#footnote-reference-4){.fn-backref}, [2](#footnote-reference-5){.fn-backref}, [3](#footnote-reference-6){.fn-backref})* These options are visible only when notarizing with Xcode altool.
  ------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

See [Notarizing macOS Software Before
Distribution](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution?language=objc){.reference
.external} for more info.
::::
:::::::::::::

::::::: {#entitlements .section}
# Entitlements

::: {#hardened-runtime-entitlements .section}
## Hardened Runtime Entitlements

Hardened Runtime entitlements manage security options and resource
access policy. See [Hardened
Runtime](https://developer.apple.com/documentation/security/hardened_runtime?language=objc){.reference
.external} for more info.

  -------------------------------------------------------------------------------------------------------
  Entitlement                                  Description
  -------------------------------------------- ----------------------------------------------------------
  Allow JIT Code Execution                     Allows creating writable and executable memory for JIT
  [\[4\]](#footnote-4){#footnote-reference-7   code. If you are using add-ons with dynamic or
  .footnote-reference}                         self-modifying native code, enable them according to the
                                               add-on documentation.

  Allow Unsigned Executable Memory             Allows creating writable and executable memory without JIT
  [\[4\]](#footnote-4){#footnote-reference-8   restrictions. If you are using add-ons with dynamic or
  .footnote-reference}                         self-modifying native code, enable them according to the
                                               add-on documentation.

  Allow DYLD Environment Variables             Allows app to uss dynamic linker environment variables to
  [\[4\]](#footnote-4){#footnote-reference-9   inject code. If you are using add-ons with dynamic or
  .footnote-reference}                         self-modifying native code, enable them according to the
                                               add-on documentation.

  Disable Library Validation                   Allows app to load arbitrary libraries and frameworks.
                                               Enable it if you are using GDExtension add-ons or ad-hoc
                                               signing, or want to support user-provided external
                                               add-ons.

  Audio Input                                  Enable if you need to use the microphone or other audio
                                               input sources, if it\'s enabled you should also provide
                                               usage message in the privacy/microphone_usage_description
                                               option.

  Camera                                       Enable if you need to use the camera, if it\'s enabled you
                                               should also provide usage message in the
                                               privacy/camera_usage_description option.

  Location                                     Enable if you need to use location information from
                                               Location Services, if it\'s enabled you should also
                                               provide usage message in the
                                               privacy/location_usage_description option.

  Address Book                                 [\[5\]](#footnote-5){#footnote-reference-10
                                               .footnote-reference} Enable to allow access contacts in
                                               the user\'s address book, if it\'s enabled you should also
                                               provide usage message in the
                                               privacy/address_book_usage_description option.

  Calendars                                    [\[5\]](#footnote-5){#footnote-reference-11
                                               .footnote-reference} Enable to allow access to the user\'s
                                               calendar, if it\'s enabled you should also provide usage
                                               message in the privacy/calendar_usage_description option.

  Photo Library                                [\[5\]](#footnote-5){#footnote-reference-12
                                               .footnote-reference} Enable to allow access to the user\'s
                                               Photos library, if it\'s enabled you should also provide
                                               usage message in the
                                               privacy/photos_library_usage_description option.

  Apple Events                                 [\[5\]](#footnote-5){#footnote-reference-13
                                               .footnote-reference} Enable to allow app to send Apple
                                               events to other apps.

  Debugging                                    [\[6\]](#footnote-6){#footnote-reference-14
                                               .footnote-reference} You can temporarily enable this
                                               entitlement to use native debugger (GDB, LLDB) with the
                                               exported app. This entitlement should be disabled for
                                               production export.
  -------------------------------------------------------------------------------------------------------

  ------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \[4\]   *([1](#footnote-reference-7){.fn-backref}, [2](#footnote-reference-8){.fn-backref}, [3](#footnote-reference-9){.fn-backref})* The `Allow JIT Code Execution`{.docutils .literal}, `Allow Unsigned Executable Memory`{.docutils .literal} and `Allow DYLD Environment Variables`{.docutils .literal} entitlements are always enabled for the Godot Mono exports, and are not visible in the export options.
  ------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  ------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \[5\]   *([1](#footnote-reference-10){.fn-backref}, [2](#footnote-reference-11){.fn-backref}, [3](#footnote-reference-12){.fn-backref}, [4](#footnote-reference-13){.fn-backref})* These features aren\'t supported by Godot out of the box, enable them only if you are using add-ons which require them.
  ------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  ---------------------------------------------- ---------------------------------------------------------------------------------------
  [\[6\]](#footnote-reference-14){.fn-backref}   To notarize an app, you must disable the `Debugging`{.docutils .literal} entitlement.
  ---------------------------------------------- ---------------------------------------------------------------------------------------
:::

::::: {#app-sandbox-entitlement .section}
## App Sandbox Entitlement

The App Sandbox restricts access to user data, networking and devices.
Sandboxed apps can\'t access most of the file system, can\'t use custom
file dialogs and execute binaries (using `OS.execute`{.docutils
.literal} and `OS.create_process`{.docutils .literal}) outside the
`.app`{.docutils .literal} bundle. See [App
Sandbox](https://developer.apple.com/documentation/security/app_sandbox?language=objc){.reference
.external} for more info.

::: {.admonition .note}
Note

To distribute an app through the App Store, you must enable the App
Sandbox.
:::

  ------------------------------------------------------------------------------------------------------
  Entitlement                                   Description
  --------------------------------------------- --------------------------------------------------------
  Enabled                                       Enables App Sandbox.

  Network Server                                Enable to allow app to listen for incoming network
                                                connections.

  Network Client                                Enable to allow app to establish outgoing network
                                                connections.

  Device USB                                    Enable to allow app to interact with USB devices. This
                                                entitlement is required to use wired controllers.

  Device Bluetooth                              Enable to allow app to interact with Bluetooth devices.
                                                This entitlement is required to use wireless
                                                controllers.

  Files Downloads                               Allows read or write access to the user\'s \"Downloads\"
  [\[7\]](#footnote-7){#footnote-reference-15   folder.
  .footnote-reference}                          

  Files Pictures                                Allows read or write access to the user\'s \"Pictures\"
  [\[7\]](#footnote-7){#footnote-reference-16   folder.
  .footnote-reference}                          

  Files Music                                   Allows read or write access to the user\'s \"Music\"
  [\[7\]](#footnote-7){#footnote-reference-17   folder.
  .footnote-reference}                          

  Files Movies                                  Allows read or write access to the user\'s \"Movies\"
  [\[7\]](#footnote-7){#footnote-reference-18   folder.
  .footnote-reference}                          

  Files User Selected                           Allows read or write access to arbitrary folder. To gain
  [\[7\]](#footnote-7){#footnote-reference-19   access, a folder must be selected from the native file
  .footnote-reference}                          dialog by the user.

  Helper Executable                             List of helper executables to embedded to the app
                                                bundle. Sandboxed app are limited to execute only these
                                                executable.
  ------------------------------------------------------------------------------------------------------

  ------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \[7\]   *([1](#footnote-reference-15){.fn-backref}, [2](#footnote-reference-16){.fn-backref}, [3](#footnote-reference-17){.fn-backref}, [4](#footnote-reference-18){.fn-backref}, [5](#footnote-reference-19){.fn-backref})* You can optionally provide usage messages for various folders in the privacy/\*_folder_usage_description options.
  ------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {.admonition .note}
Note

You can override default entitlements by selecting custom entitlements
file, in this case all other entitlement are ignored.
:::
:::::
:::::::

::: {#environment-variables .section}
# Environment variables

You can use the following environment variables to set export options
outside of the editor. During the export process, these override the
values that you set in the export menu.

  --------------------------------------------------------------------------------------------
  Export option                       Environment variable
  ----------------------------------- --------------------------------------------------------
  Encryption / Encryption Key         `GODOT_SCRIPT_ENCRYPTION_KEY`{.docutils .literal}

  Options / Codesign / Certificate    `GODOT_MACOS_CODESIGN_CERTIFICATE_FILE`{.docutils
  File                                .literal}

  Options / Codesign / Certificate    `GODOT_MACOS_CODESIGN_CERTIFICATE_PASSWORD`{.docutils
  Password                            .literal}

  Options / Codesign / Provisioning   `GODOT_MACOS_CODESIGN_PROVISIONING_PROFILE`{.docutils
  Profile                             .literal}

  Options / Notarization / API UUID   `GODOT_MACOS_NOTARIZATION_API_UUID`{.docutils .literal}

  Options / Notarization / API Key    `GODOT_MACOS_NOTARIZATION_API_KEY`{.docutils .literal}

  Options / Notarization / API Key ID `GODOT_MACOS_NOTARIZATION_API_KEY_ID`{.docutils
                                      .literal}

  Options / Notarization / Apple ID   `GODOT_MACOS_NOTARIZATION_APPLE_ID_NAME`{.docutils
  Name                                .literal}

  Options / Notarization / Apple ID   `GODOT_MACOS_NOTARIZATION_APPLE_ID_PASSWORD`{.docutils
  Password                            .literal}
  --------------------------------------------------------------------------------------------

  : macOS export environment variables {.docutils border="1"}
:::

::: {#export-options .section}
# Export options

You can find a full list of export options available in the
:ref:\`class_EditorExportPlatformMacOS\` class reference.
:::
::::::::::::::::::::::::

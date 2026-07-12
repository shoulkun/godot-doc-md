::::::::: {#resolving-crashes-on-android .document}
[]{#doc-resolving-crashes-on-android}

# Resolving crashes on Android {#resolving-crashes-on-android .title}

When your game crashes on Android, you often see obfuscated stack traces
in Play Console or other crash reporting tools like Firebase
Crashlytics. To make these stack traces human-readable (symbolicated),
you need native debug symbols that correspond to your game\'s exported
build.

Godot now provides downloadable native debug symbols for each official
export template.

::: {#getting-native-debug-symbols-for-official-templates .section}
# Getting Native Debug symbols for official templates

Native debug symbol files are provided for every stable Godot release
and can be downloaded from the [GitHub release
page](https://github.com/godotengine/godot/releases/){.reference
.external}.

For example, to get the native debug symbols for version
`4.5.1.stable`{.docutils .literal}:

- Go to the [4.5.1.stable release
  page](https://github.com/godotengine/godot/releases/){.reference
  .external}
- Download the release artifact
  `Godot_native_debug_symbols.4.5.1.stable.template_release.android.zip`{.docutils
  .literal}
:::

::: {#getting-native-debug-symbols-for-custom-builds .section}
# Getting Native Debug symbols for custom builds

Your exported template and its native debug symbols must come from the
**same build**, so you can use the official symbols only if you are
using the **official export templates**. If you are building **custom
export templates**, you need to generate matching symbol files yourself.

To do so, add `debug_symbols=yes separate_debug_symbols=yes`{.docutils
.literal} to your scons build command. This will generate a file named
[`android-template-release-native-symbols.zip`{.docutils
.literal}](.pre) containing the native debug symbols for your custom
build.

For example,

``` literal-block

scons platform=android target=template_release debug_symbols=yes separate_debug_symbols=yes generate_android_binaries=yes
```

If you are building for multiple architectures, you should include the
`separate_debug_symbols=yes`{.docutils .literal} only in the last build
command, similar to how `generate_android_binaries=yes`{.docutils
.literal} is used.

``` literal-block

scons platform=android arch=arm32 target=template_release debug_symbols=yes
scons platform=android arch=arm64 target=template_release debug_symbols=yes
scons platform=android arch=x86_32 target=template_release debug_symbols=yes
scons platform=android arch=x86_64 target=template_release debug_symbols=yes separate_debug_symbols=yes generate_android_binaries=yes
```
:::

::: {#uploading-symbols-to-google-play-console .section}
# Uploading Symbols to Google Play Console

Follow these steps to upload the native debug symbols:

1.  Open [Play Console](https://play.google.com/console){.reference
    .external}.
2.  Select any app.
3.  In the left menu, navigate to
    `Test and release > Latest releases and bundles`{.docutils
    .literal}.

![](../tutorials/img/play_console_latest_release_bundles.webp)

4.  Now choose the relevant bundle and open it.

![](../tutorials/img/play_console_latest_release_bundles2.webp)

5.  Select the `Downloads`{.docutils .literal} tab, and scroll down to
    the `Assets`{.docutils .literal} section.

![](../tutorials/img/play_console_app_bundle_explorer.webp)

6.  Next to `Native debug symbols`{.docutils .literal}, click the upload
    arrow icon.

![](../tutorials/img/play_console_app_bundle_explorer2.webp)

7.  Select and upload the corresponding native debug symbols file for
    that build version.

![](../tutorials/img/play_console_upload_native_debug_symbols.webp)

Alternatively, you can upload the symbols when creating a new release:

1.  On the Create release page, locate your new release bundle.

![](../tutorials/img/play_console_create_new_release.webp)

2.  Click the three-dot menu beside it.
3.  Choose `Upload native debug symbols (.zip)`{.docutils .literal} from
    the menu.

![](../tutorials/img/play_console_create_new_release2.webp)

4.  Select and upload the corresponding native debug symbols file for
    that build version.
:::

::::: {#manually-symbolicating-crash-logs .section}
# Manually Symbolicating Crash Logs

You can also symbolicate the crash logs manually using the
[ndk-stack](https://developer.android.com/ndk/guides/ndk-stack){.reference
.external} tool included in the Android NDK.

::: {.admonition .note}
Note

If you already have the Android SDK installed, you can find the
[`ndk-stack`{.docutils .literal}](.pre) tool inside the `ndk`{.docutils
.literal} folder in your SDK location. Otherwise, you can download the
NDK directly from the [NDK downloads
page](https://developer.android.com/ndk/downloads){.reference
.external}.
:::

1.  Extract the native debug symbols zip you downloaded earlier (or
    generated with your custom build).
2.  Save your crash log to a text file (for example,
    `crash.txt`{.docutils .literal}).

::: {.admonition .important}
Important

[`ndk-stack`{.docutils .literal}](.pre) looks for an initial line of
asterisks when parsing the crash log. Make sure your
`crash.txt`{.docutils .literal} starts with the following line:

``` {.last .literal-block}

*** *** *** *** *** *** *** *** *** *** *** *** *** *** *** ***
```
:::

3.  Run ndk-stack with the path to the symbol directory that matches the
    crash\'s CPU architecture (for example, [`arm64-v8a`{.docutils
    .literal}](.pre)):

``` literal-block

ndk-stack -sym path/to/native_debug_symbols/arm64-v8a/ -dump crash.txt
```

4.  The output will display a symbolicated trace, showing file names and
    line numbers in Godot\'s source code (or your custom build).
:::::
:::::::::

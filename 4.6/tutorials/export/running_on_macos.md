:::::::::::::: {#running-godot-apps-on-macos .document}
[]{#doc-running-on-macos}

# Running Godot apps on macOS {#running-godot-apps-on-macos .title}

By default, macOS will run only applications that are signed and
notarized.

::: {.admonition .note}
Note

When running an app from the Downloads folder or when still in
quarantine, Gatekeeper will perform *path randomization* as a security
measure. This breaks access to relative paths from the app, which the
app relies upon to work. To resolve this issue, move the app to the
`/Applications`{.docutils .literal} folder.

In general, macOS apps should avoid relying on relative paths from the
application folder.
:::

Depending on the way a macOS app is signed and distributed, the
following scenarios are possible:

:::: {#app-is-signed-notarized-and-distributed-via-app-store .section}
# App is signed, notarized and distributed via App Store

::: {.admonition .note}
Note

App developers need to join the Apple Developer Program, and configure
signing and notarization options during export, then upload the app to
the App Store.
:::

The app should run out of the box, without extra user interaction
required.
::::

:::: {#app-is-signed-notarized-and-distributed-outside-app-store .section}
# App is signed, notarized and distributed outside App Store

::: {.admonition .note}
Note

App developers need to join the Apple Developer Program, and configure
signing and notarization options during export, then distribute the app
as \".DMG\" or \".ZIP\" archive.
:::

When you run the app for the first time, the following dialog is
displayed:

![](../tutorials/img/signed_and_notarized_0.png)

Click `Open`{.docutils .literal} to start the app.

If you see the following warning dialog, your Mac is set up to allow
apps only from the App Store.

![](../tutorials/img/signed_and_notarized_1.png)

To allow third-party apps, open `System Preferences`{.docutils
.literal}, click `Security & Privacy`{.docutils .literal}, then click
`General`{.docutils .literal}, unlock settings, and select
`App Store and identified developers`{.docutils .literal}.

![](../tutorials/img/sys_pref_0.png)
::::

:::: {#app-is-signed-including-ad-hoc-signatures-but-not-notarized .section}
# App is signed (including ad-hoc signatures) but not notarized

::: {.admonition .note}
Note

App developer used self-signed certificate or ad-hoc signing (default
Godot behavior for exported project).
:::

When you run the app for the first time, the following dialog is
displayed:

![](../tutorials/img/signed_0.png)

To run this app, you can temporarily override Gatekeeper:

- Either open `System Preferences`{.docutils .literal}, click
  `Security & Privacy`{.docutils .literal}, then click
  `General`{.docutils .literal}, and click `Open Anyway`{.docutils
  .literal}.

  ![](../tutorials/img/sys_pref_1.png)

- Or, right-click (Control-click) on the app icon in the Finder window
  and select `Open`{.docutils .literal} from the menu.

  ![](../tutorials/img/signed_1.png)

- Then click `Open`{.docutils .literal} in the confirmation dialog.

  ![](../tutorials/img/signed_2.png)

- Enter your password if you\'re prompted.

Another option is to disable Gatekeeper entirely. Note that this does
decrease the security of your computer by allowing you to run any
software you want. To do this, run `sudo spctl `{.docutils
.literal}[`--master-disable`{.docutils .literal}](.pre) in the Terminal,
enter your password, and then the **Anywhere** option will be available:

> ![](../tutorials/img/macos_allow_from_anywhere.png)

Note that Gatekeeper will re-enable itself when macOS updates.
::::

:::: {#app-is-not-signed-executable-is-linker-signed .section}
# App is not signed, executable is linker-signed

::: {.admonition .note}
Note

App is built using official export templates, but it is not signed.
:::

When you run the app for the first time, the following dialog is
displayed:

![](../tutorials/img/linker_signed_1.png)

To run this app, you should remove the quarantine extended file
attribute manually:

- Open `Terminal.app`{.docutils .literal} (press :kbd:\`Cmd + Space\`
  and enter `Terminal`{.docutils .literal}).

- Navigate to the folder containing the target application.

  Use the `cd path_to_the_app_folder`{.docutils .literal} command, e.g.
  `cd ~/Downloads/`{.docutils .literal} if it\'s in the
  `Downloads`{.docutils .literal} folder.

- Run the command `xattr `{.docutils .literal}[`-dr`{.docutils
  .literal}](.pre)` com.apple.quarantine "Unsigned Game.app"`{.docutils
  .literal} (including quotation marks and `.app`{.docutils .literal}
  extension).
::::

:::: {#neither-app-nor-executable-is-signed-relevant-for-apple-silicon-macs-only .section}
# Neither app nor executable is signed (relevant for Apple Silicon Macs only)

::: {.admonition .note}
Note

App is built using custom export templates, compiled using OSXCross, and
it is not signed at all.
:::

When you run the app for the first time, the following dialog is
displayed:

![](../tutorials/img/unsigned_1.png)

To run this app, you can ad-hoc sign it yourself:

- Install `Xcode`{.docutils .literal} for the App Store, start it and
  confirm command line tools installation.

- Open `Terminal.app`{.docutils .literal} (press :kbd:\`Cmd + Space\`
  and enter `Terminal`{.docutils .literal}).

- Navigate to the folder containing the target application.

  Use the `cd path_to_the_app_folder`{.docutils .literal} command, e.g.
  `cd ~/Downloads/`{.docutils .literal} if it\'s in the
  `Downloads`{.docutils .literal} folder.

- Run the following commands:

  `xattr `{.docutils .literal}[`-dr`{.docutils
  .literal}](.pre)` com.apple.quarantine "Unsigned Game.app"`{.docutils
  .literal} (including quotation marks and \".app\" extension).

  `codesign `{.docutils .literal}[`-s`{.docutils
  .literal}](.pre)` - `{.docutils .literal}[`--force`{.docutils
  .literal}](.pre)` `{.docutils .literal}[`--deep`{.docutils
  .literal}](.pre)` "Unsigned Game.app"`{.docutils .literal} (including
  quotation marks and \".app\" extension).
::::
::::::::::::::

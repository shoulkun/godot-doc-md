::::::::: {#text-to-speech .document}
[]{#doc-text-to-speech}

# Text to speech {#text-to-speech .title}

::: {#basic-usage .section}
# Basic Usage

Basic usage of text-to-speech involves the following one-time steps:

- Enable TTS in the Godot editor for your project
- Query the system for a list of usable voices
- Store the ID of the voice you want to use

By default, the Godot project-level setting for text-to-speech is
disabled, to avoid unnecessary overhead. To enable it:

- Go to **Project \> Project Settings**
- Make sure the **Advanced Settings** toggle is enabled
- Click on **Audio \> General**
- Ensure the **Text to Speech** option is checked
- Restart Godot if prompted to do so.

Text-to-speech uses a specific voice. Depending on the user\'s system,
they might have multiple voices installed. Once you have the voice ID,
you can use it to speak some text:
:::

:::: {#requirements-for-functionality .section}
# Requirements for functionality

Godot includes text-to-speech functionality. You can find these under
the :ref:\`DisplayServer class \<class_DisplayServer\>\`.

Godot depends on system libraries for text-to-speech functionality.
These libraries are installed by default on Windows, macOS, Web, Android
and iOS, but not on all Linux distributions. If they are not present,
text-to-speech functionality will not work. Specifically, the
`tts_get_voices()`{.docutils .literal} method will return an empty list,
indicating that there are no usable voices.

Both Godot users on Linux and end-users on Linux running Godot games
need to ensure that their system includes the system libraries for
text-to-speech to work. Please consult the table below or your own
distribution\'s documentation to determine what libraries you need to
install.

::: {#distro-specific-one-liners .section}
## Distro-specific one-liners

+---------+------------------------------------------------------------+
| **Arch  | ``` {.first .last .literal-block}                          |
| Linux** |                                                            |
|         | pacman -S speech-dispatcher festival espeakup              |
|         | ```                                                        |
+---------+------------------------------------------------------------+
:::
::::

::: {#troubleshooting .section}
# Troubleshooting

If you get the error Invalid get index \'0\' (on base:
\'PackedStringArray\'). for the line var voice_id = voices\[0\], check
if there are any items in voices. If not:

- All users: make sure you enabled **Text to Speech** in project
  settings
- Linux users: ensure you installed the system-specific libraries for
  text to speech
:::

::: {#best-practices .section}
# Best practices

The best practices for text-to-speech, in terms of the ideal player
experience for blind players, is to send output to the player\'s screen
reader. This preserves the choice of language, speed, pitch, etc. that
the user set, as well as allows advanced features like allowing players
to scroll backward and forward through text. As of now, Godot doesn\'t
provide this level of integration.

With the current state of the Godot text-to-speech APIs, best practices
include:

- Develop the game with text-to-speech enabled, and ensure that
  everything sounds correct
- Allow players to control which voice to use, and save/persist that
  selection across game sessions
- Allow players to control the speech rate, and save/persist that
  selection across game sessions

This provides your blind players with the most flexibility and comfort
available when not using a screen reader, and minimizes the chance of
frustrating and alienating them.
:::

::: {#caveats-and-other-information .section}
# Caveats and Other Information

- Expect delays when you call tts_speak and tts_stop. The actual delay
  time varies depending on both the OS and on your machine\'s
  specifications. This is especially critical on Android and Web, where
  some of the voices depend on web services, and the actual time to
  playback depends on server load, network latency, and other factors.
- Non-English text works if the correct voices are installed and used.
  On Windows, you can consult the instructions in [this
  article](https://www.ghacks.net/2018/08/11/unlock-all-windows-10-tts-voices-system-wide-to-get-more-of-them/){.reference
  .external} to enable additional language voices on Windows.
- Non-ASCII characters, such as umlaut, are pronounced correctly if you
  select the correct voice.
- Blind players use a number of screen readers, including JAWS, NVDA,
  VoiceOver, Narrator, and more.
- Windows text-to-speech APIs generally perform better than their
  equivalents on other systems (e.g. tts_stop followed by tts_speak
  immediately speaks the new message).
:::
:::::::::

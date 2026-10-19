Emote 5.0 supports global shortcuts on Wayland through your desktop's Global Shortcuts portal. On supported desktops, you can set up the shortcut from Emote without creating a custom launcher shortcut yourself.

## Set up a shortcut in Emote

1. Open the picker. Emote offers shortcut setup the first time you open it.
2. Choose a key combination in your desktop's setup dialog.
3. If you skip or cancel setup, you can try again later from Emote's **Keyboard Shortcuts** dialog.

Once a shortcut is registered, use your desktop's shortcut settings to change, disable or re-enable it. Emote's **Keyboard Shortcuts** dialog shows the registered shortcut.

Support depends on your desktop and its portal backend. If setup is unavailable, use the manual instructions below.

## If you already have a manual shortcut

You can keep using it. Skip or cancel Emote's shortcut setup; Emote remembers that choice and does not keep prompting you.

Emote does not automatically detect, import or remove custom shortcuts you created in your desktop settings. Your existing command still opens the picker. If you choose to register a portal shortcut with the same key combination, your desktop handles the conflict and may ask whether to replace the existing assignment.

## Set up a shortcut manually

Use this method if your desktop does not support the Global Shortcuts portal, if you prefer a custom launcher shortcut, or if you are using Emote 4.x.

Create a custom keyboard shortcut in your desktop settings with the command for your installation:

| Installation | Command |
| --- | --- |
| Snap or native package | `emote` |
| Flatpak | `flatpak run com.tomjwatson.Emote` |

For GNOME:

1. Open **Settings → Keyboard**.
2. Select **View and Customize Shortcuts**, then **Custom Shortcuts**.
3. Add a shortcut named **Emote**, enter the command above, and assign your preferred key combination.

See [GNOME's keyboard shortcut instructions](https://help.gnome.org/gnome-help/keyboard-shortcuts-set) for more details. On other desktops, use their custom keyboard shortcut settings with the same command.

Running the command opens the picker, including when Emote is already running in the background.

## Automatic paste on Wayland

Emote 5.0 also supports optional automatic paste on Wayland desktops that provide the required keyboard-control portal. Enable it in **Preferences** and grant the permission requested by your desktop. This permission is separate from global shortcut setup.

If automatic paste is unavailable or disabled, selecting an emoji still copies it to the clipboard so you can paste it yourself.

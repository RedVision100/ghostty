# Red Vision Host fork: Copy Last Command Output

This document applies only to the Red Vision Host Ghostty fork. The
`copy_last_command_output` action is not documentation for an official upstream
Ghostty release and should not be assumed to exist in another build.

## What the action copies

`copy_last_command_output` copies retained plain-text output for the most recent
shell command. It relies on OSC 133 shell-integration marks to identify the
command boundaries. The command line and the following prompt are excluded.

The action reads the primary terminal screen. It does not treat an alternate
screen application as shell scrollback, so it does nothing while the alternate
screen is active. It can only copy output that is still retained in scrollback;
output that has been discarded by the configured scrollback limit cannot be
recovered.

If there is no copyable command output, the action leaves the current clipboard
unchanged. The current fork's accepted Linux build also reports a successful
copy through its supported notification path; notification presentation is
platform and configuration dependent.

## Configure a shortcut

Ghostty does not add this binding automatically. Add it to your own Ghostty
configuration file if you want it. On Linux, the default location is
`~/.config/ghostty/config.ghostty` when `XDG_CONFIG_HOME` is not set; use the
location reported by `ghostty +show-config` for the running build.

Recommended binding:

```ini
keybind = ctrl+shift+y=copy_last_command_output
```

You may choose another unused shortcut, for example:

```ini
keybind = ctrl+alt+y=copy_last_command_output
```

Choose a binding that does not conflict with your desktop environment, terminal
multiplexer, or application shortcuts. The action name must remain exactly
`copy_last_command_output`.

## Command palette

The action is registered as **Copy Last Command Output** and can be discovered
through Ghostty's command palette where that palette is available. Bind the
palette action in your own configuration if needed:

```ini
keybind = ctrl+shift+p=toggle_command_palette
```

On Linux, the command palette requires libadwaita 1.5 or newer; inspect the
running build with `ghostty +version`. Platform and build support for the
palette are independent of the copy action.

## Shell-integration requirement

The action requires working Ghostty shell integration that emits OSC 133 command
boundaries. It does not infer command output from arbitrary terminal text. If
shell integration is disabled, incompatible, or fails to load, command-boundary
copying is unavailable.

Use only the shell-integration setup documented for your installed Ghostty
build. This fork's acceptance covered Bash; it does not establish compatibility
for SSH sessions, every shell, terminal multiplexer, or remote shell setup.

## Upgrades and restarts

After installing an upgraded Ghostty package, fully stop any existing Ghostty
GTK single-instance process and start Ghostty again before testing this action.
A process resolving to `/usr/bin/ghostty (deleted)` is still running the old
binary and can make newly installed actions appear unavailable.

The application never rewrites a user's configuration to add or change this
binding. Keep configuration choices under user control.

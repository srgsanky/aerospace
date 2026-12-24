# srgsanky's Aerospace configuration

<https://nikitabobko.github.io/AeroSpace/guide.html>

## Installation

```bash
brew install --cask nikitabobko/tap/aerospace
```

## Removing sketchybar

This configuration no longer uses sketchybar. The current workspace and focused app are
shown by the AeroSpace switch tiles (`switch-tile-placement = 'workspace-top-app-on-window'`,
visible while holding `alt-tab` via the workspace switcher). To remove sketchybar from a
machine that still has it:

1. Drop the sketchybar references from `aerospace.toml`:
    - remove `'exec-and-forget sketchybar'` from `after-startup-command`
    - remove the `exec-on-workspace-change` block that triggers
      `sketchybar --trigger aerospace_workspace_change ...`
    - set `outer.bottom = 0` (it was `20` to make room for the bar; windows now use the
      full screen height)
1. Stop and uninstall sketchybar (stopping the brew service is what prevents it from
   restarting at login):

    ```bash
    brew services stop sketchybar
    brew uninstall sketchybar
    ```

1. Optionally remove its config. The config lives in
   <https://github.com/srgsanky/sketchybar>, so the local copy is safe to delete:

    ```bash
    rm -rf ~/.config/sketchybar
    ```

1. Reload AeroSpace:

    ```bash
    aerospace reload-config
    ```

To restore sketchybar later: `brew install FelixKratz/formulae/sketchybar`, clone the
config back to `~/.config/sketchybar`, re-add the two config blocks above, and set
`outer.bottom = 20` again.

## Change Apple settings for best experience

```bash
# Modify settings to avoid showing tiny windows in mission control
defaults write com.apple.dock expose-group-apps -bool true && killall Dock

# Disable "Displays have separate Spaces"
defaults write com.apple.spaces spans-displays -bool true && killall SystemUIServer
```

## Clone the configuration

```bash
mkdir -p ~/.config/
git clone https://github.com/srgsanky/aerospace ~/.config/aerospace
```


| What?                                           | Keybinding                             |
| ----------------------------------------------- | -------------------------------------- |
| Focus **workspace**                             | `alt-1`                                |
| Activate Arc / Chrome / Slack / Outlook / Codex  | `alt-a/c/s/o/x`                        |
| Focus windows                                   | `alt-h/j/k/l`                          |
| Move current window within **workspace**        | `alt-shift-h/j/k/l`.                   |
| Move currently focused window to **workspace**  | `alt-shift-1`                          |
| Switch focus between most recent two workspaces | `alt-tab`                              |
| Switch between tiles and accoridion             | `alt-/` (tiles), `alt-,` (accordion)   |
| Move **workspace** to next monitor              | `alt-shift-tab`                        |
| Swap **workspace** with directional monitor     | `ctrl-shift-tab`, then `h/j/k/l`       |
| Resize                                          | `alt-shift-minus` or `alt-shift-+`     |
| Stop managing window/start managing window      | `alt-shift-o` (out)/`alt-shift-i` (in) |
| Full screen in desktop                          | `alt-shift-f`                          |
| MacOS full screen                               | `alt-shift-t`                          |
| MacOS minimize                                  | `alt-shift-m`                          |
| Enter service mode                              | `alt-shift-;` (exit by using `esc`)    |


## How to add rules for a new app?

List the apps

```bash
aerospace list-apps
# ai.perplexity.comet
```

Add commands to `aerospace.toml`

```toml
[[on-window-detected]]
if.app-id = 'ai.perplexity.comet'
run = ['layout floating', 'move-node-to-workspace 2']
```

Few rules

1. `move-node-to-workspace` has to be the last in a multi-instruction run configuration
1. Only `layout floating`/`layout tiling` are support
1. `check-further-callbacks` is like break statement in switch. No further rule is evaluated if false (the default).


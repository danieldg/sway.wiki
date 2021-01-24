# Implemented

### Fake Fullscreen
* [Original](https://github.com/kennylevinsen/sway/tree/fakefullscreen)
* [Updated](https://github.com/danieldg/sway/tree/fakefullscreen)

### split none
* [PR](https://github.com/swaywm/sway/pull/4935)

### Trigger information in criteria
* `for_window [trigger="map" class="Gitk"] floating enable` - makes all new windows floating, but once you make it tiled it will stay tiled despite reloads, title changes, and other events.
* [PR](https://github.com/swaywm/sway/pull/5662)

### Socket-based labels for clients
* [PR](https://github.com/swaywm/sway/pull/5865)
* [Used for restricting clients from security-relevant interfaces](https://github.com/swaywm/sway/pull/5675)

### Fancy window borders
* [https://github.com/fluix-dev/sway-borders](https://github.com/fluix-dev/sway-borders)

# Ideas

### Additional messages on window actions
* Resize operations
* Floating container moves (position and/or output change)
* Focus changes that don't involve leaf containers (`focus up` binding, defocus due to switch to empty workspace)

### Minimize to scratchpad
* Might belong in a different scratchpad-like area instead
* Wire up "minimize" XDG action and wlr-foreign-toplevel
* Windows should retain the workspace they were minimized from

### Buttons on the window titlebar
* Close windows by mouse (without adding a binding on the entire titlebar)
* Switch workspaces (left/right)
* Minimize (see above)
* Maximize (also known as "move to new workspace and focus that workspace")
* Fullscreen?
* Floating toggle
* Layout type toggle?
* Given this long list of options, a user-customizable set of buttons would be better than a hard-coded list.  Swaybar has a possible useful interface for this.

### Application icon in the titlebar
* FYI: this is a pain to implement
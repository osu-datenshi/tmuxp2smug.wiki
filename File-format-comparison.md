File format written in here is merely based on either generated file from official utility or directly reading the source code.

## Smug Session File

```yml
# define tmux session name here
session: session-name
# define session specific environment variables
env:
  ENV_NAME_1: ENV_VALUE_1
  ENV_NAME_2: ENV_VALUE_2
# define starting directory of a session
root: ~
# define a pre-initializer commands here
before_start:
  - echo 1
  - echo 2
  - echo SUCCESS
# define post-finalzier commands here
stop:
  - echo 'FINISHED (not showed)'
# enforce layout to tiled after N panes created inside a window
# this option is to readjust pane before window layout is applied.
rebalance_panes_after: 5
# define windows and panes here
windows:
  # define window name
  - name: window-1
    root: downloads # can be relative directory
    layout: tiled # set current window layout
    commands: [] # send tmux raw inputs here, omit if necessary
    panes:
    - root: even-deeper # relative directory again
      type: horizontal # split type
      commands: [] # send tmux raw input for specific pane
```

## TmuxP Session File

Annotates which field that is tied directly to the smug config.

```yml
# smug.session
session_name: tmuxp-session
# smug.root
start_directory: ~
# smug.windows
windows:
# smug.windows.name
- window_name: win-1
  # set to focus on attach
  focus: 'true'
  # smug.windows.layout
  layout: tiled
  # set various things about the window
  options:
    keyA: valueA
  # smug.root
  start_directory: ~
  # smug.windows.panes
  panes:
  # set which panel to focus
  - focus: 'true'
    # smug.windows.panes.commands
    shell_command:
    - echo 'HERE'
```
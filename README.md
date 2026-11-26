# Task Coach

A local-first task and reminder bar widget for [Omarchy](https://omarchy.org/).
Add a task, pick its priority and due time, and let Task Coach check in when
it's due.

![Task Coach icon](https://img.shields.io/badge/Omarchy-plugin-00C7B7)

## Features

- Create, edit, complete, undo, and delete tasks
- Choose a priority and an exact local due date and time
- Get an actionable reminder that stays visible until you act or dismiss it
- Mark a task done, say “Not yet”, or snooze it for 30 minutes from the reminder
- Choose a different snooze interval in the task panel
- Track postponements, with progressively stronger playful nudges after repeated
  snoozes
- Play a short desktop sound-theme cue when a due reminder is delivered
- Catch up on overdue tasks after the computer wakes from suspend

## Requirements

- Omarchy with its Quickshell-based shell and notification actions
- Python 3
- `canberra-gtk-play` for the optional sound cue

## Install

```bash
omarchy plugin add https://github.com/Aashutosh31/omarchy-task-coach.git --enable
```

Choose the `right` bar section when prompted. The widget opens the task panel
from its alarm-clock icon.

To remove the plugin:

```bash
omarchy plugin remove aashutosh31.taskcoach
```

Removing the plugin does not delete saved tasks.

## Screenshots

<div align="center">
  <img src="screenshots/task-coach-panel.png" alt="Task Coach task panel in the Omarchy bar" width="49%">
  <img src="screenshots/task-coach-reminder.png" alt="Persistent Task Coach reminder notification with Done, Not yet, and Later actions" width="49%">
</div>

## How reminders work

Due times and snoozes are stored as absolute wall-clock timestamps. The bar
checks every 30 seconds, so a deadline that passes while the computer is
suspended is caught shortly after wake. A reminder cannot display or play while
the computer is asleep.

Due reminders use Omarchy's persistent action notification, with **Done**,
**Not yet**, and **Later · 30 min** actions. The task panel continues to offer
other rescheduling intervals.

## Privacy and storage

Task data stays on the local machine; the plugin makes no network requests. Data
is stored at:

```text
$XDG_DATA_HOME/omarchy-task-coach/tasks.json
```

If `XDG_DATA_HOME` is unset, this is
`~/.local/share/omarchy-task-coach/tasks.json`. The directory and data file are
restricted to the current user. Writes are validated, locked, and committed
atomically. Malformed or oversized data is rejected rather than overwritten.
Task titles are rendered as plain text and are never executed as commands.

## Development and checks

```bash
python3 -m unittest discover -s tests -v
python3 -m py_compile taskcoach.py tests/test_taskcoach.py
omarchy plugin validate .
```

## License

MIT. See [LICENSE](LICENSE).

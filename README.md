# calctl

A command-line interface for GNOME Calendar, powered by Evolution Data Server (EDS). Manage local and connected Google calendars from the terminal without opening the calendar application.

## Requirements

- Linux with Evolution Data Server and an active calendar source
- Python 3 with PyGObject, ECal 2.0, EDataServer 1.2 and ICalGLib 3.0 introspection bindings
- A Google account configured in GNOME Online Accounts if using Google Calendar

The script uses /usr/bin/python3 so it can access system-installed bindings.

## Installation

From the project directory:

```bash
mkdir -p ~/.local/bin
chmod +x calctl
ln -s "$(pwd)/calctl" ~/.local/bin/calctl
calctl calendars
```

Ensure ~/.local/bin is on your PATH. If a link already exists, inspect it before replacing it.

## Quick start

```bash
calctl calendars
calctl default CALENDAR_UID
calctl today
calctl tomorrow
calctl week
calctl agenda --date tomorrow --days 7
calctl search "Research" --date today --days 30
calctl free --date tomorrow --start 09:00 --end 17:00
```

Use a calendar UID from `calctl calendars` for unambiguous selection. The default is stored in `~/.config/calctl/default-calendar`. Run `calctl default` to display it.

## Create an event

```bash
calctl add "Research" --date tomorrow --start 10:00 --end 12:00 --dry-run
calctl add "Research" --date tomorrow --start 10:00 --end 12:00
calctl add "Day off" --date 2026-12-25 --all-day
```

Use `--calendar CALENDAR_UID` to override the default. Optional fields include `--location` and `--description`. Times are local; timed events must end after they start on the same day. Conflicts are checked in the selected calendar before creation. Use `--allow-conflict` to override. Dry runs perform checks but do not write.

## Recurring events

```bash
calctl add "Weekly research" --date 2026-12-21 --start 10:00 --end 11:00 --repeat weekly --count 4 --dry-run
calctl add "Daily review" --date tomorrow --start 09:00 --end 09:30 --repeat daily --until 2026-12-31
calctl add "Fortnightly meeting" --date 2026-12-21 --start 13:00 --end 14:00 --repeat weekly --interval 2 --count 6
```

Recurrence supports daily and weekly rules. Specify either `--count` (including the first occurrence) or inclusive `--until`. The interval defaults to 1. Creation checks up to 1,000 occurrences for conflicts in the selected calendar. Timed series are stored in UTC; local times may shift across daylight-saving transitions.

## Edit and delete

Find event IDs for a specific calendar and date:

```bash
calctl list-ids --calendar CALENDAR_UID --date tomorrow
calctl edit EVENT_UID --calendar CALENDAR_UID --title "Revised" --dry-run
calctl edit EVENT_UID --calendar CALENDAR_UID --title "Revised"
calctl delete EVENT_UID --calendar CALENDAR_UID --dry-run
calctl delete EVENT_UID --calendar CALENDAR_UID --yes
```

Edit supports title, location, description and time changes. To change time, provide `--date`, `--start` and `--end` together. Deletion requires `--yes` unless previewing with `--dry-run`.

### Recurring event scope

```bash
calctl edit EVENT_UID --calendar CALENDAR_UID --scope this --instance 2026-12-23T14:00 --title "Revised" --dry-run
calctl delete EVENT_UID --calendar CALENDAR_UID --scope this --instance 2026-12-23T14:00 --yes
calctl edit EVENT_UID --calendar CALENDAR_UID --scope all --title "Revised" --dry-run
calctl delete EVENT_UID --calendar CALENDAR_UID --scope all --yes
```

Recurring edits and deletes require an explicit scope. `this` targets one occurrence using its original local start time, even if it was moved. `all` targets the series. Whole-series edits preserve existing detached exceptions by restoring them after the master update. Single all-day occurrence changes are not supported. Changing all-day events into timed events is not supported.

## Viewing and availability

- `today`, `tomorrow` and `week` show events across enabled calendars. Week means the next seven days.
- `--duplicates` on these commands displays matching entries separately.
- `agenda`, `search` and `free` accept `--date`, `--days` (1–366) and `--calendar`. Dates accept today, tomorrow or YYYY-MM-DD.
- Search matches event titles case-insensitively.
- Without a calendar filter, agenda, search and free use enabled local and CalDAV event calendars, excluding Holidays in Thailand.
- Free time is calculated from retrieved events, not Google's authoritative free/busy API. All-day events block the day. Default search hours are 09:00–17:00.

## Safety and limitations

Use `--dry-run` before creating, editing or deleting important events. Remote changes depend on the EDS backend and account synchronization. Verify important recurring changes in the calendar application or Google Calendar. Conflict checks are limited to the selected calendar and do not reserve time atomically. A failed exception restoration after a series edit requires manual inspection.

Natural-language parsing and unbounded recurrence are not implemented.

## Command help

```bash
calctl --help
calctl add --help
calctl edit --help
calctl delete --help
calctl agenda --help
```

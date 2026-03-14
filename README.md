# Jira Time Logger Tampermonkey Script

## Overview

Jira Time Logger is a Tampermonkey userscript for Jira Cloud that adds a lightweight floating timer panel for tracking time against Jira issues and writing worklogs directly to Jira.

It is designed for fast personal time tracking with minimal UI friction and supports multiple timers at once.

## Current Features

- Multiple timers tracked at the same time
- One row per Jira issue key
- Start, pause, restart, log, and remove timers
- Bulk log all tracked timers
- Auto-detect the current Jira issue from the page when possible
- Manual issue-key entry, such as `MEAL-123`
- Rounded worklog submission to the nearest minute
- Persistent timer state across page navigation and refresh
- Minimize and hide behavior
- Reopen from the Tampermonkey menu

## How It Works

Each issue has its own timer row.

A timer stores one or more time segments:

- start time
- optional end time

Elapsed time is calculated from the sum of all segments for that issue.

When you log time:

- the timer is paused if needed
- the script calculates total elapsed time
- the time is rounded to the nearest minute
- the script sends a Jira worklog entry using the first segment start time and total rounded duration

## Requirements

- Jira Cloud
- Tampermonkey installed in the browser
- Permission to view issues and log work in Jira
- Time tracking enabled in Jira

## Installation

1. Install Tampermonkey in your browser.
2. Open Tampermonkey and create a new script.
3. Paste in the contents of `jira-time-logger.json`.
4. Save the script.
5. Reload Jira.

## Usage

### Start a timer from the current page

If the current Jira page or side pane contains an issue key, the script will usually auto-fill it into the bottom input field.

- Review or edit the issue key
- Click **Start**

### Start a timer manually

Type a Jira issue key such as:

`MEAL-123`

Then click **Start**.

### Pause or restart

Each timer row shows actions based on its state:

- **Pause** for a running timer
- **Restart** for a paused timer
- **Start** for an idle timer row

### Log a single timer

Click **Log** on a row.

The script opens a confirmation modal showing:

- issue key
- start time
- end time
- elapsed time
- rounded duration

You can optionally add a log message before confirming.

### Log all timers

Click **Log all** in the header.

The script opens a bulk logging modal and submits one Jira worklog per timer.

### Remove a timer

Click **X** on a row.

If the timer has tracked time, the script asks for confirmation before discarding it.

## UI Behavior

### Minimize

Use **Min** to collapse the panel.

### Hide

Use **X** in the header to hide the panel.

The hidden state is persisted. The script can be reopened from the Tampermonkey menu.

## Tampermonkey Menu Actions

The script registers:

- **Show/Hide Time Logger**
- **Clear Timer State**

## File Location

Current script file:

`/Users/steph/ai-projects/Jira/JiraTimeLogger-tampermonkey/jira-time-logger.json`

## Data Model

The script stores state in Tampermonkey storage and falls back to `localStorage` when needed.

Stored state includes:

- timers by Jira issue key
- timer segments
- timer status
- panel UI state

## Limitations

Current version does not yet include:

- transition-after-log or close-issue workflow
- command-style action entry such as `pause MEAL-123`
- daily reporting or summary view
- diagnostics panel in the stacked-timer version
- export/import of timer state or settings
- idle detection or pause-all support
- full resolution of the dashboard interaction issue with other scripts

## Notes on Ordering

Timer rows are currently sorted by Jira issue key for stable display order.

## Troubleshooting

### The panel is hidden

Open it from the Tampermonkey menu using:

- **Show/Hide Time Logger**

### A worklog fails to submit

Check:

- the issue key is valid
- you have Jira permission to log work
- Jira time tracking is enabled

### Current issue does not auto-fill

Some Jira views render issue data differently. If auto-detection fails, manually type the issue key and start the timer.

## Future Enhancements

Planned or discussed future work includes:

- transition-after-log
- command-based timer actions
- daily summary view
- diagnostics/debug panel
- export/import
- idle detection
- better coexistence with other Jira dashboard scripts

## Version

Current README reflects the stacked multi-timer phase:

- Script version: `0.2.0`


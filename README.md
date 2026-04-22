# qqbot-remind-absolute

A QQBot reminder skill for OpenClaw that stores per-user timezones, parses common reminder time expressions locally, and creates real OpenClaw cron jobs for delivery.

## Features

- explicit first-time timezone setup per QQ user
- timezone lookup and update
- one-shot reminders
- recurring reminders
- reminder list and removal
- real delivery through `openclaw cron`
- supports common time expressions such as:
  - `21:30`
  - `21.30`
  - `21点30`
  - `今晚11点`
  - `明天早上8点`
  - `每天早上8点`
  - `工作日9点`
  - `周六晚上10点`

## Structure

- `SKILL.md`
- `scripts/schedule_reminder.py`
- `data/user_timezones.json`
- `references.txt`

## Notes

- This skill is designed for QQ reminder workflows.
- On first use, the user must explicitly set a timezone such as `Asia/Shanghai`.
- Reminder delivery is backed by real OpenClaw cron jobs rather than a purely conversational promise.

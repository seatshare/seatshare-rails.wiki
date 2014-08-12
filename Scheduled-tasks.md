# Reminder Emails

The system emits two kinds of alerts on a schedule to let users know what is happening within their groups.

## daily_reminders

* Scheduled every morning (CST)
* Executed via `application/bin/daily_reminders.sh`
* Sends a list of events for each group for that day to subscribed users (usually just one event)
* Sends nothing if event list is empty

## weekly_reminders

* Scheduled every **Monday** morning (CST)
* Executed via `application/bin/weekly_reminders.sh`
* Sends a list of events for each group for that week to subscribed users
* Sends nothing if event list is empty
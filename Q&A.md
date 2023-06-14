## How to modify configurations?

Use the `config.ini` file in the directory to help you modify your settings.

## How to get `url`?

The `url` in the repo is a test-purpose calendar I set up, and it therefore cannot be modified.

To use your own calendar (either Outlook or iCloud, or more):

For Outlook users, click the settings icon on the web interface (upper right). Then click `View all Outlook settings` followed by `Calendar` then `Shared calendars` on the left. Under `Publish a calendar`, select the calendar you want to publish, select `Can view all details`, then click Publish. Afterwards copy the link that ends with `calendar.ics` and paste it into the config file. You're done!

For iCloud users, head to the settings page of the native calendar app on your iPhone. Make your calendar public, then click `Share` and copy/email the link out. It should start with `webcal://`. Replace this `webcal://` with `https://` and put the link into the config file. Done and done!

## How to remove/add an event to the board?

The board syncs your calendar periodically after a certain period of time (which you can also configure in `config.ini`). You can simply create or delete an event from your calendar, and they should appear on the board within 1-2 minutes with the default settings.

If you don't want to delete the event, create a new calendar on your calendar app and move it there. The board only syncs with calendars that you configure to be public and events on other calendars won't appear.
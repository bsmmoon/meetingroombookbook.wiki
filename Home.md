# MeetingRoomBookBook
## About
This project was a submission to Sephora's internal hackathon.
## How To
### Adding new meeting room
1. Add new calendar from Meeting Room Book Book Google account's calendar
2. Make the calendar public and make the details hidden
3. Copy the calendar ID
4. Add it to the `calendarSrcs` hash in `App.js`. The key will become the name of the button.
### Updating calendar
Run `myFunction` in `calendar.gs` script from Google App Script.
### Enabling Auto Update
Run `initCron` in `calendar.gs` script from Google App Script.
### Disabling Auto Update
Run `removeCron` in `calendar.gs` script from Google App Script.
## Links
- App: https://meetingroombookbook.herokuapp.com/
## Pages
- [[Materials]]

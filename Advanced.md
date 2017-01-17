### Downloading & Building

If you're not familiar with Git and Visual Studio, you may want to start with the [guide](https://github.com/NewSpring/Rock/blob/master/README.md) for NewSpring/Rock.  If you're already familiar with the development environment, then clone the [project](https://github.com/NewSpring/rock-attended-checkin) and add it to your local Rock solution.

Once you build Rock locally, the check-in Blocks will be copied to `~/Plugins/cc_newspring/AttendedCheckin`.  A Plugin migration will also run to add the Attended Check-in workflow, site, and routes to your local database.

```
Note: You can debug or modify the code in the Plugins folder, but you'll need to copy those 
changes back to the source project to prevent them from being overwritten the next time you 
trigger a build process.
```

### Unsupported Options

With the addition of Family Check-in in Rock v6+, not all the check-in area options are currently supported. For example, checking the `Use Same Service Options` or `Prevent Duplicate Check-in` option will have no effect on Attended Check-in.

If any current or future check-in options are enforced through Workflow actions, that will affect Attended Check-in.

### Running a ChromeOS Kiosk

NewSpring runs Attended Check-in every week on ChromeOS kiosks, using the [Asus C201](https://www.asus.com/us/Notebooks/ASUS-Chromebook-C201PA/).  If you're interested in running the same setup, our ChromeOS app and Getting Started guide is available [here](https://github.com/NewSpring/rock-checkin-kiosk).


This program can be administrated. It also has various administrative tasks that must be done every so often or a cron job set to handle that. Just about every aspect of this program can be configured, or at least the parts that matter to most users.

# Maintenance Tasks #
* Cleaning the logs folder. Every time the server is ran it creates a new log file, after a couple of times this can get pretty big.
    * Run `./cleanLogs.sh` from the terminal in this prog's install directory.
* Updating the database for new music. This must be done whenever you add new music to the `resources/songs` directory.
    * Run `./updateDB.sh` or `./HolidayLights.out --updateDB` in the install directory.

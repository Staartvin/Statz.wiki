# Commands
***

Parentheses denote optional arguments, like '(' and ')'.
Triangle brackets ('<' and '>') denote required arguments.

* **/statz help** - Show a list of commands that can be performed.
* **/statz check (player)** - Show a list of stats that are stored for a player. You can click on a stat to get detailed information about that specific stat.
* **/statz info <stat type> (player)** - Show detailed information about a specific stat for a player. Clicking on a stat in /statz check, will secretly perform this command to show you the detailed information. Hence, the both do the same thing.
* **/statz hooks** - Shows a list of plugins that Statz is currently hooked into.
* **/statz transfer** - Transfer data from SQLite database to your MySQL database. This command can come in handy when you have old data after your switch from SQLite to MySQL.
* **/statz transfer reverse** - Transfer data the other way around: from MySQL to SQLite database.

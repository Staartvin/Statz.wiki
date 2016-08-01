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

***
# Permissions
* _statz.check_ - This permission is automatically given to all players. It allows a player to perform **/statz check**.
* _statz.help_ - This permission allows players to perform **/statz help** and is automatically awarded to all players.
* _statz.hooks_ - To be able to perform **/statz hooks**, you'll need this permission. By default, only OP's have this permission.
* _statz.transfer.sqlite_ - To be able to perform transfers with **/statz transfer**, you'll need this command. By default, only OP's get this permission.
* _statz.info_ - This permission allows players to perform **/statz info** and is automatically handed to all players.


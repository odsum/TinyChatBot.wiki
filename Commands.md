### Voting

Vote to close user's broadcast.
`!vote cam nick`

Vote to kick ab user.
`!vote kick nick`

Vote to ban an user.
`!vote ban nick`

### Lockdown 
(Close the room, typically done on room floods by bot itself - closes the room for 3 minutes) If the bot is running on an owner account it will lock the room with no guest mode and a room password else if the bot is a regular moderator account it will move into noguest, no verobose mode and start using pool kick/ban system.

Puts room in noguest mode for X minutes
`!lockdown` 

Creates a lockdown with a password
`!lockup`

### Useful
Enable welcome greetings
`!greet`

Disable message spam protection, will not process repeat text checking.
`!spam`

Only users with accounts allowed in
`!noguest`

Only users in the bot allowed into the room
`!vip`

Set room announcement, default in config.py 
`!announcement `

Bot will reply responses in public or private if false.
`!verobose`


# Commands

>__Note:__ DM commands do not require the use of the prefix.

### Contents
- [commandHandler#ping](#commandHandler#ping)

- [commandHandler#balance](#commandHandler#balance)

- [commandHandler#query](#commandHandler#query)

- [commandHandler#eval](#commandHandler#eval)

## commandHandler#ping
Prints a message with the response time of the bot. An emoji is also posted along with the message depending on the ping.

Ping (ms)  | Emoji
---------- | ------
[0, 200)   | ✅
[200, 300) | 🚧
[300, 500) | 🔻
[500, +∞)  | 😖

## commandHandler#balance
Queries through the local database, retrieves the balance of the user and messages them their balance.

`acceptsFlags: -p, -public`

## commandHandler#query
Runs a custom query. The bot will show you what to do, however this command is advanced; you require SQL knowledge to use it. By default, this command will retrieve the _first_ row that meets the requirements.

>__Note:__ The command is accessible solely by the owner (this might change).

`advanced | acceptsFlags: -p, -public, -all, -a`

## commandHandler#eval
Executes the code you type after the command. This is an advanced command; you require JavaScript knowledge to use it.

>__Note:__ Only accessible by the owner for security reasons.

`advanced`
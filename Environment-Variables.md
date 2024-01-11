Everything is disabled on the bot by default with the exception of RCON, Help, and Monitor cogs. Below is a list of optional environment variables that enable certain cogs with their configuration.

## Optional Environment Variables
Variable | Description
--- | ---
SERVERNAME | The name of the server.
MAXPLAYERS | Maximum number of players allowed on the server.
CURRENTMAP | The current map for your server
ENABLE_LOGGING | Enables the logging on your server. (You must configure FTP Information when enabling this feature!)
CHATLOG_CHANNEL | Channel where you want chat logs to be posted.
KILLFEED_CHANNEL | Channel where you want kill feed to be posted.
ADMINLOG_CHANNEL | Channel where in-game admin commands are logged.
FTP_HOST | Host information for the FTP connection.
FTP_PORT | Port number for the FTP connection.
FTP_USER | Username for FTP access.
FTP_PASS | Password for your FTP account.
ENABLE_INJECTIONS | Enable admin injections for your bot.
PTERO_ENABLE | Enable Pterodactyl Panel support
PTERO_URL | Url to your pterodactyl panel.
PTERO_API | API key generated under your pterodactyl panel account.
PTERO_WHITELIST | Specified discord user ids that can control game servers.
ENABLE_RESTART | Enables the restart cog.
RESTART_SERVERID | UUID for your pterodactyl server.
RESTART_CHANNEL | Channel that restarts will be reported to.
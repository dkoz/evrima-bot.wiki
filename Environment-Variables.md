Everything is disabled on the bot by default with the exception of RCON, Help, and Monitor cogs. Below is a list of optional environment variables that enable certain cogs with their configuration.

## Required Variables
Variable | Description
--- | ---
BOT_TOKEN | Token for running the bot.
BOT_PREFIX | Prefix used for regular chat commands.
RCON_HOST | Host IP address.
RCON_PORT | Port used for RCON on your server.
RCON_PASS | The password you set for RCON.
DEFAULT_GUILDS | The Guild ID where slash commands will appear.

## Optional Environment Variables
Variable | Description
--- | ---
CHATLOG_CHANNEL | Channel where you want chat logs to be posted.
KILLFEED_CHANNEL | Channel where you want kill feed to be posted.
ADMINLOG_CHANNEL | Channel where in-game admin commands are logged.
LINK_CHANNEL | Channel where successful account link will be posted.
ENABLE_LOGGING | Enables the logging on your server. (You must configure FTP Information when enabling this feature!)
FTP_HOST | Host information for the FTP connection.
FTP_PORT | Port number for the FTP connection.
FTP_USER | Username for FTP access.
FTP_PASS | Password for your FTP account.
FILE_PATH | File path to `TheIsle-Shipping.log` file.
ADMIN_FILE_PATH | File path to your `Game.ini` file.
ENABLE_INJECTIONS | Enable admin injections for your bot.
PTERO_ENABLE | Enable Pterodactyl Panel support
PTERO_URL | Url to your pterodactyl panel.
PTERO_API | API key generated under your pterodactyl panel account.
PTERO_SERVER | This unique ID assigned to your Pterodactyl server.
PTERO_WHITELIST | Specified discord user ids that can control game servers.
ENABLE_RESTART | Enables the restart cog.
RESTART_CHANNEL | Channel that restarts will be reported to.
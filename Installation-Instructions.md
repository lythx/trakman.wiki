# Manual Installation

## Video
If you prefer watching tutorials in video formats, check out [this video](https://www.youtube.com/watch?v=hvU5nx0tr5A), which goes in-depth of the installation TRAKMAN, configuring a TMNF server and migrating the database.

## Preface
To be able to use the controller, you obviously need to have a working dedicated server setup first. See [the TM-Forum post](https://web.archive.org/web/20220706181139/https://www.tm-forum.com/viewtopic.php?t=14203) for dedicated server installation instructions.  

## Obtaining the source
First things first, you're going to want to download the code.

### Via Git

1. `git clone https://github.com/lythx/trakman.git --depth 1`.
2. That's it. You can skip to configuration now.

### Via Github


1. Go to the [project main page](https://github.com/lythx/trakman).
2. Click the green button that says "Code".
3. Extract wherever you'd like. Skip ahead to configuration.

## Controller Configuration
Start off by copying the file `.env.example` into `.env`. This config only holds the sensitive information, such as passwords, tokens, etc.

Inside the `.env` file, the configurable values are split into categories:

### Dedicated Server Config
- `SERVER_IP`: IP address of the server
- `SERVER_PORT`: Port used for the server communication from your `dedicated_cfg.txt`
- `SUPERADMIN_NAME`: SuperAdmin name from your `dedicated_cfg.txt`
- `SUPERADMIN_PASSWORD`: SuperAdmin password from your `dedicated_cfg.txt`

### Database Config
You might want to take a look at the [official PostgreSQL docs](https://www.postgresql.org/docs/current/) before setting these.
- `DB_USER`: PostgreSQL database user
- `DB_PASSWORD`: Password for `DB_USER`
- `DB_NAME`: Name of the PostgreSQL database
- `DB_SERVER`: IP address of the database server
- `DB_PORT`: Port used for the database communication (`5432` by [default](https://www.postgresql.org/docs/current/runtime-config-connection.html#RUNTIME-CONFIG-CONNECTION-SETTINGS))

### Controller Config
- `OWNER_LOGIN`: Trackmania (Forever) login of the server owner, the highest privilege user

### Dedimania Config
You do not need to fill this in if you aren't planning to connect to the Dedimania records system.
- `DEDIMANIA_PASSWORD`: Server password or the community code for your game account

### Freezone Config
You do not need to fill this in if your server is not registered in the Freezone.
- `FREEZONE_PASSWORD`: Your Freezone TMWS password

### Webservices Config
You do not need to fill this in if you don't want to use the Trackmania Webservices.
Before configuring this, please see the [wiki page](https://github.com/felacek/trakman/wiki/Trackmania-Web-Services) for Webservices.
- `WEBSERVICES_LOGIN`: Your TMWS login
- `WEBSERVICES_PASSWORD`: Your TMWS password

### Logging Config
- `LOG_LEVEL`: The level of logging (`1` - error, `2` - warn, `3` - info, `4` - debug, `5` - trace)

If you don't plan on using Discord logging, the following settings in this section aren't necessary to fill out, although if you are interested in using this feature, please [take a look at the Discord webhook docs](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) first.
- `DISCORD_LOG_ENABLE`: Enable or disable sending logs to Discord (`YES` or `NO`)
- `DISCORD_LOG_LEVEL`: The level of logging, affects only the webhook (`1` - error, `2` - warn, `3` - info, `4` - debug, `5` - trace)
- `DISCORD_WEBHOOK_URL`: URL for the Discord webhook you've created
- `DISCORD_EMBED_IMAGES`: List of image URLs to be used in Discord embeds
- `DISCORD_TAGGED_USERS`: List of taggable Discord User IDs (e.g.: <@USERID1>, <@USERID2>)

## Controller Launch
After you've configured everything and ensured that no mistakes are to be found around those files, you are finally ready to launch the controller.

### Obtain the project dependencies
Open the terminal (or PowerShell) in the root directory of the project (where you unpacked the code or what directory git cloned it into), after that:
1. Execute `npm i`, this will install all the project dependencies.
2. If you don't have the `npm` command available, but have installed Node, it is likely that it's not in your $PATH. Usually, logging out and back in fixes the problem.

### Build & Launch
1. Execute `npm run build`, this will "compile" the code.
2. Execute `npm run start`, this will run the controller.
3. If it didn't launch, it must have output an error message of some kind. That should be enough for you to figure out what went wrong (otherwise, open an issue).

### Run in the background, relaunch on crash
1. Execute `npm run build`, this will "compile" the code.
2. Execute `npm run daemon`, this will run the controller in the background and relaunch it on crash.
3. To check the controller logs go into the logs folder in the main directory.
3. To restart the controller use `npm run restart`.
4. To stop the controller use `npm run stop`.

## Afterword
Should it crash at any point, make sure to report that in the issues. Possibly a fix is already available via the dev branch (the only branch other than current main).
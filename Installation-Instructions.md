# Installation

## Preface
To be able to use the controller, you obviously need to have a working dedicated server setup first. In case you don't, that's pretty unlucky, as it falls outside the scope of this guide.

## Obtaining the source
First things first, it's likely a great idea to actually download the code.

### Via Git
Probably the preferred method for those with a keyboard.

1. `$ git clone https://github.com/lythx/trakman.git --depth 1`.
2. That's it. You can skip to configuration now.

### Via Github
Way easier solution that requires no use of keyboard. Amazing for the lazy ones.

1. Go to the [project main page](https://github.com/lythx/trakman).
2. Click the huge green button that says "Download the code". I promise, it's not a scam.
3. Extract wherever you'd like. Skip ahead to configuration.

### Via magical powers
Only truly viable if you yourself are a computer with internet access.

1. Obtain the source code, extracting it out of thin air.
2. ???
3. PROFIT. Configuration is up ahead!

## Controller Configuration
Start off by copying the file `.env.example` into `.env`. That config only holds the sensitive information, passwords and what not. You normally want to fill out every entry available, otherwise some of the features may not work entirely.

Inside the `.env` file, the configurable values are split into categories:

### Dedicated Server Config
See [the TM-Forum post](https://web.archive.org/web/20220706181139/https://www.tm-forum.com/viewtopic.php?t=14203) for Dedicated Server installation instructions.
- `SERVER_IP`: IP address of the server
- `SERVER_PORT`: Port used for the server communication (`5000`)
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
- `OWNER_LOGIN`: Trackmania login of the server owner, highest privilege user

### Dedimania Config
If you don't plan on using Dedimania, this section isn't necessary to fill out.
- `DEDIMANIA_PASSWORD`: Server password or the community code for your game account

### Freezone Config
If you don't plan on using Freezone, this section isn't necessary to fill out.
- `FREEZONE_PASSWORD`: Your freezone TMWS password

### Webservices Config
If you don't plan on using TMWS, this section isn't necessary to fill out.
Before configuring this, please see the [wiki page](https://github.com/felacek/trakman/wiki/Trackmania-Web-Services) for Webservices.
- `WEBSERVICES_LOGIN`: Your TMWS login
- `WEBSERVICES_PASSWORD`: Your TMWS password

### Logging Config
- `LOG_LEVEL`: The level of logging (`1` - error, `2` - warn, `3` - info, `4` - debug, `5` - trace)

If you don't plan on using Discord logging, the following lines in this section aren't necessary to fill out.
  
If you want to use the Discord logging feature, please [take a look at the Discord webhook docs](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) first.
- `DISCORD_LOG_ENABLE`: Enable or disable sending logs to Discord (`YES` or `NO`)
- `DISCORD_LOG_LEVEL`: The level of logging, affects only the webhook (`1` - error, `2` - warn, `3` - info, `4` - debug, `5` - trace)
- `DISCORD_WEBHOOK_URL`: URL for the Discord webhook you've created
- `DISCORD_EMBED_IMAGES`: List of URLs for images to be used in Discord embeds
- `DISCORD_TAGGED_USERS`: List of taggable Discord User IDs (e.g.: <@USERID1>, <@USERID2>)

## Controller Launch
After you've configured everything and ensured that no mistakes are to be found around those sacred files, you are finally ready to launch the controller.

### Obtain the project dependencies
Open the terminal (or PowerShell) in the root directory of the project (where you unpacked the code or what dir git cloned it to), after that:
1. Execute `$ npm i`, this will install all the project dependencies.
2. If you don't have the `npm` command available, that means you did not install Node. Read the README.md more thoroughly!

### Build & Launch
1. Execute `$ npm run build`, this will compile the code to JS.
2. Execute `$ npm run start`, this will run the controller.
3. If it didn't launch, it must have output an error message of some kind, that should be enough for you to figure out what went wrong.

## GG
Should it crash at any point, make sure to report that in the issues. Possibly a fix is already available via the dev branch...
# Migration
## Preface
There's already a script that does all the hard work for you, the only user input needed in this case is the database creation.

It is assumed you're migrating from XASECO, by the way. FAST isn't and will not be supported.

## Create the database you want to migrate to
There's plenty of tutorials all over the internet that will teach in you great detail on this topic. This isn't one of them.

## Obtain the script source
You can get the files [here](https://github.com/wsrvn/xaseco-database-migration).

### Via Git
1. `$ git clone https://github.com/wsrvn/xaseco-database-migration.git --depth 1`.
2. Now, see the script [settings](#settings).

### Via Github
1. Go to the [project main page](https://github.com/wsrvn/xaseco-database-migration).
2. Click the huge green button that says "Code".
3. Extract wherever you'd like. Skip ahead to see the script [settings](#settings).

## Settings
There's not many, but you'd really like them to be correct.

### MySQL Settings
- `MYSQL_HOST`: MySQL database host
- `MYSQL_USER`: MySQL database user
- `MYSQL_PASSWORD`: MySQL database user password
- `MYSQL_DATABASE`: MySQL database name

### PostgreSQL Settings
- `POSTGRES_HOST`: PostgreSQL database host
- `POSTGRES_USER`: PostgreSQL database user
- `POSTGRES_PASSWORD`: PostgreSQL database user password
- `POSTGRES_DATABASE`: PostgreSQL database name
- `POSTGRES_PORT`: PostgreSQL database host port

### Migration Settings
- `MIGRATE_PLAYERS`: Whether to migrate the `players` table. Note that this one is mandatory (`YES` or `NO`)
- `MIGRATE_RECORDS`: Whether to migrate the `records` table (NOT `rs_times`) (`YES` or `NO`)
- `MIGRATE_VOTES`: Whether to migrate the `rs_karma` table (`YES` or `NO`)
- `MIGRATE_BEST_SECTORS`: Whether to migrate the `secrecs_all` table (ONLY if you're using the secrecs plugin) (`YES` or `NO`)
- `MIGRATE_ALL_SECTORS`: Whether to migrate the `secrecs_own` table (ONLY if you're using the secrecs plugin) (`YES` or `NO`)
- `MIGRATE_DONATIONS`: Whether to migrate the `players_extra.donations` table (`YES` or `NO`)

## Launch
Make sure the provided data is correct. Otherwise it won't do anything for obvious reasons.

### Get dependencies
Open the terminal/ps/cmd in the root directory of the project, then:
1. Execute `$ npm i`, this will install all the dependencies.
2. If you don't have the `npm` command available, that means you did not install Node, or there has been some error. Read the README.md again, and make sure you've got everything right.

### Migrate
1. `$ node Migrate.mjs`.
2. Wait until it's complete.

## GG
If no errors popped up, that means the migration (likely) went smoothly. You can now proceed to the [controller installation page](https://github.com/lythx/trakman/wiki/Installation-Instructions) (in case you haven't already).
# How to install & develop with Ghost 1.0

## Installation

<pre>
<b>git clone git@github.com:TryGhost/Ghost.git ghost</b>
    download the Ghost code base
<b>cd ghost</b>
    navigate to the downloaded code base
<b>npm run init</b>
    a script for the following commands: 
    npm install -g knex-migrator ember-cli grunt-cli && npm install && grunt init
</pre>

## Start and build Ghost

<pre>
<b>grunt dev</b>
    will start Ghost and auto reload/rebuild server- and clientside on changes
<b>grunt build</b>
    will rebuild the client
<b>node index.js</b>
    alternative way to start the Ghost server (won't build the client)
<b>MODE=long node.index.js</b>
    logging is expanded, very useful if you debug
<b>DEBUG=ghost:* node index.js</b>
    show all Ghost debug logs, very useful if you debug
</pre>

## Blog setup
The blog setup requires you to start Ghost and navigate to e.g. `localhost:2368/ghost`.
You have to go through three steps to get access to the Ghost admin panel.
The blog is running in `UTC` timezone by default. You can change the timezone by clicking `Settings-General-Site Timezone`.

## Database
We are using [knex-migrator](https://github.com/TryGhost/knex-migrator) to initialise, reset or migrate the database. As developer you often need to reset your database and recreate.

<pre>
<b>knex-migrator init</b>
    will create and initialise the target database
<b>NODE_ENV=production knex-migrator init</b>
    will create and initialise the target database for production
<b>knex-migrator reset</b>
    will reset your database
<b>knex-migrator health</b>
    will tell you if your database is healthy
</pre>

## Configuration
By default, you don't have to change any configuration. But it's good to know what you can change.
If you want to change anything, please create a `config.development.json` file in your Ghost root. 
You can find all configuration files in `core/config`. You can override any config except of the `overrides.json`.

### Database
Ghost supports `MySQL` and `sqlite3`. `sqlite3` is default for development.
Changing it to `MySQL` requires you to add:

```
"database": {
    "client": "mysql",
    "connection": {
        "host"     : "127.0.0.1",
        "user"     : "your-user",
        "password" : "your-password",
        "database" : "your-database"
    }
}
```

The default `encoding` is `utf8mb4`.

### Auth strategy
By default Ghost uses remote authentication. Alternatively you can tell Ghost to use the local password authentication, which won't talk to the OAuth service.

```
"auth": {
    "type": "password"
}
```

## Testing

### server

<pre>
<b>grunt test:core/test/unit/scheduling/SchedulingDefault_spec.js</b>
    run a single test
<b>grunt test-all</b>
    run all tests
<b>NODE_ENV=testing-mysql grunt test-all</b>
    run all tests with MySQL
<b>grunt lint</b>
    run jscs/jshint
</pre>

### client
This requires you to navigate to `core/client`.

```
ember test
```

## Git Workflow

See https://github.com/TryGhost/Ghost/wiki/Git-workflow.

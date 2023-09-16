**NOTE:** These were the steps taken to setup a development environment on Debian 12 Operating System, hence it might be different for MacOS or Windows, and modifications might be needed...

# Prerequisites

1. **Install [Docker](https://www.docker.com/).**

Docker is used to create a container _(virtual machine)_ to test the application.<br>This ensures that the application's functionality remains the same, even on different Computers or Operating Systems.

> `Docker version 24.0.5`, but any newer version should work as well.

## Setting Environment Variables

Set some environment variable for database connections:

Create a `.env` file in the project directory, with the following contents:
```
SINGADRIVE_POSTGRES_USERNAME=SampleMan
SINGADRIVE_POSTGRES_PASSWORD=SamplePass

PGADMIN_EMAIL=something@outlook.com
PGADMIN_PASSWORD=your_password
```

> Then first 2 variables is for PostgreSQL connections.<br>The middle is for mongodb.<br>The final pair is for PgAdmin4 _(Used to view your PostgreSQL database)_.

# Run Application

Simply run `docker compose --env-file .env up --build` at the root folder.

> Visit http://localhost:8080/ for PgAdmin4 web interface.

## Potential Issues

### Port Conflicts

The following ports are taken respectively:
* 5432 by PostgreSQL
* 27017 by MongoDB
* 8080 by PgAdmin4

Ensure that none of these ports are in use by your computer _(localhost)_.
 
# Using PgAdmin

PgAdmin can be used to inspect the PostgreSQL database,

1. Ensure that the project is running.
2. Go to [http://localhost:8080/](http://localhost:8080/).
3. Login with the email and password set from `PGADMIN_EMAIL` and `PGADMIN_PASSWORD`. _(The environment variables)_

> Now you are logged in to PgAdmin4, we will need to connect to the PostgreSQL server:

4. On the top bar, click `Object` -> `Register` -> `Server`, then a new menu should pop-up.
5. `Name` can be anything that helps you identify the server.
6. Navigate to `Connection` tab,
7. `Host Name/Address` is `localhost`.

> By default it should be `localhost`.<br>But if you get an error related to _'server not found'_, you may try the container name `singadrive-database-postgres-1`...

8. `Username` and `Password` is the `SINGADRIVE_POSTGRES_USERNAME` and `SINGADRIVE_POSTGRES_PASSWORD` set in your environment variable respectively.
9. Done, the server should be displayed in your PgAdmin4, and you can browse through the database. _(The database name is `melon_brain_db`)_

## User Web Application

See [SingaDrive Web](https://github.com/Juicy-Lemonberry/SingaDrive-Web) repo to see how to setup the user web application.
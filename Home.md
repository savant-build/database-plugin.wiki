The Savant Dependency Management Plugin provides the ability to work with project dependencies. The features of the plugin are also the public methods of the plugin class so you can refer to the JavaDoc (https://inversoft.github.io/savant-database-plugin/index.html) for more information.

**LATEST VERSION: 0.2.0**


# Loading the Plugin

Here is how you load this plugin:

```groovy
database = loadPlugin(id: "org.savantbuild.plugin:database:0.2.0")
```

# Configuring the Plugin

The Database Plugin has a number of configuration options that are stored in the DatabaseSettings object instance inside the plugin. There are a couple of settings that are required. Other settings have defaults that should work for you, but you can change anything you want. The configuration settings are:

| name | description | type | required |
| ---- | ----------- | ---- | -------- |
| type | The database type (currently must be either **mysql** or **postgresql**) | String | true |
| name | The database name. Defaults to the name of the project with some minor tweaks to make a valid database name | String | false |
| createArguments | Additional arguments passed to mysql or psql when creating the database | String | false |
| createUsername | The user used to create the database. Defaults to **root** for MySQL or **postgres** for PostgreSQL | String | false |
| compareUsername | The user used to connect to the database when comparing databases. Defaults to **dev** | String | false |
| comparePassword | The password used to connect to the database when comparing databases. Defaults to **dev** | String | false |
| grantUsername | The user that is granted permissions to the project database. Defaults to **dev** | String | false |
| grantPassword | The password that is used for the grant user. Defaults to **dev** | String | false |


# Creating the Database

The **createDatabase**,  **createMainDatabase** and **createTestDatabase** methods on the plugin allow you to create the project databases. The **createDatabase** method creates a database using the **name** setting. The **createTestDatabase** creates a database using the project name appended with **_test** as the name. For example, if your project is named **foo-bar** this will create a database named **foo_bar_test**.  The **createMainDatabase** creates a database using the project name appended as the name. For example, if your project is named **foo-bar** this will create a database named **foo_bar**.

Here is how you call these methods:

```groovy
database.settings.type = "mysql"
database.settings.name = "foo-bar"
database.createDatabase()

database.createMainDatabase()

database.createTestDatabase()
```

# Executing Scripts

The **execute** method allows you to execute arbitrary SQL scripts on a database. This uses the command-line tools rather than JDBC, which means that handling stored procedures and complex SQL is much simpler. Here is how you call this method:

```groovy
database.settings.name = "foo-bar"
database.settings.type = "mysql"
database.execute(file: "foo.sql")
```

This will use the user **dev** to execute the script since that is the **grantUsername** setting. For MySQL, it will also use the **grantPassword** setting to execute the script.

However, PostgreSQL doesn't allow passwords to be passed in via the command-line. Therefore, you must setup a **~/.pgpass** file in your home directory to configure the password to use. This file should look something like this:

```
localhost:5432:*:postgres:password
localhost:5432:*:dev:dev
```

# Comparing Databases

Often you need to verify that your database migrations work correctly. To accomplish this, you can compare two different database to ensure that they are identical. The Database Plugin uses Liquibase to compare databases. You can use the **compare** or **ensureEqual** methods to compare databases.

The **compare** method returns a DiffResult object that contains the results of the comparison. The **ensureEqual** method fails the build if the databases aren't equal.

Here is how you call these methods:

```groovy
database.settings.type = "mysql"
database.settings.compareUsername = "dev"
database.settings.comparePassword = "dev"
def result = database.compare(left: "database1", right: "database2)
result.areEqual()
result.getReferenceSnapshot().getDatabase().close()
result.getComparisonSnapshot().getDatabase().close()
```

```groovy
database.settings.type = "mysql"
database.settings.compareUsername = "dev"
database.settings.comparePassword = "dev"
database.ensureEqual(left: "database1", right: "database2)
```
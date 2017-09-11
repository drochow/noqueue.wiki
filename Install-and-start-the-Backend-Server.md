# Installing and starting the server

## Installing the server

### Preparing the environment

Install sbt

clone our project

set up a PostgresSQL-Database (a Wiki-Page for this is planned)

### Finding the server

go to the backend-directory of the project in a console

    cd path/to/project/backend

here everything that contains to the server is located

### Configuring the Database-Connection

set correct databse connection parameters in conf/application.conf

in the application.conf file you will find the following settings

    bonecp {
      pool = "bonecp"
      url = "jdbc:postgresql://localhost/noqueue"
      properties {
        user="noqueue"
        password=""
        databaseName="noqueue"
        serverName="localhost"
      }
    }

if necessary change the url and properties to successfully connect to your database

### Optional: Installing dependencies

most of the sbt tasks our project supports downloads the necessary dependencies

    // for example
    sbt test

since 'sbt run' also resolves the dependecies you do not necessarily need to do this now

## Starting the server

### Starting the server

to start our server run the run task in the backend directory

    sbt run

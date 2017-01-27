Install sbt

clone our project

set up a PostgresSQL-Database

go to the backend-directory of the project with command shell

    cd path/to/project/backend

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

most of the sbt tasks our project supports downloads the necessary dependencies

    // for example
    sbt test

to start our server run the run task in the backend directory

    sbt run



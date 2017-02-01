Project Structure 

* **backend**
  * **app** 
    * **api** ---------------_rest-api specific interfaces, classes & helpers_
      * **jwt** -----------_utils for json web tokens_
    * **controllers**--------_this package contains all the controllers and actions who build the rest interface for our _api_
    * **models** ---------_domain logic and database access layer_
      * **db** -----------_entities, slick table definitions, dal, db driver_
    * **modules** -------- _module specific configurations_
    * **services** -------_external services_
    * **utils** ----------_error helpers and error handler_
  * **bin** --------------_activator_
  * **conf** -------------_application configuration files_
  * **libexec** ----------_activator jar_
  * **logs** -------------_contains application log_
  * **project** ----------_further configurations like used plugins_
  * **test** -------------_test suites_ 
  * **build.sbt** --------_scala build tool configuration_

***
## api
 


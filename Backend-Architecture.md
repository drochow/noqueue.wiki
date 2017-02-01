***
### apiProject Structure 

* **backend**
  * **app** 
    * **api** ---------------_rest-api specific interfaces, classes & helpers_
      * **jwt** -----------_utils for json web tokens_
    * **controllers**--------_controllers & actions_
    * **models** ---------_domain logic and database access layer_
      * **db** -----------_entities, slick table definitions, dal, db driver_
    * **modules** -------- _module specific configurations_
    * **services** -------_external services_
    * **utils** ----------_error helpers and error handler_
  * _bin  --------------activator_ **(not relevant)**
  * **conf** -------------_application configuration files_
  * _libexec ----------activator jar_ **(not relevant)**
  * **logs** -------------_contains application log_
  * _project ----------further configurations like used plugins_ **(not relevant)**
  * **test** -------------_test suites_ 
  * **build.sbt** --------_scala build tool configuration_

***
## api
 


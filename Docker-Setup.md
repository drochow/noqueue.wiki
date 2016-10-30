1. Download and Install Docker Tools from: https://www.docker.com/products/docker#/mac

2. Follow instructions to install docker and verify that docker is runnig correctly

3. Install Postgres Docker Instance:
`$ docker run --name noqueue-postgres -e POSTGRES_PASSWORD=noqueue -d postgres`

4. Verify that the container is running 
`$ docker ps`

6. `$ docker run -it --rm --link noqueue-postgres:postgres postgres psql -h postgres -U postgres` Password="noqueue"

7. run sql located in `server/db_init`

8. disconnect from postgres `$ \q`

9. create a network: `$ docker network create noqueue`

10. add container to network: `$ docker network connect noqueue noqueue-postgres`

11. inspect network and get IP: `$ docker network inspect noqueue`

12. take the ip of the postgres container (should be something like "172.18.0.2") and place it in the db.default.url section in `server/conf/application.conf`

13. goto /server

14. dockerize the app using the SBT plugin: `sbt docker:publishLocal`

15. start the container establishing a connection to the postgres sql: `$docker run --net=noqueue --link=noqueue-postgres:postgres -p 9000:9000 noqueue:1.0-SNAPSHOT`




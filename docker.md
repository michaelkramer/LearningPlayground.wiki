# Docker-compose YML

### PostgreSQL

* **Default Port**: `5432`

##### Postgres-learning-playground
This is the database

```
postgres-learning-playground:
  image: mdillon/postgis:9.6
  ports:
    - "5540:5432"
  volumes_from:
    - pgdata-learning-playground
  environment:
    POSTGRES_USER: db
    POSTGRES_PASSWORD: db
    POSTGRES_DB: db
```

* line 1: Name your this is your **Service** so I'm using `postgres-learning-playground`
* line 2: This is the image we would like to use. `image: mdillon/postgis:9.6`
* line 3-4: Setting the port. `5540:5432` Forwards the exposed port `5432` on the container to port `5540` on the host machine.
* line 5-6: This is the volumn that we store the `data` files.
* line 7-10: This is setting the enviroment data.

##### Pgdata-learning-playground
This is the storage location for the database

```
pgdata-learning-playground:
  image: busybox
  volumes:
    - /data
```

* line 1: The **Service**
* line 2: The image `busybox` here is the docs for that. https://hub.docker.com/_/busybox/
* line 3-4: I think it's just the folder structure. aka `/data`

##### Pgweb-learning-playground
This is a GUI for postgres

```
pgweb-learning-playground:
  image: sosedoff/pgweb
  container_name: pgweb-learning-playground
  ports:
    - "8071:8081"
  links:
    - postgres-learning-playground:postgres-learning-playground
  environment:
    - DATABASE_URL=postgres://db:db@postgres-learning-playground:5432/db?sslmode=disable
```

* line 1: The **Service**
* line 2: The image `pgweb` here is the docs for that. https://github.com/sosedoff/pgweb
* line 3: This is the container's name
* line 4-5: The ports
* line 6-7: Which container would you like to link this to?
* line 8-9: This is setting the enviroment data.

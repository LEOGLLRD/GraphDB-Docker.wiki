
# By cloning the repository
_First clone the repository locally : \
```git clone https://github.com/LEOGLLRD/GraphDB-Docker.git``` \
Or download it : [GraphDB-Docker](https://github.com/LEOGLLRD/GraphDB-Docker/archive/refs/heads/several-services-dockercompose.zip) \
<br>
_Create the volume that will be used for the project : \
```docker volume create [VOLUME_NAME]``` \
<br>
_Then modify the variables in the python service : NUMBER_OF_USERS, NEW_USERS_PATTERN, and VOLUME_NAME
```
services:
  init:
    build:
      dockerfile: Dockerfile-init
    volumes:
      - shared-volume:/shared-volume
    networks:
      - graphdbnetwork


  graphdb:
    build:
      dockerfile: Dockerfile-graphdb
    ports:
      - "0:7200"
    volumes:
      - type: volume
        source: shared-volume
        target: /graphdb-project
        volume:
          subpath: graphdb-project

    container_name: "graphdb"
    networks:
      - graphdbnetwork
    depends_on:
      - init

  python:
    build:
      dockerfile: Dockerfile-python
    volumes:
      - type: volume
        source: shared-volume
        target: /graphdb-project
        volume:
          subpath: graphdb-project
    container_name: "python"
    ports:
      - "0:8000"
    networks:
      - graphdbnetwork
    environment:
      PYTHONUNBUFFERED: 1
      NUMBER_OF_USERS: [NUMBER_OF_USERS]
      NEW_USERS_PATTERN: [NEW_USERS_PATTERN]
    depends_on:
      - init


  mysql:
    build:
      dockerfile: Dockerfile-mysql
    ports:
      - '0:3306'
    volumes:
      - type: volume
        source: shared-volume
        target: /docker-entrypoint-initdb.d
        volume:
          subpath: graphdb-project/mysql/init
      - type: volume
        source: shared-volume
        target: /docker-entrypoint-startdb.d
        volume:
          subpath: graphdb-project/mysql/start
      - type: volume
        source: shared-volume
        target: /graphdb-project
        volume:
          subpath: graphdb-project
    environment:
      - MYSQL_Database=database
      - MYSQL_ROOT_PASSWORD=root
      - BITNAMI_DEBUG=true
    stop_grace_period: 30s
    networks:
      - graphdbnetwork
    depends_on:
      - init


volumes:
  shared-volume:
    name: "[VOLUME_NAME]"
    external: true
  mysql:

networks:
  graphdbnetwork:
```
<br>

_Before running the docker compose command, you must set up a file structure in the volume. You can find it the in the files you imported from the repository. It's named "graphdb-project.zip". \
You must unzip it at the root of the volume. \
<br>
_Finally you can run : \
```docker-compose up```

# By using the images from Docker Hub
There's no need to clone the repository. \
You must create your volume and set up the file structur as in the **By cloning repository** section. \
And you just need to use this Docker compose file and setting the variables inside :
```
services:
  init:
    image: leogaillard/graphdb-init:latest
    volumes:
      - shared-volume:/shared-volume
    networks:
      - graphdbnetwork


  graphdb:
    image: leogaillard/graphdb-graphdb:latest
    ports:
      - "0:7200"
    volumes:
      - type: volume
        source: shared-volume
        target: /graphdb-project
        volume:
          subpath: graphdb-project

    container_name: "graphdb"
    networks:
      - graphdbnetwork
    depends_on:
      - init

  python:
    image: leogaillard/graphdb-python:latest
    volumes:
      - type: volume
        source: shared-volume
        target: /graphdb-project
        volume:
          subpath: graphdb-project
    container_name: "python"
    ports:
      - "0:8000"
    networks:
      - graphdbnetwork
    environment:
      PYTHONUNBUFFERED: 1
      NUMBER_OF_USERS: [NUMBER_OF_USERS]
      NEW_USERS_PATTERN: [USERS_PATTERN]
    depends_on:
      - init


  mysql:
    image: leogaillard/graphdb-mysql:latest
    ports:
      - '0:3306'
    volumes:
      - type: volume
        source: shared-volume
        target: /docker-entrypoint-initdb.d
        volume:
          subpath: graphdb-project/mysql/init
      - type: volume
        source: shared-volume
        target: /docker-entrypoint-startdb.d
        volume:
          subpath: graphdb-project/mysql/start
      - type: volume
        source: shared-volume
        target: /graphdb-project
        volume:
          subpath: graphdb-project
    environment:
      - MYSQL_Database=database
      - MYSQL_ROOT_PASSWORD=root
      - BITNAMI_DEBUG=true
    stop_grace_period: 30s
    networks:
      - graphdbnetwork
    depends_on:
      - init


volumes:
  shared-volume:
    name: "[VOLUME_NAME]"
    external: true
  mysql:

networks:
  graphdbnetwork:
```

_Finally you can run : \
```docker-compose up```

# By using Portainer Templates
_First you need to create the template, by going through **Templates > Custom > Add Custom Template**. \

<img width="817" alt="image" src="https://github.com/user-attachments/assets/51d3fa8a-1f00-40a6-b2d8-4e1c5cedcd27" />
<br><br>
 Then in the **Web Editor** past the following docker compose : <br> <br>

```
services:
  init:
    image: leogaillard/graphdb-init:latest
    volumes:
      - shared-volume:/shared-volume
    networks:
      - graphdbnetwork


  graphdb:
    image: leogaillard/graphdb-graphdb:latest
    ports:
      - "0:7200"
    volumes:
      - type: volume
        source: shared-volume
        target: /graphdb-project
        volume:
          subpath: graphdb-project

    container_name: "graphdb"
    networks:
      - graphdbnetwork
    depends_on:
      - init

  python:
    image: leogaillard/graphdb-python:latest
    volumes:
      - type: volume
        source: shared-volume
        target: /graphdb-project
        volume:
          subpath: graphdb-project
    container_name: "python"
    ports:
      - "0:8000"
    networks:
      - graphdbnetwork
    environment:
      PYTHONUNBUFFERED: 1
      NUMBER_OF_USERS: {{ NUMBER_OF_USERS }}
      NEW_USERS_PATTERN: {{ USERS_PATTERN }}
    depends_on:
      - init


  mysql:
    image: leogaillard/graphdb-mysql:latest
    ports:
      - '0:3306'
    volumes:
      - type: volume
        source: shared-volume
        target: /docker-entrypoint-initdb.d
        volume:
          subpath: graphdb-project/mysql/init
      - type: volume
        source: shared-volume
        target: /docker-entrypoint-startdb.d
        volume:
          subpath: graphdb-project/mysql/start
      - type: volume
        source: shared-volume
        target: /graphdb-project
        volume:
          subpath: graphdb-project
    environment:
      - MYSQL_Database=database
      - MYSQL_ROOT_PASSWORD=root
      - BITNAMI_DEBUG=true
    stop_grace_period: 30s
    networks:
      - graphdbnetwork
    depends_on:
      - init


volumes:
  shared-volume:
    name: "shared-volume"
    external: true
  mysql:

networks:
  graphdbnetwork:
```
Set up the your template title and description, and then the docker compose variables name, description and default value in **Variable definition**.
Set up the **Access Control** and then you can press **Create custom template**. \
<br>
You can now create your stack by going through **Templates > Custom > GraphDB**. \
<br>
<img width="424" alt="image" src="https://github.com/user-attachments/assets/521b344b-c5d3-4855-9503-25ef4508682e" />
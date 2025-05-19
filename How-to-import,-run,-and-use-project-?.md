# Import the project

## By cloning the repository
_First clone the repository locally : <br>
```git clone https://github.com/LEOGLLRD/GraphDB-Docker.git``` <br>
Or download it : [GraphDB-Docker](https://github.com/LEOGLLRD/GraphDB-Docker/archive/refs/heads/several-services-dockercompose.zip) <br>
<br>
_Create the volume that will be used for the project : <br>
```docker volume create [VOLUME_NAME]``` <br>
<br>
_Refer to the [Use the project](#use-the-project) to run the stack.
## By using the images from Docker Hub
There's no need to clone the repository. <br>
You must create your volume and set up the file structur as in the **By cloning repository** section. <br>
And you just need to use this Docker compose file :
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

_Refer to the [Use the project](#use-the-project) to run the stack.

## By using Portainer Templates
_First you need to create the template, by going through **Templates > Custom > Add Custom Template**. <br>

<img width="817" alt="image" src="https://github.com/user-attachments/assets/51d3fa8a-1f00-40a6-b2d8-4e1c5cedcd27" />
<br><br>
 Then in the **Web Editor** past the following docker-compose.yml : <br> <br>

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
Set up your template title and description, and then the docker compose variables name, description and default value in **Variable definition**. <br>
Refer to [VARIABLES](#variables) section in order to understand the meanings of those variables. <br>
Set up the **Access Control** and then you can press **Create custom template**. <br>
# Run the project
## Before running the stack
Before running the stack, it excepts the volume to be properly set up. More precisely it excepts a precise file structur. You must deposit at the root of your volume the extraction of the following archive : [graphdb-project.zip](https://github.com/LEOGLLRD/GraphDB-Docker/archive/refs/heads/several-services-dockercompose.zip)
## From Portainer 
You can create a new stack based on the GraphDB template by going through **Templates > Custom > GraphDB**. \
<br>
<img width="424" alt="image" src="https://github.com/user-attachments/assets/521b344b-c5d3-4855-9503-25ef4508682e" />
## Not from Portainer
If you imported the project by cloning the repository, or using Docker compose with Docker Hub stored images, you must set up the variables inside the Docker Compose file. <br>
The variable, that you must modify are : NUMBER_OF_USERS, NEW_USERS_PATTERN, and VOLUME_NAME. 
### Variables
#### NUMBER_OF_USERS
This variable is used to define how many GraphDB users will be created during the set up. <br> 
The default value is "20"
#### NEW_USERS_PATTERN
This variable is the pattern used to create the new GraphDB users. The "#" character is replaced by an incremental value. For example if you create 2 users with the pattern "users#", user01 and user02 will be created. <br>
The default value is "user#".
#### VOLUME_NAME
It is the name of the used volume for the project. Even though it has a default value that is "volume_name", the volume referenced in the docker compose must exists. So it's needed to use the name that you used to create your volume or an error will occur. 

<br>
Now you can use ```docker-compose up```.

# Use the project
You can directly access to GraphDB through a web browser with the address and the port that you can find on Portainer for the container. If you are not using Portainer you can get the address and the port by using the command ```docker port <graphdb-container-name>```. Once on GraphDB, log in as Admin or user and enjoy ! <br>
The Admin's password can be found at the end of the logs of the Init container. Or in the volume at `/graphdb-project/python` inside the `config.ini` file, containing all the passwords of the different containers and some parameters (Do not modify any value directly in this file or you will break your stack). For the not admin users, their credentials depends on the Pattern you used to create them. If your pattern was `user#` and you set the number of users at 2, the credentials are (username, password) : 
* `user01`, `user01`
* `user02`, `user02`
<br><br>
In GraphDB there are two kind of users : The Admin and the others. Admin has all the rights, and each other user, has all the rights on his repository. They cannot create new repository, and it can be annoying. To enable them to create repositories—particularly OnTop repositories and custom ruleset repositories—the Python container has been modified. It now offers two web forms to facilitate these actions. 

The Python container hosts a Django service, used to permit to users to create repositories. As for GraphDB, use `docker port <graphdb-container-name>` to get the mapped port of the Django service. Django offers two pages : `<HOST>:<DJANGO-PORT>/customruleset` to create a new repository with a custom ruleset, 

<img width="509" alt="image" src="https://github.com/user-attachments/assets/d21465d5-b193-4bfc-bd66-52c3ab3f6204" />


and `<HOST>:<DJANGO-PORT>/ontoprepo` to create a new Ontop repository.

<img width="476" alt="image" src="https://github.com/user-attachments/assets/ebbbf0d1-f174-445b-b90f-a8e99326ab85" />

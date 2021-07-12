# **Docker-compose Command List**
A **.yml** document to incorporate more than one images in the same project

## Configuration
- Specify docker-compose version
    ```
    version:'[version_number]'
    ```
- Specify services  
    We can write the images that we'll use in our project (In this case me need a node.js and MongoDB images).
    **Node image settings**
    Specify an image's name:
    ```
        container_name: container_name
    ```
    Update with every change and save:
    ```
    restart: always
    ```
    Build in current directory:
    ```
    build: .
    ```
    Specify ports:
    ```
    ports:
        - "local_port":"container_port"
    ```
    Linking with another image:
    ```
    links:
        - another_image_name
    ```
    Using volumes to keep changes locally and in our container
    ```
    volumes:
        - local_path : container_path
    ```
    **Mongo image settings**
    Specify an image's name:
    ```
        container_name: container_name
    ```
    Linking image:
    ```
    image: image_name
    ```
    Specify ports:
    ```
    ports:
        - "local_port":"container_port"
    ```
    To deactivate console logs during execution:
    ```
    logging:
        driver:
            none
    ```
    
## At the end we have a **docker-compose.yml** with this view
Example to Node-MongoDB's docker-compose.yml file:
```
version : '3'
services:
    server:
        container_name: server_docker
        restart: always
        build: .
        ports:
            - "3000:3000"
        links:
            - database
        volumes: 
            - .:/usr/src/app
    database:
        container_name: database_mongo
        image: mongo
        ports:
            - "27017:27017"
        logging:
            driver:
                none
```


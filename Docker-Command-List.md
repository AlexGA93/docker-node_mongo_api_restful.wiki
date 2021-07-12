# **Docker Command List**
## Image Command List
- Create our image
    ```
    docker build <path>  
    ej: docker build .
    ```
- Visualize image list   
    ```
    docker image ls
    ```
- Remove image by Id
    ```
    docker image rm <image_id>
    ```
- Remove all images
    ```
    docker rmi $(docker images -aq) 
    ```
## Container Command List
**1. Creating**
- Create a container by image's name
    ```
    docker build -t [image_name] .
    ```
**2. Visualize**
- Visualize container list
    ```
    docker container ls
    ```
- Visualize container list(stopped or not)
    ```
    docker ps -a
    ```
- Visualize container's ids
    ```
    docker ps -aq
    ```
**3. Start and Stop**
- Start a stopped container
    ```
     docker start [id_contenedor]
    ```
- Stop more then one container instances
    ```
    docker stop $(docker ps -aq)
    ```
**4. Remove**    
- Remove container with it image
    ```
    docker rm [container_name] -f
    ```
- Remove container with it image
    ```
    docker rm $(docker ps -aq) -f
    ```
## Init our Image
- Run command with Parameters
```
docker
    run
    -d
    -p [localhost port]:[container port]
    --name [container_name]
    -v [path_to_folder_on_location] : [path_to_folder_on_container]
        - windows command shell -> %cd%
        - windows powershell ---> ${pwd}
        - mac/linux ------------> $(pwd)
    -v /app/node_modules
    to prevent bind mount from overwriting
    –env-file=[path to .env]
    [image_name]
    
```
A simple example to run a nginx image (named 'nginx') hosted in our local port 3000 (port 80 in out container) with a container named 'website' with out workflow into usr/share/nginx/html (read only **:ro**).
```
docker run -d -p 3000:80 --name website -v $(pwd):/usr/share/nginx/html:ro –env-file=/.env nginx
```
## Connect to our container
We can access to our container folders and files.
```
docker exec -it [container_name] bash
```
Where:
 - 'exec' = executable
 - '-it'= interactive mode to operate in the same terminal
 - 'bash' order

If we need to create a single document inside our container we can use this command:
```
cd [path]
mkdir [folder_name]
touch [new_document_name]
ls
exit
```



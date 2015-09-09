## Creating docker image
mvn package docker:build

## Running the docker container
docker run -p 8080:8080 -t polinchw/springboot-data-rest
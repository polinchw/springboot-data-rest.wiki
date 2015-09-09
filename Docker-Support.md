## Creating docker image
mvn package docker:build

## Running the docker container
docker run -p 8080:8080 -t polinchw/springboot-data-rest

### Great video on running docker containers
[https://www.youtube.com/watch?v=K6WER0oI-qs](https://www.youtube.com/watch?v=K6WER0oI-qs)
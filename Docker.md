I have added support for Docker.

The entire system (Gateway, MQTT broker, Traccar) can be run inside 3 Docker containers, orchestrated with Docker Compose.
In docker directory you find:
* Dockerfile to build the Gateway container
* docker-compose.yml file
 
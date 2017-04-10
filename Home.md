Welcome to the cjworkbench wiki!

## Running docker image
Interactively (container goes away with ^C)
`docker run -it --rm -p 8000:8000 cjworkbench`

As a background process:
`docker run -p 8000:8000 cjworkbench`

## ssh into running container
`docker exec -i -t <container id> /bin/bash`

## Building docker image

In the `docker` directory, `docker build -t cjworkbench .`


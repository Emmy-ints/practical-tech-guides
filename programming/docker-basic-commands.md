# Docker Basic Commands: A Quick Guide for Everyday Use

## Run and list containers

Use `docker run` to start a container from an image, and `docker ps` to list running containers.

Stop containers you no longer need with `docker stop` and the container name.

## Work with images

List local images with `docker images`, pull new ones from a registry with `docker pull` and remove old ones that take up space with `docker rmi`.

Tag images with clear version names.

## Read logs and clean up

View logs with `docker logs` to find errors, and clear stopped containers and unused images on a schedule with `docker container prune` and `docker image prune`.

Check what will be removed before pruning.

## A worked example

A developer starts a database container for a local test, checks its logs for errors and removes unused containers once the test finishes.

## Common mistakes to avoid

Running containers without naming them, and pruning without checking, cause confusion. Do not store secrets in image files.

## Final thoughts

A few commands cover most daily Docker work when you practise them. [SoftwareSolutions.net](https://softwaresolutions.net/) also has a cheat sheet of basic Docker commands.

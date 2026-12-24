# ifobs-docker

> **Legacy project — historical reference.** This repository preserves a Docker setup for the IFOBS clients used with OTP Bank and Kredobank. It is not a current stack example.
>
> The Dockerfile uses Ubuntu 16.04, Firefox 52.9.0 ESR and Java 8u191. The commands and documentation below are retained for historical context; image availability and compatibility with current banking services have not been verified.

IFOBS docker image for OTP bank &amp; Kredobank

# Download image from dockerhub
docker pull sergant/ifobs

# Run image:
docker run --rm -v $HOME/dir-with-keys:/mnt/host -v /tmp/.X11-unix:/tmp/.X11-unix:rw -e DISPLAY=unix$DISPLAY --name ifobs sergant/ifobs

# Docs (RU)
http://sys-adm.org.ua/docker/otp-ifobs-client-java-applets

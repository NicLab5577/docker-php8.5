# docker-php8.5-apache

A Debian LAMP container

It's on [docker-hub](https://hub.docker.com/repository/docker/niclab/php8.5/) and [github](https://github.com/NicLab5577/docker-php8.4)

## tags and links
* `latest` [(main/Dockerfile)](https://github.com/NicLab5577/docker-php8.5/blob/main/Dockerfile)

## how to build

```sh
git clone git@github.com:NicLab5577/docker-php8.5.git
cd docker-php8.5
docker build --rm -t niclab/php8.5 .
```

## running

```sh
docker-compose up -d
```
### Update your apt sources

```sh
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates
```

```sh
$ sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
```

```sh
$ sudo nano /etc/apt/sources.list.d/docker.list
```

```sh
deb https://apt.dockerproject.org/repo ubuntu-xenial main
```

```sh
$ sudo apt-get update
$ sudo apt-get purge lxc-docker
$ apt-cache policy docker-engine
```

### Prerequisites

```sh
$ sudo apt-get update
$ sudo apt-get install linux-image-extra-$(uname -r)
```

### Install

```sh
$ sudo apt-get update
$ sudo apt-get install docker-engine
$ sudo service docker start
$ sudo docker run hello-world
```
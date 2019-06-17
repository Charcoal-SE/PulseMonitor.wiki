Welcome to the PulseMonitor wiki!

This is just a quick dump of how the thing is currently deployed.

[tripleee](https://github.com/tripleee) runs Docker in an EC2 instance at 52.208.37.129 which currently also [ashish](https://github.com/fortunate-man) and [doublebeep](https://github.com/double-beep) have login rights to.

Within this instance, `pulsemonitor` and `halflife` are running as Docker images.

Here is the `prestart` script for `pulsemonitor`:

```sh
#!/bin/sh
docker ps -q -f name=pulse | xargs docker rm -f
docker run -d --restart=always --name pulse tripleee/pulsemonitor:latest
```
A similar approach is used for `halflife`. The key here is to use `--name` to give the running job a well-defined name so that it is easy later to manipulate (by default, Docker assigns a random string like `flatulent_porpoise` as the name for each new image you start).  Use `docker ps` to see what's currently running and with what options (`halflife` needs to expose port 8888 so add `-p 8888:8888` to the startup options).

You need to be in the `docker` group in order to run Docker commands. Reminder to self, add user to group on AWS:

```
sudo gpasswd -a newuser docker
```

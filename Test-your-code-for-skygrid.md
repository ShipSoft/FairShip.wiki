First you need a docker installed:

* **OS X or Windows**: you can use [Docker Toolbox](https://www.docker.com/toolbox). Also, check version of Virtualbox installed with Docker Toolbox. It should be 5.0.5 or greater. You can download fresh version [here](https://www.virtualbox.org/wiki/Downloads)
* **Linux**: ~~google~~Yandex ["install docker %MY_DISTRO%"](https://yandex.ru/search/?text=install%20docker&lr=10444)

Second, you need to do something like this:
```bash
# <If you use OS X>
docker-machine create --driver virtualbox ship
eval "$(docker-machine env ship)" # should be done each time you use docker. Put this in .bash_profile
# </If you use OS X>

# Create your workdir
mkdir my-workdir
cd my-workdir

# Create git repo and get FairShip: 
git init
git submodule add https://github.com/ShipSoft/FairShip.git
git commit -m "Initially add FairShip"

# Create docker container with workdir mounted (will take some time to download first time)
docker run -ti -v `pwd`:/input  anaderi/fairroot:latest
```

Now you have your container started and you are working inside it. (Prompt changes to `bash-4.1#`).

Build FairShip:
```bash
export FAIRSHIP=/input/FairShip
export PYTHONPATH=/input/FairShip/python:$PYTHONPATH
mkdir /input/FairShipRun
cd /input/FairShipRun/
cmake ../FairShip
make 
source config.sh
```

Now, outside docker, you can change your files in `my-workdir` and commit them to git:
```bash
# Make some changes
git add FairShipRun
git commit -m "Updated FairShipRun"
```


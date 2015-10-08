First you need a docker installed:

* OS X or Windows you can use [Docker Toolbox](https://www.docker.com/toolbox). Also, check version of Virtualbox installed with Docker Toolbox. It should be 5.0.5 or greater. You can download fresh version [here](https://www.virtualbox.org/wiki/Downloads)
* Linux: google "install docker %MY_DISTRO%"
* We have in-CERN machine with docker, you can mail to skygrid-users@cern.ch and request access

Second, you need to do something like this:
```bash
mkdir ship_test
cd ship_test
mkdir input
mkdir output
git clone GIT_REPO_WITH_MY_CODE `pwd`/input
# Download any other data needed to `pwd`/input


docker run -ti -v `pwd`/input:/input `pwd`/output:/output anaderi/fairroot:latest
# Run your code inside container
```
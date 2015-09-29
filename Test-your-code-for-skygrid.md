## How do I test my code before running into skygrid?

First you need a docker installed:

* OS X or Windows you can use [Kitematic](https://kitematic.com/)
* Linux: google "install docker %MY_DISTRO%"
* We have in-CERN machine with docker, you can mail to skygrid-users@cern.ch and request access

Second, you need to do something like this:
```bash
mkdir ship_test
cd ship_test
mkdir input
mkdir output
git clone GIT_REPO_WITH_MY_CODE `pwd`/input
docker run -ti -v `pwd`/input:/input `pwd`/output:/output anaderi/fairroot:latest
# Run your code inside container
```
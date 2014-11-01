This method should solve 'nfs: stale filehandle' problem
## Prerequisites

  1. remove old docker (check version by running `docker version`)
  1. install Docker 1.3+ (http://docs.docker.com/installation/mac/)
  1. make sure you have correct docker client in path (run `docker version` to make sure version is 1.3+)
  1. make sure you have up to date version of VM proxy (run `boot2docker upgrade`)

## Init VM proxy:
    boot2docker init

## update FairShip
    cd $FAIRSHIP
    git pull

## Start VM proxy
    . vm/start_docker@mac.sh
it will start boot2docker (proxy) VM and set all environment variables in terminal session

## get latest SHiP images (if necessary)
    docker pull anaderi/ocean:latest

## build SHiP
    rm -rf build
    vm/build_ship.sh

## run simulation
    ./vm/run.sh 'cd build; . ./config.sh; macro/run_simScript.py --Pythia8 --display'

## EventDisplay
in terminal session with proper environment variables:
    vm/vnc_server.sh

in separate terminal session:
  1. change to $FAIRROOT
  1. vm/vnc_client.sh
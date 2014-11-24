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
  1. change to $FAIRSHIP
  1. vm/vnc_client.sh

(NB there are cases when 'vm/vnc_client.sh' didn't work properly, so you can run `vm/vnc_client.sh -n` and use address mentioned by this script to connect by VNC viewer manually. E.g.:

    FairShip$ vm/vnc_client.sh -n
    Connecting to: 192.168.59.103:5900

so use **192.168.59.103:5900** in initial VNC viewer connection dialog window))

## Troubleshooting

**Q:** After reboot VM doesn't start, and I see error message:

    ~/FairShip> . vm/start_docker@mac.sh
    error in run: Failed to start machine "boot2docker-vm": exit status 1
    error in run: VM "boot2docker-vm" is not running.

**A:** go VirtualBox GUI and try to run VM 'boot2docker-vm' from there. 
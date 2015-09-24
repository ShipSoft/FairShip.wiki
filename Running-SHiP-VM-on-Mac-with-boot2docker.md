This method should solve 'nfs: stale filehandle' problem
## Prerequisites

  1. 4GB RAM
  1. 4GB+ HDD free
  1. Mac OS X 10.7+
  1. Make sure you have Docker 1.3+ (http://docs.docker.com/installation/mac/)
  1. make sure you have correct docker client in path (run `docker version` to make sure version is 1.3+)
  1. make sure you have up to date version of VM proxy (run `boot2docker upgrade`)

## Init VM proxy:
    boot2docker init

## Get up to date FairShip

    git clone https://github.com/ShipSoft/FairShip.git
    cd FairShip

or 
   
    cd $FAIRSHIP
    git pull

## Start VM proxy
    source vm/start.sh

it will start boot2docker (proxy) VM and set all environment variables in terminal session

## Get latest SHiP images (if necessary)
    vm/update.sh

## Build SHiP
    rm -rf build
    vm/build_ship.sh

## Run simulation
    vm/run.sh 'cd build; . ./config.sh; macro/run_simScript.py --Pythia8 --display'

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
wait till a VNC draws black screen, double click on it, select `Xterm`, and inside new `Xterm` window type:

    cd build
    . config.sh
    python -i macro/eventDisplay.py -f ship.10.0.Pythia8-TGeant4_D.root -g geofile_full.10.0.Pythia8-TGeant4_D.root

this will open EventDisplay. After you've finished, close VNC client and stop VNC server by `^C`.

## Update SHIP VM container
If you want to update container, change to FairShip folder and run

    vm/update.sh

**NB:** this update will download only FairSoft, FairRoot VM images, not FairShip!!! To update FairShip, you need to run `git pull` in FairShip folder (or using other git clients). To avoid possible confusions working with git, please refer to the manual: 
http://marklodato.github.io/visual-git-guide/

## Teardown
To destroy VM completely, run VirtualBox and remove boot2docker-vm machine or use helper script:

    vm/destroy.sh 

## Troubleshooting

**Q:** After reboot VM doesn't start, and I see error message:

    ~/FairShip> source vm/start.sh
    error in run: Failed to start machine "boot2docker-vm": exit status 1
    error in run: VM "boot2docker-vm" is not running.

**A:** go VirtualBox GUI and run VM 'boot2docker-vm' from there. 

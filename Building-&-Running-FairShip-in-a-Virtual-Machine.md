Here are short instructions how to build & run SHIP software using Virtual Machines:

## Prerequisites:
### General:
   * 4GB RAM
   * 4GB+ HDD free

### MAC:

   * Mac OS X 10.7+
   * Virtual Box 4.3.12 (https://www.virtualbox.org/wiki/Downloads)
   * Vagrant 1.6.3 (https://dl.bintray.com/mitchellh/vagrant/vagrant_1.6.3.dmg)

### Linux:

   * SLC6 or any Linux with cgroups support (see https://docs.docker.com/installation/centos/)
   * Docker 1.0.0+ (yum install docker-io; service docker start)
   * Vagrant 1.6.3 (https://dl.bintray.com/mitchellh/vagrant/vagrant_1.6.3.dmg)

## Instructions
after you’ve installed all prerequisites, simply checkout FairShip from git to any directory (say at $HOME): 

    git clone https://github.com/ShipSoft/FairShip.git
    cd FairShip
    ./vm/start.sh

this will create & start VM proxy container (inside VirtualBox) that will download images of all required software and linux image with all run-time libraries & compilers installed. It will take some time (download of ~2GB) and space on you HDD (~4GB). As it finishes, it will mount you current folder to VM container at /opt/ship via NFS, so it may ask your MacOSX root password in the process.

Upon completion you should be able to compile FairShip soft inside container.

## Test

    ./vm/run.sh bash # login to VM container with synced folder
    cd /opt/ship/ # this is folder you FairShip is mounted to
    mkdir build
    cd build
    cmake ..
    make -j2
    source ./config.sh
    python macro/run_simScript.py

output should look like this:

    System during compilation: Scientific Linux CERN SLC release 6.5 (Carbon)
                               x86_64
    System now               : Scientific Linux CERN SLC release 6.5 (Carbon)
                               x86_64
    FairShip setup for Pythia8 to produce 100 events
    FairRootManager::OpenOutFile("ship.Pythia8-TGeant4.root")
    [INFO   ] Media file used : /opt/ship/geometry/media.geo
    …
    Macro finished succesfully.
    Output file is  ship.Pythia8-TGeant4.root
    Parameter file is  ship.params.Pythia8-TGeant4.root
    Real time  47.9719479084  s, CPU time  38.64 s

(there is a shortcut for this rebuilding steps: `./vm/build_ship.sh`)
Just to run run_simScript.py script upon compilation:

`./vm/run.sh 'cd /opt/ship/build; . ./config.sh; macro/run_simScript.py'`

If everything went well, you should see similar output as to running python from inside docker container

## Cleanup (MAC)
you can logout from VM and halt (or pause) it:

    > exit
    ./vm/halt.sh  # or
    ./vm/halt.sh pause

to start it again, just change to this folder and run

    ./vm/start.sh # NB it may ask for root password to mount NFS again

## Update SHIP VM container
If you want to update container, change to FairShip folder and run

    ./vm/update.sh

## Teardown (MAC)
To destroy VM completely, run VirtualBox and remove FairShip_... machine or use helper script:

    vm/destroy.sh 


## Troubleshooting
if you see output like this upon start:

    Stderr: Unable to find image 'anaderi/ocean:latest' locally
    Pulling repository anaderi/ocean
    2014/07/07 17:04:35 Get https://cdn-registry-1.docker.io/v1/repositories/anaderi/ocean/tags: dial tcp 107.22.52.107:443: connection timed out
    
    Stdout:
    
just re-run 
    `vm/start.sh`

NB: not always helps. To be investigated.
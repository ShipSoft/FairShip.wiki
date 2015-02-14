Here are short instructions how to build & run SHIP software using Virtual Machines:

## Prerequisites:
   * 4GB RAM 
   * 4GB+ HDD free (on `/var` (!) partition)
   * Linux with cgroups support (i.e. SLC6+, Ubuntu 12.04+):
   * Docker 1.0.0+ (https://docs.docker.com/installation/, `yum install docker-io; service docker start`)
   * Vagrant 1.6.3+ (https://vagrantup.com)

**NB**: check you can run docker by your regular user: `docker images` should return you list of images (it is OK if list is empty). In case it complains about connectivity, either you have to run all commands below with `sudo` or add yourself to `docker` group by `usermod -a -G docker $UNAME` and re-login afterwards.

## Instructions
after you’ve installed all prerequisites, simply checkout FairShip from git to any directory (say at $HOME): 

    git clone https://github.com/ShipSoft/FairShip.git
    cd FairShip
    ./vm/start.sh

It will just download docker container image into docker and will be ready to start as soon as download completes. The following output means everything is OK.

    ubuntu:/media/LHCb_software/slc6/ShipSoft/FairShip> sudo vm/start.sh
    Bringing machine 'ship-container' up with 'docker' provider...
    ==> ship-container: Creating the container...
        ship-container:   Name: FairShip_ship-container_1423839837
        ship-container:  Image: anaderi/ocean:latest
        ship-container: Volume: /vagrant:/opt/ship
        ship-container: Volume: /media/eea14ae6-9af4-4eab-b166-916fb9879d15/slc6/ShipSoft/FairShip:/vagrant
        ship-container: 
        ship-container: Container created: 9b8bfe78b763b421
    ==> ship-container: Starting container...
    ==> ship-container: Provisioners will not be run since container doesn't support SSH.
    hint: export DOCKER_HOST=tcp://:2375

Upon completion you should be able to build FairShip inside docker container:

    vm/build_ship.sh

output should look like this:

    CMake Warning (dev) in CMakeLists.txt:
      Syntax Warning in cmake code at
    
        /opt/ship/FairShip/CMakeLists.txt:231:143
    
      Argument not separated from preceding token by whitespace.
    This warning is for project developers.  Use -Wno-dev to suppress it.
    ...
     96%] Building CXX object genfit/CMakeFiles/genfit.dir/trackReps/src/RKTools.cc.o
    [ 96%] Building CXX object genfit/CMakeFiles/genfit.dir/trackReps/src/RKTrackRep.cc.o
    [ 97%] Building CXX object genfit/CMakeFiles/genfit.dir/utilities/src/HelixTrackModel.cc.o
    [ 98%] Building CXX object genfit/CMakeFiles/genfit.dir/utilities/src/MeasurementCreator.cc.o
    Linking CXX shared library ../lib/libgenfit.so
    [ 98%] Built target genfit
    Scanning dependencies of target libgenfit.rootmap
    [100%] Generating ../lib/libgenfit.rootmap
    [100%] Built target libgenfit.rootmap

Upon successful building you can run one of FairShip scripts:

    ./vm/run.sh 'cd build; . ./config.sh; macro/run_simScript.py'

output should look like this:

    System during compilation: Scientific Linux CERN SLC release 6.5 (Carbon)
                               x86_64
    System now               : Scientific Linux CERN SLC release 6.5 (Carbon)
                               x86_64
    FairShip setup for Pythia8 to produce 100 events
    FairRootManager::OpenOutFile("ship.Pythia8-TGeant4.root")
    [INFO   ] Media file used : /opt/ship/FairShip/geometry/media.geo
    …
    Macro finished succesfully.
    Output file is  ship.Pythia8-TGeant4.root
    Parameter file is  ship.params.Pythia8-TGeant4.root
    Real time  47.9719479084  s, CPU time  38.64 s

## Running simulation & event display

to run simulation suitable for EventDisplay, you have to generate ntuple:

    ./vm/run.sh 'cd build; . ./config.sh; macro/run_simScript.py --Pythia8 --display'

then 1) run VNC server:

    vm/vnc_server.sh

and 2) run VNC Viewer (e.g. [RealVNC](http://www.realvnc.com/download/)) and connect to vnc://localhost:5900 (Linux), wait till a VNC draws black screen, double click on it, select Xterm, and inside new Xterm window type:

    cd build
    . config.sh
    python -i macro/eventDisplay.py --Pythia8

this will open EventDisplay. After you've finished, close VNC client and stop VNC server by `^C`.

## Test

If you want to build & run manually, you can:

    ./vm/run.sh bash # login to VM container with synced folder
    cd /opt/ship/FairShip # this is folder you FairShip is mounted to
    mkdir build
    cd build
    cmake ..
    make -j2
    source ./config.sh
    macro/run_simScript.py

## Cleanup

    ./vm/halt.sh  # or
    ./vm/halt.sh pause

to start it again, just change to this folder and run

    ./vm/start.sh

## Update SHIP VM container
If you want to update container, change to FairShip folder and run

    ./vm/update.sh

**NB:** this update will download only FairSoft + FairRoot images, not FairShip!!! To update FairShip, you need to run 'git pull' in you regular terminal command line (or whatever git client you are using). To avoid possible confusions working with git, please refer to the manual: 
http://marklodato.github.io/visual-git-guide/

## Teardown
To destroy VM completely, run VirtualBox and remove FairShip_... machine or use helper script:

    vm/destroy.sh 


## Troubleshooting

> **Problem 1.** if you see output like this upon VM start:

    Stderr: Unable to find image 'anaderi/ocean:latest' locally
    Pulling repository anaderi/ocean
    2014/07/07 17:04:35 Get https://cdn-registry-1.docker.io/v1/repositories/anaderi/ocean/tags: dial tcp 107.22.52.107:443: connection timed out
    
**Solution:** it means, you have connectivity troubles with docker registry, run `vm/start.sh` later

> **Problem 2.**: I cannot connect to VNC server after running vm/vncserver.sh.

**Solution:** you have to disable SELinux (edit `/etc/selinux/config`, update it `SELINUX=disabled`) and reboot

> **Problem 3.** I don't have enough space on `/var`, but I have enough on `/media`

**Solution:** 
  1. service docker stop,
  2. sudo mv /var/lib/docker /media 
  3. ln -s /media/docker /var/lib/docker 
  4. service docker start


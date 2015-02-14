Here are short instructions how to build & run SHIP software using Virtual Machines:

## Prerequisites:
### General:
   * 4GB RAM 
   * 4GB+ HDD free (in case of Linux, on /var partition)

### MAC:

   * Mac OS X 10.7+
   * Virtual Box 4.3.12 (https://www.virtualbox.org/wiki/Downloads)
   * Vagrant 1.6.3 (https://dl.bintray.com/mitchellh/vagrant/vagrant_1.6.3.dmg)

### Linux:

   * SLC6 or any Linux with cgroups support
   * Docker 1.0.0+ (https://docs.docker.com/installation/, `yum install docker-io; service docker start`)
   * Vagrant 1.6.3+ (https://vagrantup.com)

**NB**: check you can run docker by your regular user: `docker images` should return you list of images (it is OK if list is empty). In case it complains about connectivity, either you have to run all commands below with `sudo` or add yourself to `docker` group by `usermod -a -G docker $UNAME` and re-login afterwards.

## Instructions
after you’ve installed all prerequisites, simply checkout FairShip from git to any directory (say at $HOME): 

    git clone https://github.com/ShipSoft/FairShip.git
    cd FairShip
    ./vm/start.sh

On MAC it will create & start VM proxy container (inside VirtualBox) that will download images of all required software and linux image with all run-time libraries & compilers installed. It will take some time (download of ~2GB) and space on you HDD (~4GB). As it finishes, it will mount you current folder to VM container at /opt/ship/FairShip via NFS, so it may ask your MacOSX root password in the process.

On Linux it will just download docker container image into docker and will be ready to start as soon as download completes.

Upon completion you should be able to build FairShip soft inside docker container:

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

Upon successful building you can run one of ShipSoft scripts:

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

and 2) run VNC Viewer (e.g. [RealVNC](http://www.realvnc.com/download/)) and connect to `localhost:6900` (MAC) or vnc://localhost:5900 (Linux), wait till a VNC draws black screen, double click on it, select Xterm, and inside new Xterm window type:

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

**NB:** this update will download only FairRoot, FairSoft images, not FairShip!!! To update FairShip, you need to run 'git pull' in you regular terminal command line (or whatever git client you are using). To avoid possible confusions working with git, please refer to the manual: 
http://marklodato.github.io/visual-git-guide/

## Teardown (MAC)
To destroy VM completely, run VirtualBox and remove FairShip_... machine or use helper script:

    vm/destroy.sh 


## Troubleshooting

> **Problem 1.** if you see output like this upon VM start:

    Stderr: Unable to find image 'anaderi/ocean:latest' locally
    Pulling repository anaderi/ocean
    2014/07/07 17:04:35 Get https://cdn-registry-1.docker.io/v1/repositories/anaderi/ocean/tags: dial tcp 107.22.52.107:443: connection timed out
    
**Solution:** it means, you have connectivity troubles with docker registry, run `vm/start.sh` later

> **Problem 2.** as you run `vm/run.sh` (or `vm/vnc_server.sh`), and get the output like

    2014/10/08 18:00:52 Error response from daemon: Cannot start container 583dabcfea1eaf476939831da86454813287476d3c0172e62d43b8a64b8a9603: lstat /vagrant: stale NFS file handle

**Solution:** It means that clock of Docker proxy VM has creeped a little bit. Can be cured by restarting proxy container: `vm/halt.sh && vm/start.sh` 

> **Problem 3.**: under Linux I cannot connect to VNC server after running vm/vncserver.sh.

**Solution:** you have to disable SELinux (edit `/etc/selinux/config`, update it `SELINUX=disabled`) and reboot
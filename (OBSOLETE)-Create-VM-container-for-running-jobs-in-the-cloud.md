Here are instructions on creating VM container for running jobs in the cloud

## Prerequisites:
  1. register at https://registry.hub.docker.com (preferably use same login as at you machine)
  2. you are familiar with using VM containers for FairShip, and your FairShip folder is located at `$FAIRSHIP`
  3. there is a script at `$FAIRSHIP/build` you want to run inside container (say `macro/run_simScript.py`)
    - it should accept argument for output folder (like --out=output_dir, that takes a string)

## Actions
1. clone FairShip: ```git clone git@github.com:ShipSoft/FairShip.git; export FAIRSHIP=`pwd`/FairShip```
2. build FairShip: `cd $FAIRSHIP; vm/build_ship.sh` 
3. run `vm/create_container.sh [<tag>] [<username>] [<directory>]`, e.g.:  `vm/create_container.sh 0.1.9 anaderi build`
upon successful completion it will print your container name (`<username>/<tag>`)
4. test created container: `docker run -ti --rm <container_name> ls -l .` that should output contents of your `$FAIRSHIP/build` folder
5. upon successful testing, you can push the container to the registry: `docker push <container_name>`
6. create job descriptor (see example at [JobDescripor](https://github.com/ShipSoft/FairShip/wiki/Job-Descriptor))
  and send it to [andrey.ustyuzhaninATcern.ch](mailto:andrey.ustyuzhaninATcern.ch) along with information on how many times you want to run this job (say, generate 10B of events).

## Testing your container 

___obsolete___

  1. clone `git clone https://github.com/anaderi/skygrid.git` say, to ~/skygrid and set variable pointing to it, e.g. `export SKYGRID=~/skygrid` (or `git pull` to get to the latest version)
  4. `cd $SKYGRID/test`
  5. `cp example_elena.json my_jd.json` and edit `my_jd.json` accordingly
  - name of `app_container`, taken from step 2 (say `anaderi/ship-dev:0.0.15`)
  - name of `env_container`, should reference current FairSoft/FairRoot VM image, see output of `docker images` (say `anaderi/ocean:0.6.1`)
  - command: `cmd`. 
  **NB:** It is command that will be executed inside container and which should run your script. The command probably should start with `. config.sh;` to prepare needed environment variables
  - arguments: `args`, it is a JSON of arguments to your script
  6. push created container to Docker registry
  - `docker push <container_name>`
  7. test job descriptor
  - `./test_local.sh my_jd.json`
  - examine output folder, if you are happy with its contents, proceed to the next step

## Troubleshooting

> **Q**:  after running `vm/create_container.sh` it says: 'username/ship-dev:tag' is already exists

**A:** it means you already have image with that `<user>/<tag>`, so you need to change tag parameter (increase it to avoid the conflict)


> **Q:** ValueError: Expecting property name: line 10 column 3 (char 189)
output:

**A:** means you have comma right before closing curled bracket in job descriptor, just remove it. 
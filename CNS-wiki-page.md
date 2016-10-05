# Sample GNS-CNS application

Prerequisites: JRE1.8+, bash, mongodb, python, mysql, git, ant

The sample application has the following steps

1. Running CNS locally.

2. Running GNS locally.

3. Running the sample application.


## Running CNS locally
1. Open a bash terminal, we reference this terminal as CNS-Terminal.

2. In CNS-Terminal, clone the CNS source code from the repository.
 
   `git clone https://github.com/ayadavumass/contextnet.git`

3. Go inside the CNS top level directory. This is the directory that contains `build.xml` file.

4. Compile CNS code.

    `ant jar`

    All the jars are created in the `release` directory.


5. Run a local CNS. 

    Running CNS requires mysql on the local machine and a mysql username and password.

    `python ./scripts/StartContextService.py locationSingleNodeConf <mysqlusername> <mysqlpassword>`

6. The following printed line in the CNS-Terminal indicates that local CNS has successfully started.

    `#############Context service started##############`

## Running GNS locally

1. Open a bash terminal, we reference this terminal as GNS-Terminal.

2. In GNS-Terminal, clone the GNS source code from the repository.
 
   `git clone https://github.com/ayadav2ndAccount/GNS.git`

3. Go inside the GNS top level directory. This is the directory that contains `build.xml` file.

4. Compile GNS code.

    `ant jar`

    All the jars are created in the `jars` directory.

5. Run a local GNS. 

   Running GNS using the configuration file below requires mongodb.

   `bin/gpServer.sh -DgigapaxosConfig=conf/gnsserver.1localCS.properties restart all`


## Running the sample application

1. The sample application does the following steps
    
    * Creates an account GUID in GNS.
    
    * Issues a search query to CNS, which specifies a geofence.
    
    * Updates the account GUID's location in GNS to fall within the geofence.
    
    * Receives a trigger from CNS indicating that the GUID has moved into the geofence.
    
    * Updates the account GUID's location in GNS to fall outside the geofence.
    
    * Receives a trigger from CNS indicating that the GUID has moved out of the geofence.


2. Run the sample application in the GNS-Terminal using the following command.

    `bin/gpClient.sh edu.umass.cs.contextservice.integration.examples.ContextServiceExample 127.0.0.1 8000`

     Arguments `127.0.0.1 8000` are CNS IP address and port number. 

     On completion the following line is printed in GNS-Terminal
     
     `Basic GNS CS test successful` 


## Stopping GNS and CNS

Stop GNS and context service as follows.

1. In GNS-Terminal

    `bin/gpServer.sh -DgigapaxosConfig=conf/gnsserver.1localCS.properties stop all`

2. In CNS-Terminal

    `python ./scripts/StopContextService.py`
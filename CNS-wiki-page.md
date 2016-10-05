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

6. The following printed line in the CNS terminal indicates that local CNS has successfully started.
    `#############Context service started##############`

## Running GNS locally

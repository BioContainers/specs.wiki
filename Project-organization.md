A BioDocker project should be organized inside a single directory containing three files:

* Standard Apache license v2.0

* README.md file containing general instructions

* ~~Travis-CL file: this files remains hidden and it contains the instructions for the build test. ~~

There must have only one directory like this for each Software. Inside, each version of the software will have its own directory containing the Dockerfile and the necessary files. The directory must be named with the software version. See the Comet repository as an example:

https://github.com/BioDocker/containers/tree/master/Comet
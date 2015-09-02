1. A BioDocker project should be organized inside a single directory containing three files:

 * LICENSE - Standard Apache license v2.0
   * https://github.com/BioDocker/biodocker/blob/master/LICENSE
     * This is the license of your Docker work, not necessarily from the program inside

 * README.md file containing general instructions
   * E.g.: https://github.com/BioDocker/biodocker/blob/master/README.md

 * ~~Travis-CL file: this files remains hidden and it contains the instructions for the build test.~~

2. There must have only one directory like this for each Software. 

3. Inside, each version of the software will have its own directory containing the Dockerfile and the necessary files. 

4. The directory must be named with the software version. See the Comet repository as an example:

 * https://github.com/BioDocker/containers/tree/master/Comet
## Getting ready

First thing to do is to arrange the necessary files. For this pipeline we are going to need converted raw files from some mass spectrometry analysis and a protein database in FASTA format.
This are the files I'm using for this tutorial:

* b1930_293T_proteinID_10A_QE3_122212.mzXML
* b1931_293T_proteinID_11A_QE3_122212.mzXML
* database.fa

I'm placing all these files inside a folder called /home/felipe/workspace/

## Preparing the Containers

The Docker containers wee need are already available to use via Biodocker project. The main goal of this project is to provide ready-to-use containers with bioinformatics software inside. For this tutorial we are going to download 3 containers; Comet and both Prophets.

_If you are not familiar with Docker, you should read the material from the original project website. In short words, containers are analogous to virtual machines, except that they do not contain a whole operating system inside. In practical terms we have an isolated lightweight environment with a private file system. Software inside a container can be accessed through command line using the docker daemon._

Back to the tutorial... Lets download the containers we need. Run the following commands, one by one (depending on your configuration, you may need to use sudo for executing commands with the docker daemon):

`$ docker pull biodckr/comet`

`$ docker pull biodckr/peptideprophet`

`$ docker pull biodckr/proteinprophet`


## Running Comet

In order to run Comet we need to print a new parameter file:

`$ docker run -v /home/felipe/workspace/:/data/ biodckr/comet comet -p`

_To have access to files inside the container, and vice-versa, we need to map a local folder inside the container, that way all files inside this mapped folder will be visible and accessible to us and to the container. This is possible using the parameter -v and passing the complete path from our folder that we wish to map inside the container. In this case we are mapping /home/felipe/workspace into /data/, a pre-existent folder inside the container._

biodckr/comet is the name of the container we pulled from BioDocker. The 'comet' right after is the name of the program inside the container we are running.

After running this command you will see a new file in the folder called comet.params.new, let's rename it to comet.params and edit some of the options.

In this case I will just change two parameters:

`database_name = /data/database.fa`

`decoy_search = 1`

Remember that the files inside the container are actually inside a folder called /data/, so that's how we are going to pass the file location to the programs.

Now we can start the database search:

`$ docker run -v /home/felipe/workspace/:/data/ biodckr/comet comet -Pcomet.params b1930_293T_proteinID_10A_QE3_122212.mzXML b1931_293T_proteinID_11A_QE3_122212.mzXML`

If everything went well you should see two new files on your folder; b1930_293T_proteinID_10A_QE3_122212.pep.xml and b1931_293T_proteinID_11A_QE3_122212.pep.xml
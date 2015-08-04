In many cases the software you are using requires a input or an output file to do some analysis. This can definitively be achieved using a container image but it requires that you change the way how you execute the image.

The first step is to have a specific folder in your computer to serve as a shared folder between your system and the container. In this case let's place a file called prot.fa inside a folder called /home/user/docker/.

The /home/user/docker/ folder will be mapped inside the container, that way this can server as a gateway for files, both the input and the output files will be placed there. 

After setting the folder and necessary files inside we can execute the image we want. In the example bellow we are running a image built from a Comet container:

`docker run -v /home/user/docker/:/data/ biodckr/comet -input /data/prot.fa -output /data/result.txt`

Our local path /home/user/docker/ will map inside the container into a folder called /data/ and the software will have access to the file. After the processing is done the result file will be saved on teh same place and we can have it outside the container in the same folder.

In this scenario, the only difference is the use of the parameter -v when running the image, this parameter tells the docker daemon that when are mapping something from the host system internally.
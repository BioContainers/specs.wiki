After having your Docker file, properly designed as indicated by the [[Dockerfile template]] manual, we can process to build the container itself.

In order to process the container we are going to use the docker build command:

`$docker build -t biocontainers/MySoftware /home/user/MySoftware/`

We will only need to use one flag (-t) that will receive the name of the image and the container. Every image has a namespace and proper name, in our case, the namespace points to the biocontainers, and the software name is MySoftware.

The last part of the command is the location of the Dockerfile; here you don't need to specify the file name, only the folder where the file is located.

After executing this command you will see the docker daemon building your image, keep an eye on every step, once that if something goes wrong, an error message will be displayed.

If everything goes OK, you can type:

`docker images`

and you will see your image listed there.


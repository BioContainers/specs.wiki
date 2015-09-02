This is a standard template for creating a new Dockerfile for BioDocker (see example in bottom):

## Header
**Please always follow the [[best practices|Best-practices]] and help pages ([[Using input and Output files|Using-input--and-Output-files]]) information.**

Every Dockerfile must have a header with the following items:

* Dockerfile Version: This is a single-number version system (ex: v1, v2, v3 ...). Every change in the file must increase the version number in 1.

* Software: The name of the software installed inside the container. This can be a little tricky because some software demand libraries or dependencies. In this case the idea is to describe the "principal" software of the container, or the reason for  built it.

* Software Version: The version of the software installed.

* Base Image: All containers are based on a specific GNU/Linux system. There is no preference for a specific OS flavor.

* Docker commands: Commands used to build, pull and run the docker image

Example of a Dockerfile header:

```
#################################################################
# Dockerfile
#
# Version:          1
# Software:         Comet
# Software Version: 2015020
# Base Image:       Ubuntu:14.04
# Build Cmd:        docker build -t biodckr/comet 2015020/.
# Pull Cmd:         docker pull biodckr/comet
# Run Cmd:          docker run biodckr/comet <options> <files>
#################################################################
```

## Siganture
The second element is the File Author/ Maintainer signature. By default the Dockerfile only accepts one MAINTAINER tag. This will be the place the original author name. After updates are added to the file, the contributors name should appear in the following way:

```
# File Author / Maintainer
MAINTAINER Felipe da Veiga Leprevost <felipe@leprevost.com.br>
# Modified by Yasset Perez-Riverol. 7edf3b0
```

The number after Yasset name is the 7 first digits of the commit.


## Image Setting

The next element is the base image and any configuration to the system you are installing:

```
# Set the base image to Ubuntu
FROM ubuntu:14.04

# Set noninterative mode
ENV DEBIAN_FRONTEND noninteractive
```

In the example above the Base Image is defined as Ubuntu, and the version is set to the latest LTS (Long Term Support) release. Next comes a setting to the DEBAIN_FRONTEND variable where we set to disable warnings from apt (package manager) when not working on interactive environments. This avoids several warnings to appear during the system configuration.


## Installation

The installation area is where you instructions to build the software will be defined. Here is the correct place to put Dockerfile syntax and system commands.

```
################## BEGIN INSTALLATION ######################
# UPDATE APT, INSTALL PREREQUISITES AND CLEAN CACHE
RUN apt-get clean all && \
    apt-get update -y && \
    apt-get upgrade -y && \
    apt-get install wget && \
    apt-get clean && \
    apt-get purge && \
    rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# ADD BIODOCKER USER WITH PASSWORD BIODOCKER
RUN useradd --create-home --shell /bin/bash --user-group --uid 1001 --groups sudo,fuse biodocker && \
    echo `echo "biodocker\nbiodocker\n" | passwd biodocker`

# CHANGE USER
USER biodocker

# ADD FILES
ADD comet.2015020.linux.exe /

# RUN COMMANDS
RUN chmod +x /comet.2015020.linux.exe

# CHANGE WORKDIR TO /DATA
WORKDIR /data

# DEFINE DEFAULT COMMAND
CMD ["/comet.2015020.linux.exe"]

# DEFINE VOLUMES
VOLUME [ "/data"   ]
VOLUME [ "/config" ]
##################### INSTALLATION END #####################
```

* Commands should be merged whenever possible in order to create less intermediate images.
* A biodocker user (id 1001) should be created so that applications are not run as root


Bellow is the complete example of a BioDocker Dockerfile:
```
#################################################################
# Dockerfile
#
# Version:          
# Software:         
# Software Version: 
# Base Image:       
# Build Cmd:        
# Pull Cmd:         
# Run Cmd:          
#################################################################

# Set the base image
FROM

# Set noninterative mode
ENV DEBIAN_FRONTEND noninteractive

################### BEGIN INSTALLATION ##########################


################### INSTALLATION END   ##########################

# File Author / Maintainer
MAINTAINER 

```
## Using Anaconda images [on our Docker profile](https://hub.docker.com/r/continuumio/).

### display a list of available images:

`docker search continuumio`

### Pull the desired image:

`docker pull continuumio/miniconda3`

### Create a container using the image:

`docker run -t -i continuumio/miniconda3 /bin/bash`


### Test the container:

`conda info`

# Sources:

https://docs.anaconda.com/free/anaconda/applications/docker/
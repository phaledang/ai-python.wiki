### create a new environment is with the following command:

`conda create -n <env-name>`

### To add packages while creating an environment, specify them after the environment name:

`conda create -n myenvironment python numpy pandas`

### list of all your environments:

`conda info --envs`

### change your current environment back to the default base:

`conda activate`
### set environment to active:
`conda activate myenvironment`

### Install package
#### on current active environment:
`conda install matplotlib`

#### via command line option --name myenvironment
`conda install --name myenvironment matplotlib`


# Sources:
https://conda.io/projects/conda/en/latest/user-guide/getting-started.html
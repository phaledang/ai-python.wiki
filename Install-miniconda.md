## Install
### Windows

`curl https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe -o miniconda.exe`

`start /wait "" miniconda.exe /S`

`del miniconda.exe`

https://docs.conda.io/projects/miniconda/en/latest/

https://conda.io/projects/conda/en/latest/user-guide/getting-started.html 

### Linux
`mkdir -p ~/miniconda3`

`wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh`

`bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3`

`rm -rf ~/miniconda3/miniconda.sh`

### After installing, initialize your newly-installed Miniconda. 
The following commands initialize for bash and zsh shells:

`~/miniconda3/bin/conda init bash`

`~/miniconda3/bin/conda init zsh`

Do the step "For changes to take effect, close and re-open your current shell". Without running these steps, the next step of Using conda will be error

## Using
1. `conda create -n your_env_name python=3.11`
2. `conda activate your_env_name`
3. `conda install -c conda-forge langchain`


## References:
https://docs.conda.io/projects/miniconda/en/latest/index.html
https://docs.conda.io/projects/miniconda/en/latest/index.html#quick-command-line-install
# install
## Update the package list:

sudo apt update

## Install GitHub CLI:

sudo apt install gh

## Authenticate with GitHub after installation:

gh auth login

# Show config
$ git config --list --show-origin
# Your Identity
$ git config --global user.name "John Doe"

$ git config --global user.email johndoe@example.com

$ git config --local user.name "John Doe"

$ git config --local user.email johndoe@example.com

# References
https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup 
# Install NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.37.2/install.sh | bash

Restart your terminal

https://github.com/nvm-sh/nvm

# Install Node
nvm install node

# Install Firebase
npm install -g firebase-tools

# VENV
pyenv virtualenv 3.7.5 knaps-docs

pyenv local knaps-docs

# SETUP
Go into project dir

pip install -r requirements.txt

mkdocs build

firebase login (use celtis email)

firebase hosting:channel:deploy preview

--------------
# To Push
mkdocs build 

firebase hosting:channel:deploy preview
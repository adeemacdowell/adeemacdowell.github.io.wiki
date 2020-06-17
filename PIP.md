# pip-tools

### install pip-tools to your venv

python -m pip install pip-tools

### edit your xxx.in files

Update the pinned values

If no .in files exist do the following to create them

### manually convert

convert the requirements_dev.txt into a requirements_dev.in

convert the requirements.txt into a requirements.in

convert the requirements_core.txt into a requirements_core.in

### create the requirements.txt files

pip-compile requirements_core.in --upgrade

pip-compile requirements_dev.in  --upgrade

--upgrade will add the upgraded versions to .txt unless locked

### update your venv (als cleans out unused packages)

pip-sync requirements_core.txt requirements_dev.txt




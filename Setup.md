1. Clone repo
```
** preguntar poner lo pasos de git
git clone git@github.com:bc-lt-at-fs-03-devops/banking-api.git
```
2. Create virtual environment running python 3.11
> 2.1. Windows
```
Install pip
py -m pip install --upgrade pip
py -m pip --version

# Installing virtualenv
py -m pip install --user virtualenv

## consultar con caleb , crear virtualenv con version especifica
py -m venv env

##  activate virtualenv
.\env\Scripts\activate

## confirm you are in the virtualenv
where python
```
> 2.2. Linux 

```
# Update package lists
me@mydevice:~$ sudo apt update

# Add the deadsnakes repository
me@mydevice:~$ sudo add-apt-repository ppa:deadsnakes/ppa

# Install Python 3.11
me@mydevice:~$ sudo apt install python3.11

# Install the venv package for Python 3.11
me@mydevice:~$ sudo apt install python3.11-venv

# Make a folder for venv virtual environments
me@mydevice:~$ mkdir ~/.venvs

# Create a new venv virtual environment with Python 3.11 in it
me@mydevice:~$ python3.11 -m venv ~/.venvs/my-venv-name

# Activate the new venv
me@mydevice:~$ source ~/.venvs/my-venv-name/bin/activate
(my-venv-name) me@mydevice:~$
```
3. Install requirements
```
pip install -r requirements_api.txt
```
4. Run api.py
```
python .\bank_api\api.py
```
5. Run tests and coverage report
```
coverage run -m pytest
```
6. Create html report
```
coverage html
```
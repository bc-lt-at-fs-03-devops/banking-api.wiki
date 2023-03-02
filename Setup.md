### Table of Contents  
[1. Clone repo](#clonerepo)  
[2. Create virtual environment ](#createvirtualenv)  
[3. Install requirements ](#installrequirements)  
[4. Run api](#runapi)  
[5. Run test](#runtest)  
[6. Create report](#createreport)  

<a name="clonerepo"/>

# Requeriments
## Windows
- [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/#install-winget).
- Python 3.11
- [Git](https://git-scm.com/download/win)
- Docker Desktop
- Postman

## Linux
- Python 3.11
- [Git](https://git-scm.com/download/linux)
- Docker Engine (Docker Desktop optional)
- Postman

# Steps.

1. **Clone repo**
   ```
   git clone git@github.com:bc-lt-at-fs-03-devops/banking-api.git
   ```

<a name="createvirtualenv"/>

# 2. Create virtual environment (python 3.11)
> 2.1. Windows
```
Install pip
py -m pip install --upgrade pip
py -m pip --version

# Installing virtualenv
py -m pip install --user virtualenv

## consultar con caleb , crear virtualenv con version especifica
py -3.11 -m venv c:\path\to\wherever\you\want\it

##  activate virtualenv
.\env\Scripts\activate

## confirm you are in the virtualenv
where python
```
> 2.2. Linux 

```
# Update package lists
sudo apt update

# Add the deadsnakes repository
sudo add-apt-repository ppa:deadsnakes/ppa

# Install Python 3.11
sudo apt install python3.11

# Install the venv package for Python 3.11
sudo apt install python3.11-venv

# Make a folder for venv virtual environments
mkdir ~/.venvs

# Create a new venv virtual environment with Python 3.11 in it
python3.11 -m venv ~/.venvs/my-venv-name

# Activate the new venv
source ~/.venvs/my-venv-name/bin/activate
(my-venv-name) ~$
```

<a name="installrequirements"/>

# 3. Install requirements
```
pip install -r requirements_api.txt
```

<a name="runapi"/>

# 4. Run api.py
```
python .\bank_api\api.py
```

<a name="runtest"/>

# 5. Run tests and coverage report
```
coverage run -m pytest
```

<a name="createreport"/>

# 6. Create html report
```
coverage html
```
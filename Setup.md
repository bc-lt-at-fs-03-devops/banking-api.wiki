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
fasdfadf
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
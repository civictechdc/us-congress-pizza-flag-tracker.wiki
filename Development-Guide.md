# Local Deployment with Scripts

## Step 1 - git clone and/or checkout branch

* Clone this repository
* Checkout a new branch if you are making changes

## Step 2 - Configure .env

**If you have not customized .env** then copy .env.example to .env

    cp .env.example

**If you have customized .env** look to see if there are any changes to .env.example

## Step 3 Set Permissions of Shell Scripts
From the Mac or git bash terminal:
    chmod 777 *.sh

## Step 4 - Execute Scripts

When you are setting up a new environment or working / creating a branch for the first time, execute ./init_python.sh or ./init_condia.sh.  The script also asks you if you want to run the next applicable script.

**Primary Scripts**

| Script | Purpose | Alternative |
| ------ |-----| ------ |
| ./init_python.sh <br/>==== or ====<br/> ./init_conda.sh | - Creates a python or conda environment and calls refresh_python or refresh_conda.sh |
| ./refresh_python.sh or react_conda.sh | Activates python or conda environment and gives option to run ./refresh.sh |
| ./refresh.sh | After running refresh_pip_insta..sh provides option to run each auxillary script listed below and ./run.sh||
| ./run.sh | |

**Auxilairry Scripts**

These scripts are automatically run from ./refresh.sh and can also be run individually.

| Script | Purpose | Alternative |
| ------ |-----| ------ |
| ./refresh_pip_install.sh |
| ./refresh_db_upgrade.sh |
| ./populate_seed_data.sh |

    ./init_python.sh  # will also give you the option to call scripts to execute other steps

=>            ***OR***

    python3 -m venv myenv

**Conda:**

    ./init_conda.sh  # will also give you the option to call scripts to execute other steps

=>            ***OR***

    conda create --name myenv         

## Activate Python or Conda
    
**Python:**

    ./refresh_python.sh  # will also call scripts to execute other steps

=>            ***OR***

    source myenv/bin/activate


**Conda:**

    ./refresh_conda.sh  # will also call scripts to execute other steps

=>            ***OR***

    conda activate myenv

    
## pip install 

=>            ***RECOMMENDED**

    ./refresh.sh # will also give option to execute other steps

=>            ***OR***

    ./refresh_pip_install.sh  

=>            ***OR***

    pip install -r requirements.txt

***Note: if this takes more than about 5 minutes, you can use alternative below***. See https://stackoverflow.com/questions/65122957/resolving-new-pip-backtracking-runtime-issue for one article on the issue.
  
    pip install -r requirements.txt --use-deprecated=legacy-resolver (faster)
     
            
## Create/Upgrade the Database:

    ./refresh_db_upgrade.sh 

=>            ***OR***

    DEBUG=True FLASK_APP=app.py flask db upgrade

## Populating Seed Data:

    ./populate_seed_data.sh 


=>            ***OR***

    python3 populate_seed_data.py

## Start the server

    ./run.sh

=>            ***OR***

    FLASK_APP=app.py FLASK_ENV=development flask run

## Migrating/Making Model Changes

After making changes to one or more models:

./refresh_model_migrate.sh

This should work great for new tables and new columns but may be problematic if you are renaming/dropping tables or columns.

## Log In

Accounts are auto populated with default passwords.  Accounts for federal offices include their accounts include FED-HOSS, FED-ADMIN, FED-AOC, FED-MAIL, FED-HOSS-ADMIN, FED-AOC-ADMIN, and FED-MAIL-ADMIN.  Accounts for state offices are in the form NY-02 and NY-02-ADMIN.  The password is the username plus -1010 (e.g., NY-02-1010).  See security for what these accounts are authorized to do.

# Security
When fully implemented:
- Only FED accounts can add orders and view and update all orders regardless of the associated home office
- State office accounts can view and update orders associated with their home office
- Only accounts ending in ADMIN can change passwords for users associated with their home office, e.g. NY-02-ADMIN can change passwords for NY-02 and NY-02-ADMIN
- Accounts not ending in ADMIN cannot change passwords
- FED-ADMIN is unrestricted from doing any task.  As of when this is written, the only task that is restricted to just FED-ADMIN is maintaining users.

# Running Tests

    pytest -s --verbose

# Test Coverage
     pytest --cov --cov-report html:coverage
     open coverage/index.html

# Viewing Data

`pip install datasette` first if needed, then
`datasette flag.db`


click the link (typically port 8001 on localhost)

or run `sqlite`

### Deploying to Heroku

```

heroku create
heroku git:remote -a codefordc-flag
heroku config:set FLASK_APP=app.py FLASK_ENV=development
heroku run flask db init
heroku run flask db migrate
heroku run flask db upgrade
```

# Ensemble Programming Environment

- https://mobti.me/flagpizza
- https://anydesk.com

# Guidelines
## Proposed
Backend
- When returning an error, use format  {"message": "<error message>", <error_number>).  For example, ???.  See ???.
- Use a parameter class for passing info
- Use table_record_to_json or table_to_json to convert from sqlalchemy to json in util.py
- Convert in the controller, not the actions
- If a function requires three or  more parameters, create a class to hold those params.  See UserParams
as an example.  This simplifies a bunch of code so you don't need to repeat.


## Accepted

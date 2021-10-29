# Local Deployment

## Conda Environment

Read this section if you are using Conda.

If you have not created the conda environment for this project:

    conda create --name myenv 

If the conda environment has been created:

    conda activate myenv
    
Skip next section, go to section on pip install
    

## Python Environment without Conda
    
Read this section if you are not using Conda.

If you have not created a Python environment for this project:

    python3 -m venv myenv
    

Then:
    
    source myenv/bin/activate
    
## pip install
    

    pip install -r requirements.txt ( ***if this takes more than about 5 minutes, see note below*** )


If this takes a very long time, you can use alternative below. See https://stackoverflow.com/questions/65122957/resolving-new-pip-backtracking-runtime-issue for one article on the issue.
  
    pip install -r requirements.txt --use-deprecated=legacy-resolver (faster)
     
            

## Create .env
Copy .env.example to .env

## Creating the Database:

```
rm -rf migrations
rm flag*.db
DEBUG=True FLASK_APP=app.py flask db init
DEBUG=True FLASK_APP=app.py flask db migrate
DEBUG=True FLASK_APP=app.py flask db upgrade
DEBUG=True FLASK_APP=app.py flask init-db
cp flag.db flagtests.db
```

*or run the restart script*
```
./restart.sh
```

After the database has been created:

    FLASK_APP=app.py FLASK_ENV=development flask run
    
*or run the run script*S    
```
./run.sh
```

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

`pip install datasette` first if needed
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

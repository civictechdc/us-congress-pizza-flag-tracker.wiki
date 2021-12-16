Goals: 
- Provide a master script that executes the scripts in the right order
  - enable starting at a particular step in order to save time by skipping over steps that have been done
  - enables skipping over pip install which can take a long time
  - encourages checking for errors at each step

Rename and refactor scripts for easier use:

Put all in same directory

**Main script, the only one you need to execute:**
```
setup.sh
```
- Lists all steps and asks which step to start at.  Press enter to start at the beginning
- If starting at beginning, asks if you want to use Conda or Python.
- After each step, prompt to review errors
- At pip install step, provide option to skip over step

**Supporting scripts**
Python specific scripts:

```
create_python_env.sh
activate_python_env.sh
```
=================
Conda specific scripts:
```
create_conda_env.sh
activate_conda_env.sh
```
===================
Non-language specific scripts
```
pip_install.sh
db_schema.sh
populate_seed_data.sh
run.sh
```




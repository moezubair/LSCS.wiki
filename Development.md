See [Setting Up Environment](https://github.com/moezubair/LSCS/wiki/Setting-Up-Environment) for first time setup instructions.

Every time you work on the project, you will need to set your terminal to use the virtual environment we created in the setup instructions:

1. Switch to the lscs environment: `source ~/.virtualenvs/lscs/bin/activate`
2. You can confirm that you are switched to the new environment by running: `which python`

## Pulling Changes
Every time you update your local repository with newer commits, you must:

1. Navigate into the **project** folder within **lscs**: `cd LSCS/lscs/project`
2. Install any new project dependencies in the virtual environment: `pip install -r requirements.txt`
3. Migrate your database to the latest version: `python manage.py migrate`

## Committing Changes

If you installed new Python dependencies since the last commit, you'll need to update the `requirements.txt` file before committing:

1. Navigate into the **project** folder within **lscs**: `cd LSCS/lscs/project`
2. Rewrite `requirements.txt` file with newest dependencies: `pip freeze > requirements.txt`
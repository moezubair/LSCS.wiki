See [Setting Up Environment](https://github.com/moezubair/LSCS/wiki/Setting-Up-Environment) for first time setup instructions.

Switch to the virtual environment:

1. Open a terminal and navigate the **project** folder: `cd LSCS/lscs/project`
2. Switch to the **lscs** environment: `source ~/.virtualenvs/lscs/bin/activate`

Get the newest project updates:

1. Pull the newest changes: `git pull`
2. Install any new project dependencies in the virtual environment: `pip install -r requirements.txt`
3. Migrate your database to the latest version: `python manage.py migrate`

Run project in terminal:

1. Run a development server: `python manage.py runserver 0.0.0.0:8000`

Run the project in PyCharm:

1. Open up **PyCharm** and open the **lscs** project.
2. Run the project by clicking the **Green Run Arrow** in the top right corner.
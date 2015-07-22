Use the following instructions to set up your environment for the first time. They are designed for Ubuntu.

## Setup Python
1. Make sure **Python 3** is installed: `sudo apt-get install python3`
2. Make sure **pip** is installed: `sudo apt-get install python3-pip`
3. Make sure **virtualenv** is installed: `sudo pip install virtualenv`

## Setup lscs Project
1. Clone **lscs**: `git clone https://github.com/moezubair/LSCS.git`
2. Create directory to hold our virtual environment: `mkdir ~/.virtualenvs`
3. Create virtual environment for lscs: `virtualenv ~/.virtualenvs/lscs`
4. Switch your environment to the new virtual environment: `source ~/.virtualenvs/lscs/bin/activate`
5. Navigate into the **project** folder within **lscs**: `cd LSCS/lscs/project`
6. Install project dependencies in the virtual environment: `pip install -r requirements.txt`
7. Migrate your database to the latest version: `python manage.py migrate`
8. Open the Django shell and pre-populate the database with data:

    ```
    python manage.py shell
    >>>import os
    >>>os.popen('python addchecklist.py').read()
    ```


## Setup PyCharm
1. Install **PyCharm** using the instructions on the [JetBrains website](https://www.jetbrains.com/). You'll need the professional version to use the Django plugin (free for students).
2. Open **PyCharm**. In the welcome screen, click **Open**.
3. Navigate to the **lscs** project you cloned and select the **project** folder within it.
4. After the project opens, choose **File > Settings...**.
5. Under the **Project: project** section choose **Project Interpreter**.
6. Add the interpreter for our virtual environment by clicking the **Settings Icon** to the far right of the interpreter dropdown, then clicking **Add Local**.
7. Navigate to **/home/[user]/.virtualenvs/lscs/bin/** and select **python**. Click **OK** in the settings window.
8. Your PyCharm environment should now be set up. Test the project by clicking the **Green Run Arrow** in the top right corner.
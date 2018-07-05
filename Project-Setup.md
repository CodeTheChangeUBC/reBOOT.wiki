### Technologies Used (+ Installation Links):
- Django 1.11.X
- [Python 2.7.X](https://www.python.org/downloads/release/python-2715/)
- jQuery 3.X
- Javascript
- Celery
- [RabbitMQ](https://www.rabbitmq.com/download.html)
- [PostgreSQL 10.X](https://www.postgresql.org/download/)
- [Heroku](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

***

### Installation Guide:

Note: Steps 8, and 9 are optional.

0. **IMPORTANT!** Decide where to keep the project and **clone the repo using the [clone the repo](https://github.com/CodeTheChangeUBC/reBOOT) on the home page**
1. Install Python 2.7.15 and pip. Linked above
    - [Windows] Download get-pip.py file. Install using: `python install get-pip.py`
    - [macOS] Follow the [this guide](http://docs.python-guide.org/en/latest/starting/install/osx/).

2. Install PostgreSQL and initialize the default schema. Linked above
    - [macOS] Suggest using Postgres.app as it is a lot simpler. https://postgresapp.com/
    - Initialize a default database with name `reboot` and superuser `root`
    - [macOS] Try running the shell script `sh scripts/start_db.sh; sh scripts/create_db.sh` (A talented friend wrote it for another project). It may or may not work
    - Otherwise, reference https://wiki.postgresql.org/wiki/First_steps
3. Open Terminal and install virtualenv

```bash
pip install virtualenv
```

4. Without going inside the project, start a new virtual environment

```bash
virtualenv [env_name] # ie) virtualenv envreboot
```

5. Launch your virtualenv

```bash
# Windows
[env_name]\Scripts\activate # ie) envreboot\Scripts\activate
# macOS / Linux
source [env_name]/bin/activate # ie) source envreboot/Scripts/activate
```

6. Change directory into repo and install dependencies

```bash
cd reBOOT/
pip install -r requirements.txt
```

7. Make a local copy of the `.env.sample` file and rename it to `.env`

8. _Install rabbitMQ using `brew install rabbitmq` on a Mac or the above link_

9. _Install Heroku CLI through the link above_

***

### Project Launch Guide:

Note: Steps 2, and 3 are OPTIONAL. Step 5 will have to be run occasionally when there are database changes to be initialized or to be made. Step 6 will have to be run occassionally whenever there are changes to anything under `static/` folder or to be initialized.

1. Run your PostgreSQL local database

2. _Run a RabbitMQ server on a terminal (Sub-screen 1)_

```bash
rabbitmq-server # Starts up the AMQP broker server
```

3. _Run a Celery worker on another terminal (Sub-screen 2) after activating virtualenv. Note: Step 3 always depends on step 2._

```bash
# [env_name]/Scripts/activate OR source [env_name]/bin/activate
cd reBOOT/
celery worker -A reboot # Starts the job worker
```

4. Now onto the main terminal (Main 1). Activate virtualenv and cd into the project

```bash
# [env_name]/Scripts/activate OR source [env_name]/bin/activate
cd reBOOT/
```

5. Run database migration

```bash
python manage.py migrate
```

6. Collect staticfiles (This will probably the most common cause for server error 500 page showing up.)

```bash
python manage.py collectstatic --no-input
```

7. Launch the project

```bash
python manage.py runserver
```

8. Hopefully, it worked for you 👍
  
  
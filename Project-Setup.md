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

Note: Step 9 is optional.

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

4. Inside the repo, use the setup command

```bash
cd reBOOT/
make setup
```

5. Launch your virtualenv

```bash
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
```

7. Make a local copy of the `.env.sample` file and rename it to `.env`

8. Install rabbitMQ using `brew install rabbitmq` on a Mac or the above link

9. _Install Heroku CLI through the link above_

***

### Project Launch Guide:

Note: Step 5 will have to be run occasionally when there are database changes to be initialized or to be made. Step 6 will have to be run occasionally whenever there are changes to anything under `static/` folder or to be initialized.

1. Run the default command after activating the virtualenv
'''bash
# venv/Scripts/activate OR source venv/bin/activate
make
'''

2. _Run database migration_

```bash
make migrate
```

3. Hopefully, it worked for you 👍

4. Exit the project via
```bash
make exit
```
  
  
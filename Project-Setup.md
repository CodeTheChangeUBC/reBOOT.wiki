### Technologies Used (+ Installation Links):
- Django 1.11.X
- [Python 2.7.X](https://www.python.org/downloads/release/python-2715/)
- jQuery 3.X
- Javascript
- Celery
- [RabbitMQ](https://www.rabbitmq.com/download.html)
- [PostgreSQL](https://www.postgresql.org/download/)
- [Heroku](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

***

### Installation Guide:
0. **IMPORTANT!** Decide where to keep the project and **clone the repo using the [clone the repo](https://github.com/CodeTheChangeUBC/reBOOT) on the home page**
1. Install Python 2.7.15 and pip. Linked above
    - [Windows] Download get-pip.py file. Install using: `python install get-pip.py`
    - [macOS] Follow the [this guide](http://docs.python-guide.org/en/latest/starting/install/osx/).

2. Install PostgreSQL. Linked above
    - [macOS] Suggest using Postgres.app as it is a lot simpler. https://postgresapp.com/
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
[env_name]/Scripts/activate # ie) envreboot\Scripts\activate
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

Note: Steps 8, and 9 are optional.

***

### Project Launch Guide:

Assuming the current directory is just outside of the project directory.

1. Run your PostgreSQL local database
2. Activate the virtualenv
```bash
# Windows
[env_name]/Scripts/activate # ie) envreboot\Scripts\activate
# macOS / Linux
source [env_name]/bin/activate # ie) source envreboot/Scripts/activate
```
3. Run a RabbitMQ server on a separate terminal (Screen 2)
```bash
rabbitmq-server
```
4. Run a Celery worker on another terminal (Screen 3) after activating virtualenv
```
# [env_name]/Scripts/activate OR source [env_name]/bin/activate
cd reBOOT/
celery worker -A reboot
```
5. Launch the project
```bash
```
6. Hopefully, it worked for you 👍

Note: Steps 3, and 4 are OPTIONAL
  
  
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
1. Install Python 2.7.15 and pip. Linked above
  - [Windows] Download get-pip.py file. Install using `python install get-pip.py`.
  - [macOS] Follow the [this guide](http://docs.python-guide.org/en/latest/starting/install/osx/).
2. Install PostgreSQL. Linked above
  - [macOS] Suggest using Postgres.app as it is a lot simpler. https://postgresapp.com/
3. Open Terminal and install virtualenv via `pip install virtualenv`
4. **IMPORTANT!** Decide where to keep the project and **clone the repo using the [clone the repo](https://github.com/CodeTheChangeUBC/reBOOT) on the home page**
5. Without going inside the project, start a new virtual environment using `virtualenv [env_name]`
  - ie) `virtualenv envreboot`
6. Launch your virtualenv by `source [env_name]/bin/activate` 
  - [Windows] env_name/Scripts/activate
  - ie) `source envreboot/bin/activate` or `envreboot/bin/activate`
7. Change directory into repo (`cd reBOOT/`) and install dependencies using `pip install -r requirements.txt`
8. Make a local copy of the `.env.sample` file and rename it to `.env`
9. _Install rabbitMQ using `brew install rabbitmq` on a Mac or the above link_
10. _Install Heroku CLI through the link above_

Note: Steps 9, and 10 are OPTIONAL

***

### Project Launch Guide:

Assuming the current directory is just outside of the project directory.

1. Run your PostgreSQL local database
2. Activate the virtualenv via `source [env_name]/bin/activate`
  - [Windows] env_name/Scripts/activate
3. _Type `rabbitmq-server` command on a different terminal (screen 2)_
4. _Type `celery worker -A reboot` in another terminal (screen 3) after `source [env_name]/bin/activate` and cd'ing into the repo_
5. Launch the project by using `python manage.py runserver`
6. Hopefully, it worked for you 👍

Note: Steps 3, and 4 are OPTIONAL
  
  
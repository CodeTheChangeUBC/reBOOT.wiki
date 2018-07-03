Technologies Used (+ Installation Links):
- Django 1.11.X
- [Python 2.7.X](https://www.python.org/downloads/release/python-2715/)
- jQuery 3.X
- Javascript
- Celery
- [RabbitMQ](https://www.rabbitmq.com/download.html)
- [PostgreSQL](https://www.postgresql.org/download/)
- [Heroku](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

**Clone the repo using the [link](https://github.com/CodeTheChangeUBC/reBOOT) on the home page before doing anything**

Please do the following:
1. Install Python 2.7.15 from https://www.python.org/downloads/release/python-2715/
- [Windows] Download get-pip.py file. Install using `python install get-pip.py`.
1. Install PostgreSQL. Linked above
2. Install virtualenv using `pip install virtualenv` on Command Prompt/Terminal
3. Start a new virtual environment using `virtualenv [env_name]`
4. Launch your virtualenv by `source [env_name]/bin/activate` 
- [Windows] env_name/Scripts/activate
5. Clone the reBOOT repo using the instructions on [README](https://github.com/CodeTheChangeUBC/reBOOT)
6. Change directory (cd) into repo and install dependencies using `pip install -r requirements.txt`
7. Install rabbitMQ using `brew install rabbitmq` on a Mac or the above link
8. Type `rabbitmq-server` command on a terminal
9. Type `celery worker -A reboot` in a new terminal after `source [env_name]/bin/activate` and cd'ing into the repo
10. Launch the project by launching the environment and cd'ing into repo using `python manage.py runserver`
11. Install Heroku CLI through the link above.
12. Set up the `.env` as communicated separately via email.
13. Hopefully it worked for you 👍 
  
  
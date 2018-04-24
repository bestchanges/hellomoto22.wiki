

Prepare environment

    sudo apt-get install -y python3-pip
    sudo pip3 install virtualenv
    # sudo pip3 install virtualenvwrapper
    # do not do it globally mkvirtualenv -p /usr/bin/python3.5 bestminer

Mongo

    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5
    echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
    sudo apt-get install -y apt-transport-https
    sudo apt-get update
    sudo apt-get install -y mongodb-org
    sudo service mongod start

Clone from GIT with your userkey

    git clone git@github.com:egorfedorov29/hellomoto22.git

or

    git clone https://github.com/egorfedorov29/hellomoto22

# Configure

make server/settings.py
```python
MAIL_SERVER = 'smtp.gmail.com'
MAIL_PORT = 465
MAIL_USE_SSL = True
MAIL_USERNAME = 'bestminer@bestminer.io'
MAIL_PASSWORD = 'pass'
MAIL_DEBUG = False
MAIL_DEFAULT_SENDER = 'bestminer@bestminer.io'
```
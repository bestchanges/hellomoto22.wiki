Prepare environment

    sudo apt-get install mongodb
    sudo apt-get install python3-pip
    sudo pip3 install virtualenv
    sudo pip3 install virtualenvwrapper
    mkvirtualenv -p /usr/bin/python3.5 bestminer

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
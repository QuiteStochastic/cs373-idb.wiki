This guide assumes you have git cloned or pulled the latest changes onto your own system.

----------------------
----------------------

# Installation with docker (recommended)

# 1. Install Docker and Docker Compose

### 1.1. Install Docker

Instructions are here: https://docs.docker.com/installation/ubuntulinux/

Basically:

`curl -sSL https://get.docker.com/ | sh`

`sudo usermod -aG docker ubuntu` (or whatever your username is instead of "ubuntu")

Exit and log back in.  optionally run `docker run hello-world` to make sure it works

### 1.2. Install Docker Compose

Instructions are here: https://docs.docker.com/compose/install/

Basically:

    echo 'curl -L https://github.com/docker/compose/releases/download/VERSION_NUM/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose' | sudo bash

Except of course, replace "VERSION_NUM" with an actual version number.  Go to the above link to see what is the latest version.

`sudo chmod +x /usr/local/bin/docker-compose`

Optionally run `docker-compose --version` to make sure it works:

# 2. Bring it all up.

Go into cs373-idb directory and run:

`docker-compose up -d`

The "-d" runs it in daemon mode, so you will not receive output from the server, also the containers that docker-compose brings up (the server itself and the database) will stay up even after you close out of the shell, which running in background does not do indefinitely.  You should use this flag to run the website indefinitely.  If you're just developing, then you can run without the "-d" flag, and the server will run in your terminal, and you can kill it with cntrl-c.

If you run it with "-d" and you want to kill it latter, use "docker ps" to list all the running docker containers, and find the two containers that docker-compose brought up.  One should be called something like "cs373idb_postgres_1" while the other called "cs373idb_web_1".  "docker ps" will tell you what the container ids are.  Then use "docker kill <container id>" on both of them.  

----------------------

----------------------

--------------

# Installation without docker

# 1. Install the necessary software

### 1.1. First install python3 and python3-pip

`sudo apt-get install python3-pip`

### 1.2. Install the app's requirements:

`sudo apt-get install libpq-dev`

`sudo pip3 install -r requirements.txt`

# 2. Bring up the database

### 2.1. install postgres with

`sudo apt-get install postgresql`

### 2.2. Set the password of the DB role "postgres" to be "gotswe"

`sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'gotswe';"`

### 2.3. create the housedowning database.  enter the password you just set when it prompts you.

`sudo -u postgres createdb housedowning -h 127.0.0.1`

From now on, you can manually access the db with:

`psql -U postgres -d housedowning -h 127.0.0.1`

### 2.3. create the tables

`sudo python3 app.py --make-tables`

Then control-c to kill out of the server.

### 2.4. Insert data into DB

`sudo -u postgres psql -d housedowning -a -f ./raw_data/copy.sql`

NOTE: copy.sql needs to use absolute paths.  Because of this, one needs to go into copy.sql and replace the existing absolute paths with the absolute paths on your own machine, which is almost guaranteed to be different.  It will work with docker without any changes, but most likely will not work on your own machine.

# 3. Run the app

`python3 app.py`
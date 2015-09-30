
----------------------

----------------------

--------------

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

# 3. Run the app

`python3 app.py`
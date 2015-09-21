1. Install the necessary software

1.1. First install python3 and python3-pip

1.2) run:

`sudo apt-get install libpq-dev`

`sudo pip3 install -r requirements.txt`


2) Bring up the database

2.1) install postgres with

`sudo apt-get install postgresql`

2.2) configurecreate the housedowning database

`sudo -u postgres createdb housedowning -h 127.0.0.1`

`psql -U postgres -d housedowning -h 127.0.0.1`

2.3) create the tables

`sudo python3 app.py --make-tables`

2.4) Insert the data

`sudo -u postgres psql -d housedowning -a -f ./raw_data/copy.sql`

3) run the app with

`python3 app.py`
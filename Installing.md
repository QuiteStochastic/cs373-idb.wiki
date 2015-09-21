1) Install the necessary software

1.1) First install python3

1.2) run:

`sudo pip3 install -r requirements.txt`


2) Bring up the database

2.1) install postgres with

`sudo apt-get install postgresql'

2.2) create the housedowning database

`sudo -u createdb housedowning`

2.3) create the tables

2.4) Insert the data

`sudo -u postgres psql -d housedowning -a -f ./raw_data/copy.sql`

3) run the app with

`python3 app.py`
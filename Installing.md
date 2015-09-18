1) Install the necessary software

1.1) First install python3

1.2) run:

`pip3 install -r requirements.txt`


2) Bring up the database

2.1) `psql -U webapp -d housedowning -h 127.0.0.1 -W`

Set the passwords as "gotswe"

2.2) Insert the data

`sudo -u postgres psql -d housedowning -a -f ./raw_data/copy.sql`

3) run the app with

`python3 app.py`
Welcome to the json_feeds-flask-website-proof_of_concept wiki!

Instructions:

Install python virtual environment utility.
Deploy one called what you want.

(with your prompt now occupied by the virtualenv you deployed and activated)
do a $ pip install -r requirements.txt 

All system dependecies should be ok now, to check, type:
$pip freeze to list all the installed components


Now install mongoDB on your system,
then find mongo database reader of the likes of Robomongo

Pull the data from artlogic by using the fetch script:
$ python fetch.py

if all goes well you'll be returned to prompt after a couple of seconds

Then head into the /website folder and run:
$ python manage.py runserver

and point your browser to http://localhost:5000

login to the admin area is described in auth.py for this system test
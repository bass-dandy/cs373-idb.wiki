#Setting Up
##Database
Make sure you have postgres installed on your Ubuntu >14 box. Run 'sudo apt-get install postgresql postgresql-contrib'. "PostgreSQL is available in the Ubuntu repository. So you just need to install them with the apt command". [(https://www.howtoforge.com/tutorial/postgresql-on-ubuntu-15-04/)] On your local machine, run `psql -d postgres -f <music-mecca_root>/init_db.sql` to initialize the database.
##Virtual Environment
Create a new virtual by going into `Pycharm/Settings/Project/Project Interpreter/` then click on the gear and select 'create new virtual environment' name it music-mecca_virtualenv. Make sure it's python 3.4
##Config
On your local machine create/add to your `~/.profile` this environmental variable CONFIG_PATH and set it equal to the location of `config.py`. Or if you're using Pycharm edit the configuration of manage and add CONFIG_PATH as well as the path.
##Requirements
run `pip install -r requirements.txt` to install all python modules needed
##Testing
Run 'nosetests nose_tests/' to test all our API calls. Run 'make test' to run all database insertions.  
Welcome to the letitflow wiki!
## Setup

Create python virtual environment
virtualenv airflow_env

Activate it
source airflow_env/bin/activate

Following is required for airflow installation(dependency)
sudo apt-get install python-dev

You might want to upgrade the pip before installing airflow as it went smooth with current version of pip
pip install --upgrade pip

Install airflow, It takes time
pip install airflow

Initialize databse
airflow initdb

Start webserver
airflow webserver -p 8080

You can take a look at webui at localhost:8080
## Setting up and running locally in Linux Environment 
##### Tested with Python 2.7.12 & Linux 4.10.0-37-generic x86_64
- Get [CrowdNav](https://github.com/Starofall/CrowdNav) & install required dependencies
    - [Resource to install setuptools](https://packaging.python.org/tutorials/installing-packages)
    - [Resource to install SUMO for Linux](http://sumo.dlr.de/wiki/Installing/Linux_Build) 
    - Run [Zookeeper & Kafka](https://kafka.apache.org/quickstart#quickstart_startserver)
    - Create a host entry by adding `127.0.0.1 Kafka` to `/etc/hosts` file

- Run [CrowdNav](https://github.com/Starofall/CrowdNav) and start simulation

- Get [ElasticSearch 5.6.3](https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.3.tar.gz) and [follow these instructions](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-elasticsearch-on-ubuntu-16-04) according to ElasticSearch 5.6.3

- Get [OEDA](https://github.com/Starofall/OEDA) 
- In `OEDA/Backend` folder:
    - Run `python setup.py install`
    - Create `config.json` by renaming `config.json.template` located in `/oeda/databases`
    - Run `npm install -g nodemon` 
    - Run `sudo apt-get install python-tk`
    - Run `sudo pip install scikit-optimize`
    - Run `nodemon server.py`

- In `OEDA/Frontend` folder:
    - Run `sudo npm install -g @angular/cli` 
    - Run `sudo npm install`
    - Run `serve.sh` and navigate to `localhost:4200`


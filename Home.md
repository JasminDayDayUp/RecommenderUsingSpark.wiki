Welcome to the RecommenderUsingSpark wiki!


1.cd to your key.pem file and edit the mode:
chmod 400 a3key.pem
2.ssh to EMR:
ssh -i Desktop/a3key.pem hadoop@ec2-35-164-194-23.us-west-2.compute.amazonaws.com

3.set up the pyspark enviroment
export SPARK_HOME=/usr/lib/spark
export PYTHONPATH=$SPARK_HOME/python/lib/py4j-0.9-src.zip:$PYTHONPATH
export PYTHONPATH=$SPARK_HOME/python:$SPARK_HOME/python/build:$PYTHONPATH

4.*import packages before run .py:
sudo pip install flask
sudo pip install cherrypy
sudo pip install paste


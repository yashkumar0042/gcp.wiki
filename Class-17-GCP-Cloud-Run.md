# Cloud Run 
It is used to build and deploy the containerized application written in any programming language (java, python, go, nodeJS, ,net, Ruby)



# Containers -> 
These are the forms of OS virtualization.
# Virtualization → 
to create replicas of physical systems. 

RHEL 8 → virtualization of RHEL8 

Image → container → 

# Difference between VM image and Container Image 
Size - RHEL8 9.9 GB
RHEL - upto MBs 

# Case Study  → 
You need to install ubuntu OS in your windows machines 
Download either oracle virtual box or VMware 
Download ubuntu OS image 
Size of RAM - 16GB , 2GB you will allocate to ubuntu OS image
Space on your windows machines - 10GB HDD, SSD


# To create a sample service 
https://cloud.google.com/run/docs/quickstarts/deploy-container

# To deploy a python service 
https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-service

Open cloud shell
Set up the project
Make directory → mkdir helloworld
Go into directory → cd helloworld 

# Make a files → 
**************************************main.py **************************************
import os

from flask import Flask

app = Flask(__name__)


@app.route("/")
def hello_world():
    name = os.environ.get("NAME", "World")
    return "Hello {}!".format(name)


if __name__ == "__main__":
    app.run(debug=True, host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))

****************************************************************************************************
*******************************************requirements.txt **************************************
Flask==2.1.0
gunicorn==20.1.0
****************************************************************************************************

*******************************************Dockerfile*********************************************

# Use the official lightweight Python image.
# https://hub.docker.com/_/python
FROM python:3.10-slim

# Allow statements and log messages to immediately appear in the Knative logs
ENV PYTHONUNBUFFERED True

# Copy local code to the container image.
ENV APP_HOME /app
WORKDIR $APP_HOME
COPY . ./

# Install production dependencies.
RUN pip install --no-cache-dir -r requirements.txt

# Run the web service on container startup. Here we use the gunicorn
# webserver, with one worker process and 8 threads.
# For environments with multiple CPU cores, increase the number of workers
# to be equal to the cores available.
# Timeout is set to 0 to disable the timeouts of the workers to allow Cloud Run to handle instance scaling.
CMD exec gunicorn --bind :$PORT --workers 1 --threads 8 --timeout 0 main:app
****************************************************************************************************
*******************************************[.dockerignore](https://github.com/GoogleCloudPlatform/python-docs-samples/blob/HEAD/run/helloworld/.dockerignore) *************************************
Dockerfile
README.md
*.pyc
*.pyo
*.pyd
__pycache__
.pytest_cache
************************************************************************************************
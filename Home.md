# Installation Document

## launch the EC2 instance
1. Launch instance using Deep Learning AMI  (Ubuntu 16.04.3 LTS)
1. Choose an Instance Type depends upon requirement
1. Configure Instance Details, choose Network, and then choose the entry for your default VPC
1. Check EBS Storage.
1. Configure Security Group
1. Review and Launch

## Clone the code
1. SSH to new created server
1. Create directory /opt/apps/
1. Change ownership of apps to ubuntu
	`sudo chown ubuntu:ubuntu apps/`
1. Activate virtualenv using `source activate pytorch_p36`
1. git clone -b test git@github.com:xkrieg/emosta_api.git

## Install system related packages
1. sudo apt-get install redis-server
1. sudo apt-get install supervisor
   1. sudo cp conf/emosta.conf /etc/supervisor/conf.d/
   1. sudo supervisorctl reread
   1. sudo supervisorctl reload
1. sudo apt-get install nginx

## Install libraries
1. Install dlib using following steps:
	a. git clone https://github.com/davisking/dlib.git
	b. cd dlib
	c. mkdir build; cd build; cmake .. -DDLIB_USE_CUDA=0 -DUSE_AVX_INSTRUCTIONS=1; cmake --build .
	d. cd ..
	e. python3 setup.py install --yes USE_AVX_INSTRUCTIONS --no DLIB_USE_CUDA
1. pip install face-recognition
1. cd emosta_api/
1. pip install -r requirements.txt 
1. sudo cp conf/api.emosta.com /etc/nginx/sites-enabled/
1. copy SSL files to /etc/nginx/ssl/
1. After this supervisor should have two process running:
	a. celeryd-emosta
	b. emosta
1. Map IP with subdomain
1. Access newely created subdomain.







# Installation Document

### launch the EC2 instance
1. Launch instance using Deep Learning AMI  (Ubuntu 16.04.3 LTS)
1. Choose an Instance Type depends upon requirement
1. Configure Instance Details, choose Network, and then choose the entry for your default VPC
1. Check EBS Storage.
1. Configure Security Group
1. Review and Launch

### Clone the code
1. SSH to new created server
1. Create directory /opt/apps/
1. Change ownership of apps to ubuntu
	`sudo chown ubuntu:ubuntu apps/`
1. Activate virtualenv using `source activate pytorch_p36`
1. git clone -b test git@github.com:xkrieg/emosta_api.git

### Install libraries
1. Install dlib using following steps:
   * git clone https://github.com/davisking/dlib.git
   * cd dlib
   * mkdir build; cd build; cmake .. -DDLIB_USE_CUDA=0 -DUSE_AVX_INSTRUCTIONS=1; cmake --build .
   * cd ..
   * python3 setup.py install --yes USE_AVX_INSTRUCTIONS --no DLIB_USE_CUDA
1. pip install face-recognition
1. cd /opt/apps/emosta_api/
1. pip install -r requirements.txt 

### Install system related packages
1. cd /opt/apps/emosta_api/
1. sudo apt-get install redis-server
1. sudo apt-get install supervisor
   * sudo cp conf/emosta.conf /etc/supervisor/conf.d/
   * sudo supervisorctl reread
   * sudo supervisorctl reload
1. sudo apt-get install nginx
   * sudo cp conf/api.emosta.com /etc/nginx/sites-enabled/
   * copy SSL files to /etc/nginx/ssl/
1. Map IP with subdomain
1. Access newely created subdomain.

## Alternate way
* I created a AMI `base_image_new_api_server - ami-3cb0255a` which contains all the above mentioned configurations. 
* It is available in my account under `My AMIs`
* To use this please follow step `launch the EC2 instance`
* Map its IP with subdomain
* Access it







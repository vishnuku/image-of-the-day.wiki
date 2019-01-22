# Installation Document

### launch the EC2 instance
1. Launch instance using Deep Learning AMI  (Ubuntu 16.04.3 LTS)
2. Choose an Instance Type depends upon requirement
3. Configure Instance Details, choose Network, and then choose the entry for your default VPC
4. Check EBS Storage.
5. Configure Security Group
6. Review and Launch


#Install required dependencies
1. SSH to new created server
2. Create directory /opt/apps/
3. Change ownership of apps to ubuntu
	`sudo chown ubuntu:ubuntu apps/`
4. Activate virtualenv using `source activate pytorch_p36`
5. sudo apt-get install redis-server
6. sudo apt-get install supervisor
7. Install dlib using following steps:
	a. git clone https://github.com/davisking/dlib.git
	b. cd dlib
	c. mkdir build; cd build; cmake .. -DDLIB_USE_CUDA=0 -DUSE_AVX_INSTRUCTIONS=1; cmake --build .
	d. cd ..
	e. python3 setup.py install --yes USE_AVX_INSTRUCTIONS --no DLIB_USE_CUDA
8. pip install face-recognition
9. git clone -b test git@github.com:xkrieg/emosta_api.git
10. cd emosta_api/
11. pip install -r requirements.txt 
12. sudo cp conf/emosta.conf /etc/supervisor/conf.d/
13. sudo apt-get install nginx
14. sudo cp conf/api.emosta.com /etc/nginx/sites-enabled/
15. copy SSL files to /etc/nginx/ssl/
16. sudo supervisorctl reread
17. sudo supervisorctl reload
18. After this supervisor should have two process running:
	a. celeryd-emosta
	b. emosta
19. Map IP with subdomain
20. Access newely created subdomain.



# Team Databoss  &nbsp;&nbsp; ![](https://travis-ci.org/CPSECapstone/Databoss.svg?branch=master)   

## Setup Instructions  
1. #### Create EC2 Instance
* Note: You can also create an EC2 instance with any settings you prefer and skip to step 2, the instructions below are for beta-testers* 
* Click "Launch Instance". You will be redirected to the "Quick Start" tab
* Check "Free tier only" on the navigation tab
* Select _Amazon Linux AMI 2017.09.1 (HVM), SSD Volume Type_. A free tier instance type will be automatically selected for you. 
* Click "Next" until you reach the "Review" step. 
* Click "Review and Launch" and ensure that all of your settings are default.
* Click "Launch". Here you will be asked to attach an existing key pair or create a new key pair. 

2. #### Create a key pair
* Click Launch instances 
* Will ask you to create a new key pair or choose an existing key pair
* If creating new key pair:
   * Give it a name (e.g. databossKey)
   * REQUIRED: Download key pair
   * NOTE: Your key pair should be located in the same directory as where you will connect to your EC2 instance in your terminal
* Your instances should launch 
3. #### Create an IAM role
* Go up to Services > IAM > Roles > Create Role
   * Select "AWS Service" and choose "EC2" for the service that will use this role. 
   * Click "Next: Permissions"
   * Check "AdministratorAccess" to add this policy to your IAM Role
   * Click "Next: Review" 
   * Enter a role name (e.g. mycrt-role) and role description
   * Click "Create role"
4. #### Select created EC2 instance  
* Navigate back to EC2 page (Services -> EC2) 
* Click on your newly created instance under "Running Instances"
* Actions -> Instance Settings -> Attach/Replace IAM Role  
* Attach IAM Role that was just created
* Click "Apply"
5. #### Setup Security Group 
* Scroll horizontally to expose the "Security Groups" column under your EC2 instance
* Click on the Launch Wizard. You will see your security group appear at the bottom of the page.
  * Click the "Inbound" tab
  * Click Edit > Add Rule
  * Add rule with Type: Custom TCP Rule, Port Range: 5000, Source: Anywhere
  * Add another rule with Type: HTTP, Port Range: 80, Source: My IP address  
  * Add another rule with Type: SSH, Port Range: 22, Source: Custom
6. #### Create a S3 bucket to store capture and replay files
7. #### Set up your RDS instance
* Create RDS
   * Recommended to use free tier 
   * DB engine version recommended: mysql 5.6.39
   * Availability zone - any of the US west 1 region ones (REQUIRED)
   * Select all the log exports
* Create a new parameter group (cannot use default):
   * General_log parameter: should have value 1
   * General log file parameter : should be false 
   * log_output parameter:  should have TABLE format
   * slow_query_log parameter: should have value 1 (default is 0 or no logging)
   * Long_query_time: should have value 2, which will log queries that take longer than 2 seconds to run.
* Save
* Add parameter group just created to your RDS instance
  * Modify DB Instance
  * Change DB parameter group
* Security groups for RDS instance (Security Group Rules):
   * Inbound 'Source' - Anywhere
   * Outbound 'Source' - Anywhere
* Reboot your RDS instance (Instance Actions -> Reboot)
8. #### Access Rights to KeyPair to SSH to EC2
Try to connect to your EC2 and follow instructions!
Run this command in whatever directory your KeyPair is stored. 
* `chmod 400 <keyPair.pem>`
9. #### Connect to Instance
In your EC2 instance services click on your instance and select connect. Use the "ssh" path under example in the same location as where your keyPair is located.

10. #### Setup EC2 Instance to run our application
* Run `sudo su` (this changes your user to root)
*  `yum install git`
*  `sudo yum -y install python34 python34-pip` (since ec2 doesn’t have python 3.6 run this package)
    1. ###### Create Virtual Environment in EC2 Instance
              * $ pwd
              * $ mkdir venv (this is the folder in which your virtual environment will be stored)
              * $ cd venv
              * $ pwd (should be /home/ec2-user/venv) 
              * $ virtualenv -p /usr/bin/python3.4 python34
              * If successful, the output will be the following:
		       ** ‘Running virtualenv with interpreter /usr/bin/python3.4
		       **  Using base prefix '/usr'
		       ** New python executable in python34/bin/python3.4
		       ** Also creating executable in python34/bin/python
		       ** Installing setuptools, pip...done.’
              * Activate the virtual environment: $ source <pwd path>/python34/bin/activate
              * Now pip3 install boto3
              * Now install all the packages we have installed for our app 
                 *  pip3 install flask
                 *  pip3 install pymysql
                 *  pip3 install botocore
                 *  pip3 install pytz
                 *  pip3 install flask_sqlalchemy
* Update the /etc/sysconfig/clock file with pacific time zone (Make sure you are a root user)
   * `sudo vim /etc/sysconfig/clock`
   * Locate the ZONE entry. Change 'ZONE' to ZONE="America/Los_Angeles"
   * DO NOT change the UTC=true entry to another value
* Run `sudo ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime` (this creates a link between your local time file and the time zone file)
* Reboot ec2
   * `sudo reboot`
* Wait a few seconds for reboot to complete
* Connect to your ec2 instance again by using the "ssh" path under example in the connect button
* Activate your virtual environment 
   * source <pwd>/venv/python34/bin/activate

11. #### Clone Databoss repository
`$ git clone -b production https://github.com/CPSECapstone/Databoss.git`

12. #### $ cd Databoss 

13. #### Run `python3 app.py`

14. #### Go to URL
* In your EC2 instance under Description find Public DNS and copy it
* In your browser go to `<publicDNS>:5000`

## Continuous Integration: Travis CI 
To view more information about the build status of the Databoss application, visit: 
https://travis-ci.org/CPSECapstone/Databoss
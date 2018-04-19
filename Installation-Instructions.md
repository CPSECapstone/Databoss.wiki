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
* Your instances should launch 
3. #### Create an IAM role
* Services > IAM > Policies > Create Policy
   * Service: S3
   * Actions: click on button 'All S3 actions'
   * Resources > Specific > Bucket > Add ARN 
      * type the name of your bucket that you want to send your capture and metric log files too
   * Review Policy
   * Give a name to your policy (e.g. myS3_policy)
   * Create Policy
* Go up to Services > IAM > Roles > Create Role 
* Choose EC2 for the service that will use this role. 
* Attach policy you just created to the IAM Role
* Also attach 'AmazonRDSFullAccess' policy to IAM Role
* Click next. 
* Enter role name (e.g. mycrt-role)
4. #### Select created EC2 instance  
* Navigate back to EC2 page, click on your newly created instance under 'Running Instances'
* Actions -> Instance Settings -> Attach IAM Role  
* Attach IAM Role that was just created
5. #### Setup Security Group 
> Find security group under your EC2 instance  
    >> click on the Launch Wizard  
    >> Set Inbound Rules:  
        1. Click Edit > Add Rule  
        2. Type: Custom TCP Rule  
        3. Port Range: 5000  
        4. Source: Anywhere  
        5. Add another rule with type: HTTP and source: My IP address  
6. #### Create a S3 bucket to store capture and replay files
7. #### Create a bucket policy
> Visit this link and follow the steps below: http://awspolicygen.s3.amazonaws.com/policygen.html
>> 1. Type of Policy: S3 Bucket Policy  
>> 2. Principal: * 
>> 3. Actions: GetObject  
>> 4. Amazon Resource Name (ARN): ARN_EXAMPLE/* (Under S3 > Highlight bucket > Popup should have 'Copy Bucket ARN' option) 
>> 5. Click Generate Policy 
>> 6. Copy generated policy to clipboard 
8. #### Add a policy to your S3 bucket
> Select Bucket -> Permissions -> Bucket Policy  
> Copy the generated policy into the statements and save
9. Set up your RDS instance
* Create RDS
   * DB engine version recommended: mysql 5.6.39
   * Availability zone - any of the US west 1 region ones (REQUIRED)
   * Select all the log exports
* Create a new parameter group (cannot use default):
   * General log parameter: should have value 1 and false
   * General log file parameter : should be false 
   * Log output parameter:  should have TABLE format
   * Slow_query_log parameter: should have value 1 (default is 0 or no logging)
   * Long_query_time: should have value 2, which will log queries that take longer than 2 seconds to run.
* Save
* Add parameter group just created to your RDS instance
* Security groups for RDS instance:
   * Inbound source - Anywhere
   * Outbound source - Anywhere
* Reboot
10. #### Access Rights to KeyPair to SSH to EC2
* Try to connect to your EC2 and follow instructions!
> chmod 400 <keyPair.pem>
11. #### Connect to Instance
> In your EC2 instance services click on your instance and select connect. Use the "ssh" path under example in the same location as where your keyPair is located.
12. #### Setup EC2 Instance to run our application
* Update the /etc/sysconfig/clock file with pacific time zone
   * sudo vim /etc/sysconfig/clock
   * Locate the ZONE entry. Change 'ZONE' to ZONE="America/Los_Angeles"
   * DO NOT change the UTC=true entry to another value
* Run sudo ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime (this creates a link between your local time file and the time zone file)
* Reboot ec2
   * sudo reboot
* Connect to your ec2 instance again by using the "ssh" path under example in the connect button
* Run 'sudo su' (this changes your user to root)
*  yum install git
*  sudo yum -y install python34 python34-pip (since ec2 doesn’t have python 3.6 run this package)
    1. ###### Create Virtual Environment in EC2 Instance
              * Run command 'pwd'
              * mkdir venv (this is the folder in which your virtual environment will be stored)
              * cd venv
              * check pwd again
              * virtualenv -p /usr/bin/python3.4 python34
              * to know if its successful this should be the output:
		       ** ‘Running virtualenv with interpreter /usr/bin/python3.4
		       **  Using base prefix '/usr'
		       ** New python executable in python34/bin/python3.4
		       ** Also creating executable in python34/bin/python
		       ** Installing setuptools, pip...done.’
              * source <pwd path>/python34/bin/activate <— this activates the virtual environment
              * Now pip3 install boto3
              * Now install all the packages we have installed for our app 
                 *  pip3 install flask
                 *  pip3 install pymysql
                 *  pip3 install botocore
                 *  pip3 install pytz
                 *  pip3 install flask_sqlalchemy

13. #### Clone Databoss repository
> $ git clone -b production https://github.com/CPSECapstone/Databoss.git
14. #### Run python3 app.py
15. #### URL: publicDNS:5000

## Continuous Integration: Travis CI 
To view more information about the build status of the Databoss application, visit: 
https://travis-ci.org/CPSECapstone/Databoss
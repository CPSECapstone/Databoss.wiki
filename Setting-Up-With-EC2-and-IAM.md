# Team Databoss  &nbsp;&nbsp; ![](https://travis-ci.org/CPSECapstone/Databoss.svg?branch=master)
## Technologies:


7. 

9. 
10. 
    1.
    4. 
        1. 
        9. now git clone the Databoss project
            1. *** changes that need to be made in project if we haven’t done it yet, by making these changes we can’t test it on our local machine ***
                1. no mention of access key or secret key in any of the files
                2. in app.py at the bottom where it says app.run(debug….) => now should read app.run(‘0.0.0.0’)
        10. now run python3 app.py
            1. the thing you usually see in pycharm should be shown in terminal if everything is working properly
        11. go to your ec2 instance and get your public DNS name
            1. input this url = publicDNS:5000 (make sure colon and 5000 are attached to this dns)
                1. your public dns should end in compute.aws.com (i think or something along these lines)

## Setup Instructions  
1. #### Create EC2 Instance
> Free tier version
2. #### Create a key pair
3. #### Create an IAM role
> Attach Administrator Access policy to the IAM Role
4. #### Select created EC2 instance  
> Actions -> Instance Settings -> Attach IAM Role
> Attach IAM Role that was just created
5. #### Setup Security Group 
> Find security group under your EC2 instance
    >> click on the Launch Wizard
    >> Set Inbound Rules:
        1. SSH anywhere
        2. HTTP My IP address
        3. Custom TCP port 5000
6. #### Access Rights to KeyPair to SSH to EC2
> chmod 400 <keyPair.pem>
7. #### Connect to Instance
> Use this path to SSH into the EC2 instance
8. #### Setup EC2 Instance to run our application
>  Run 'sudo su' (this changes your user to root)
>  yum install git
>  sudo yum -y install python34 python34-pip (since ec2 doesn’t have python 3.6 run this package)
    1. ### Create Virtual Environment in EC2 Instance
    > Run command 'pwd'
    > mkdir venv (this is the folder in which your virtual environment will be stored)
    > cd venv
    > check pwd again
    > virtualenv -p /usr/bin/python3.4 python34
        >> to know if its successful this should be the output:
		>‘Running virtualenv with interpreter /usr/bin/python3.4
		> Using base prefix '/usr'
		> New python executable in python34/bin/python3.4
		> Also creating executable in python34/bin/python
		> Installing setuptools, pip...done.’
        6. source <pwd path>/venv/python34/bin/activate <— this activates the virtual environment
        7. now pip3 install boto3
        8. now install all the packages we have installed for our app (heres what i can remember i may have forgotten some of them but when running the app it’ll tell you if theres no module)
            1. pip3 install flask
            2. pip3 install pymysql
            3. pip3 install botocore
            4. pip3 install pytz
> $ git clone https://github.com/CPSECapstone/Databoss.git

## Alternatives
To install the Python Flask package through PyCharm Community Edition, see instructions below: 
1. PyCharm Community Edition -> Preferences
2. Project Databoss-> Project interpreter
3. Click "+" button on bottom left corner of main popup display
4. At the top of the popup, search for "Flask" 
5. Click on "Install Package" in the bottom left corner
6. Click "OK"

## Running the application 
Please make sure all of the dependencies are installed and refer to the installation instructions above before continuing. <br/>
The following command will run the application and if successful, will start the web application on http://127.0.0.1:5000/. 
> python3 app.py

## Continuous Integration: Travis CI 
To view more information about the build status of the Databoss application, visit: 
https://travis-ci.org/CPSECapstone/Databoss
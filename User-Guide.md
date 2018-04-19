## Install & Set Up Application on EC2
First, make sure you have your RDS and EC2 instances set up and running. The Databoss repository should be installed on your EC2 instance. Instructions can be found [here](https://github.com/CPSECapstone/Databoss/wiki/Installation-Instructions).

## Start Up Instructions
If you've already followed the installation instructions and simply want to get the application back up and running here's how to do it: 
1. Navigate to EC2 on AWS
2. Go to Running Instances > Select your running instance > Click connect
    * Copy the example command (looks similar to `ssh -i "_.pem" ec2-user@....."`)
3. Open an SSH client and navigate to the directory where your key is stored (.pem file) 
4. Paste the copied example command into the command line (this logs you into your EC2 instance) 
5. `cd venv` (you should have previously created a `venv` folder from the installation instructions)
6. Activate the virtual environment: 
    * `source <pwd path>/python34/bin/activate`
7. Change into application directory 
    * `cd Databoss`
8. Start application
    * `python3 app.py`
9. Return to EC2 instance on AWS > Select your running EC2 instance > Description tab > copy Public DNS 
10. In your browser, navigate to `<Copied Public DNS>:5000`
 

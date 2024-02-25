# EC2

Amazon Web Services automatically set up a user for us called `ec2-user`, which we can use to ssh onto a machine.


## SSH

1. Open an SSH client.

2. Locate your private key file. The key used to launch this instance is ec2first.pem

Run this command, if necessary, to ensure your key is not publicly viewable.
 > `chmod 400 "ec2.pem"`

3. Connect to your instance using its Public DNS: ##ip##.eu-central-1.compute.amazonaws.com

Example: 
> `ssh -i "ec2.pem" ec2-user@##ip##.eu-central-1.compute.amazonaws.com`

## Install Docker on EC2

> `sudo amazon-linux-extras install docker`

OR

> `sudo yum update -y`

> `sudo yum -y install docker`

> `sudo service docker start`

> `sudo usermod -a -G docker ec2-user`

THEN RUN:

> `sudo service docker start`

FINALY: 

> `sudo docker run -d -rm -p 80:80 docker-hub/node-starter:tagname`

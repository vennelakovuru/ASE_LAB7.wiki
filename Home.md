Welcome to the ASE_LAB7 wiki!

•	Login into AWS account.
[[/Images/Image1.PNG|Image1]]
•	Click on service -> under Compute click on EC2
 
•	EC2 dashboard
 
•	To Launch the instance, click on Launch instance
 
•	To launch the instance, we need to follow below steps.
 

•	Choose an Amazon Machine Image (AMI). Here we are going to select Ubuntu Server 18.04 LTS (HVM), SSD Volume Type - ami-0fc20dd1da406780b (64-bit x86) / ami-0959e8feedaf156bf (64-bit Arm)
 
•	Select free tier eligible instance
 
•	Configuration settings for the instance should be made default 
 
•	Default Storage should be added size(8Gb)
 
•	Key value pair should be added for the instance
 
•	Here for every type there will be different port
 
•	Review all the configuration settings of the instance
 

We can create new pair value or use the existing pair value
 
•	After launching the instance we get .pem file, we need to change the file into .ppk format by following the below steps
•	Download PuTTYGen, Putty, Pageant  for 64 bit windows operating system.
•	Now open PuTTYGen, click on load and select the .pem file
 

 
•	Now click on save private key by creating passphrase or without creating it
 
•	Save the file as .ppk format and open pageant and click on add key . select the private key and the pageant will be running on background
 
•	Open putty
•	Host name should be public DNS (IPV4) (my instance IPV4: ec2-3-12-102-199.us-east-2.compute.amazonaws.com )
 
Under category>connect>click on data  Auto-login username should be Ubuntu 
Click on SSH >Auth> check on Allow agent forwarding, and Browse .ppk file and click on Open.
 
•	Now install node.js by running the below command
 
•	Check the Node.js version by giving below command

 
•	Check if Git is installed , by giving command git --help
 
•	Now clone the Git repository by giving git link
 
•	Go to the path where .js is located and run ‘npm install’ and node ----.js command. 
 
•	To display on web browser, we need to copy Public DNS from instances page, paste it on web browser, and append port :3000
•	Check whether the output is displayed on browser
•	Here it is not displayed because, 3000 port is not added into the security group.
 
•	For the instance we have launched, we are going to edit inbound rules

 
•	We are adding port 3000 under Custom TCP and then save the Rule
 
•	Inbound rules are successfully edited
 
•	Check the inbound rules after saving
 
•	Now To display on web browser, we need to copy Public DNS from instances page, paste it on web browser, and append port :3000 and output is successfully displayed on web browser.

 

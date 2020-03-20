Welcome to the ASE_LAB7 wiki!

•	Login into AWS account.
•	Click on service -> under Compute click on EC2

[[/Images/Image1.png|Image1]]
 
•	EC2 dashboard

[[/Images/Image2.png|Image2]]

•	To Launch the instance, click on Launch instance

[[/Images/Image3.png|Image3]]

•	To launch the instance, we need to follow below steps.

[[/Images/Image30.png|Image30]]

•	Choose an Amazon Machine Image (AMI). Here we are going to select Ubuntu Server 18.04 LTS (HVM), SSD Volume Type - ami-0fc20dd1da406780b (64-bit x86) / ami-0959e8feedaf156bf (64-bit Arm)

[[/Images/Image4.png|Image4]]
 

•	Select free tier eligible instance

[[/Images/Image5.png|Image5]]
 

•	Configuration settings for the instance should be made default 

[[/Images/Image6.png|Image6]]
 

•	Default Storage should be added size(8Gb)

[[/Images/Image7.png|Image7]]


 
•	Key value pair should be added for the instance

[[/Images/Image8.png|Image8]]
 

•	Here for every type there will be different port

[[/Images/Image9.png|Image9]]
 

•	Review all the configuration settings of the instance

[[/Images/Image10.png|Image10]]
 
•	We can create new pair value or use the existing pair value

[[/Images/Image11.png|Image11]]
 
•	After launching the instance we get .pem file, we need to change the file into .ppk format by following the below steps
•	Download PuTTYGen, Putty, Pageant  for 64 bit windows operating system.
•	Now open PuTTYGen, click on load and select the .pem file
 
[[/Images/Image12.png|Image12]]

[[/Images/Image13.png|Image13]]
 
•	Now click on save private key by creating passphrase or without creating it

[[/Images/Image14.png|Image14]]

•	Save the file as .ppk format and open pageant and click on add key . select the private key and the pageant will be running on background

 [[/Images/Image15.png|Image15]]

•	Open putty
•	Host name should be public DNS (IPV4) (my instance IPV4: ec2-3-12-102-199.us-east-2.compute.amazonaws.com )
  
[[/Images/Image16.png|Image16]]

•	Under category>connect>click on data  Auto-login username should be Ubuntu 

[[/Images/Image17.png|Image17]]

•	Click on SSH >Auth> check on Allow agent forwarding, and Browse .ppk file and click on Open.

[[/Images/Image18.png|Image18]]
 
•	Now install node.js by running the below command

[[/Images/Image19.png|Image19]]
 
•	Check the Node.js version by giving below command

[[/Images/Image20.png|Image20]]

•	Check if Git is installed , by giving command git --help

[[/Images/Image21.png|Image21]]
 
•	Now clone the Git repository by giving git link

[[/Images/Image22.png|Image22]]
 
•	Go to the path where .js is located and run ‘npm install’ and node ----.js command. 

[[/Images/Image23.png|Image23]]
 
•	To display on web browser, we need to copy Public DNS from instances page, paste it on web browser, and append port :3000
•	Check whether the output is displayed on browser
•	Here it is not displayed because, 3000 port is not added into the security group.

[[/Images/Image24.png|Image24]]
 
•	For the instance we have launched, we are going to edit inbound rules

[[/Images/Image25.png|Image25]]
 
•	We are adding port 3000 under Custom TCP and then save the Rule
 
[[/Images/Image26.png|Image26]]

•	Inbound rules are successfully edited

[[/Images/Image27.png|Image27]]
 
•	Check the inbound rules after saving

[[/Images/Image28.png|Image28]]
 
•	Now To display on web browser, we need to copy Public DNS from instances page, paste it on web browser, and append port :3000 and output is successfully displayed on web browser.

 [[/Images/Image29.png|Image29]]


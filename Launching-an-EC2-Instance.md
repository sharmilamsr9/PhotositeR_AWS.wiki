Set up Amazon EC2

You have to have an AWS account to do the following steps.

1)Login in to you AWS account and navigate to the EC2 Dashboard that looks like this.
![ee](https://raw.githubusercontent.com/sharmilamsr9/PhotositeR_AWS/master/Wiki_Images/Ec2_Instance_Launch_Images/Image%201.png)
Then click on the Launch Instance

2)Select an AMI. I choose the following

![ee](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image2.png)

3)Next we choose the Instance type
![ee](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image3.png)

4)Set the Security group
![ee](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image4.png)

5)Then after clicking on 'Review And Launch'. Create a new key pair.
![ee](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image5.png)
6)Click on "View Instances"
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image6.png)

7) Connect to the EC2 Instance.Click on your Instance you want to connect to and click on "CONNECT"
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image7.png)
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image8.png)

8)In our command line, we would have to go to the directory that has our key pair file and then run this command
```
ssh -i "PhotositedemokeyPwd.pem" ubuntu@ec2-54-167-152-249.compute-1.amazonaws.com
```
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image9.png)
9)Installing Docker on EC2 Instance
10)Install the most recent Docker Community Edition package
```
sudo snap install docker
```
11) Login into the docker
```
sudo docker login
```
12) Pull the docker image into ec2
```
sudo docker pull sharmilamsr9/photosite
```
13)Run this docker container
```
sudo docker run -p 3000:3000 -t sharmilamsr9/photosite

```
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image10.png)

14)Once the server is up and listens to the port 3000 , go back to aws console and copy the Public IPv4 address.
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image11.png)

15) Now open a new tab in the browser and paste this ipv4 addres followed by ":3000/user/index" as shown in the below screenshot.
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image12.png)

16) We can see that the application is running successfully.
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Ec2_Instance_Launch_Images/Image13.png)


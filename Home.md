#  Section 1: Intro and Purpose

### Describe your Project
This is a Ruby on Rails (RoR) application that implements a Photo Sharing site where the data is pre-entered into a SQL-Lite database.This project involves the MVC pattern. The objective of this project is to obtain knowledge on creating an application in Ruby on Rails, and testing it locally using Docker for containerization and deploying this container into Amazon EC2 Instance(VM).

This Application has the following 2 endpoings:
1) localhost:3000/user/index:
When this URL is referenced the application must return a Web page that displays a list of all users in the database. The user names must be links: clicking on a user name must display the photos for that user.

2) localhost:3000/user/photo/id – return a web page where id parameter is the User Id and it displays all the all Photos associated with that User Id and under each photo, it displays all the comments for that photo with the corresponding author of the comment.

We will be creating three models namely User,Photo,Comment. Migration files are updated to create tables in database and Controller is created to get the data from database. Create controllers and views that implement two URLs.


###  URL to YouTube Video (that features going over how you created your EC2 configured instance): 
[https://youtu.be/ySR3wyMNguo](https://youtu.be/ySR3wyMNguo)
- URL showing launch of EC2 instance: [https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Launching-an-EC2-Instance](https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Launching-an-EC2-Instance)

### Discuss how your group discovered how to create a Docker Container and show how it was made

- URL showing how create and Configure EC2 instance: [https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Launching-an-EC2-Instance](https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Launching-an-EC2-Instance)
- Creating a Docker Image locally and pushing into Docker Hub(Dockerize Photosite Application): [https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Creating-a-Docker-Image-locally-and-pushing-into-Docker-Hub(Dockerize-Photosite-Application)](https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Creating-a-Docker-Image-locally-and-pushing-into-Docker-Hub(Dockerize-Photosite-Application))
- Youtube link for locally implementing application in RubyMine and local docker creation : [https://youtu.be/bG1EfRwchwI](https://youtu.be/bG1EfRwchwI)

### S3 bucket creation:
Youtube link: [https://youtu.be/KBljVQpJMsc](https://youtu.be/KBljVQpJMsc)

Screenshot link: [https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/S3-bucket-creation](https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/S3-bucket-creation)

# SECTION 2: Demonstration of Application working -successfully deployed via Docker & runs

### SHOW A SEPERATE SCREEN SHOT FOR each new screen a user sees in using your application on the EC2 deployment featuring YOUR personal Docker Container in YOUR AWS account

[https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Photosite-Application-screenshots-from-EC2](https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Photosite-Application-screenshots-from-EC2)

- URL featuring docker container and how create and Configure EC2 instance: [https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Launching-an-EC2-Instance](https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Launching-an-EC2-Instance)

### SHOW A SEPARATE SCREEN SHOT(s) showing the usage inside the Amazon AWS console

The below graphs show the CPU utilization of the EC2 instance, Disk Reads, Disk Read, Network packets etc.

![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/CpuUsage_Images/CpuUsage1.png)
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/CpuUsage_Images/CpuUsage2.png)
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/CpuUsage_Images/CpuUsage3.png)

### S3 bucket creation:
Youtube link: [https://youtu.be/KBljVQpJMsc](https://youtu.be/KBljVQpJMsc)

Screenshot link: [https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/S3-bucket-creation](https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/S3-bucket-creation)

# SECTION 3 :

Photosite application is working successfully both in local and on EC2 Instance!!!!:)

# SECTION 4: YouTube URL

Below is the youtube URL covering all the points.

[https://youtu.be/uMKc1wxsRXo](https://youtu.be/uMKc1wxsRXo)
# SECTION 5: Special ISSUE 1 

The below link is having the explanation on Issue1 along with screenshots.
[https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Special-ISSUE-1](https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Special-ISSUE-1)
# SECTION 6: Special ISSUE 2

The below link is having the explanation on Issue2 along with screenshots.
[https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Special-ISSUE-2](https://github.com/sharmilamsr9/PhotositeR_AWS/wiki/Special-ISSUE-2)
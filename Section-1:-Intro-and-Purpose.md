This project describes the MVC (model-view-controller) based photo-sharing website using Ruby-on-Rails with SQLite database and deploying into an Amazon EC2 instance. The objective of this project is to get hands on experience in creating a photo-site application in Ruby on Rails, creating and using a Docker Container, deploying Ruby on Rails system into Docker Container and Docker Container to an EC2 (AWS) instance.

• Creating Photo-site Application • Create and use Docker container, deploy Ruby on Rails system into this Docker Container. • Deploy using the Docker Container to an EC2 (AWS) instance.

We start the with creating of three models- User, Photo, Comment. Migration files are updated to create tables in database and Controller is created to get the data from database. Create controllers and views that implement two URLs.

Following URLs are created:

localhost:3000/user/index - displays a list of all users in the database.

localhost:3000/user/photo/id – return a web page displaying all of the photos belonging to that user.

https://github.com/apurvasraj/PhotoSite/wiki/Section-1:

URL to YouTube Video (that features going over how you created your EC2 configured instance): https://www.youtube.com/watch?v=DcmaGCCc6V8

URL showing launch of EC2 instance: https://github.com/apurvasraj/PhotoSite/wiki/Launching-an-EC2-instance

Creating a Docker Image locally: https://github.com/apurvasraj/PhotoSite/files/5295326/Create.a.Docker.Image.locally.docx Youtube link for local docker creation : https://www.youtube.com/watch?v=WziUUjFGtwo&t=4s Dockerize Photosite Application: https://github.com/apurvasraj/PhotoSite/wiki/Dockerize-Photosite-Application:
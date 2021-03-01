1. Create a Dockerfile with the following:

```
FROM ruby:3.0.0
MAINTAINER fsharmilabolikoppapalakshappa@horizon.csueastbay.edu

EXPOSE 3000
COPY .  /CS651Photosite

WORKDIR /CS651Photosite
RUN bundle install

CMD rails server -e development -p 3000 -b 0.0.0.0
```
More information on setting up docker can be found [here](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/) 

2. Now build our image by doing the following command in our terminal

```
docker build -t sharmilamsr9/photosite .

```
This creates a local docker image called "sharmilamsr9/photosite"

3. Launch a container from the newly built image by doing the following in the terminal

```
docker run -p 3000:3000 -t sharmilamsr9/photosite
```
The command above will create a docker container using the "sharmilamsr9/photosite" image you created

4. Publishing the Docker Image

We push our Docker image to the registy with the following
```
docker push sharmilamsr9/photosite
```
Now this image is avaiable via the internet so we will be able to pull it on our EC2 instance.
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/DockerHub.png)
[Here](https://reflectoring.io/aws-deploy-docker-image-via-web-console/) is the tutorial that i followed to make the Dockerfile and publish it

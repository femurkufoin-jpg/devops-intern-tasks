# DAY 2 - WORKING WITH DOCKER IMAGES
## 1. Introduction to Docker Images
A Docker image is a read-only template used to create Docker containers.
It contains the application code, libraries, dependencies,
and instructions needed to run an application.
## 2. Learning Objectives
- Pull Docker images from Docker Hub.
- List available Docker images.
- Inspect Docker images.
- Build Docker images.
- Tag Docker images.
- Remove Docker images.
## 3. Practical Exercises
Practical exercises and command explanations will be
documented below.
### 4. Practical Exercise 1: Pulling a Docker Image
Command:
docker pull nginx:latest
Purpose:
Downloads the official Nginx image from Docker Hub to the local machine.
### 5. Practical Exercise 2: Listing Docker Images
Command:
docker images
Purpose:
Displays Docker images available locally.
### 6. Practical Exercise 3: Inspecting a Docker Image
Command:
docker image inspect nginx:latest
Purpose:
Displays detailed information about an image, including its configuration, architecture and exposed ports.
### 7. Practical Exercise 4: Building a Custom Docker Image
Created a folder named day2-image-lab and a Dockerfile.
Dockerfile:
FROM nginx:latest
RUN echo '<h1>My First Custom Docker Image!</h1>' > /usr/share/nginx/html/index.html
EXPOSE 80
Explanation:
- FROM selects the base image.
- RUN executes a command during image construction.
- EXPOSE documents the container port.
Build command:
docker build -t my-custom-nginx:v1 .
### 8. Practical Exercise 5: Tagging an Image
Command:
docker tag my-custom-nginx:v1 my-custom-nginx:v2
Purpose:
Creates another tag for the same image.
### 9. Practical Exercise 6: Removing an Image Tag
Command:
docker rmi my-custom-nginx:v2
Purpose:
Removes the v2 tag while retaining v1.
### 10. Practical Exercise 7: Running and Testing the Custom Image
Command:
docker run -d --name custom-nginx-test -p 8081:80 my-custom-nginx:v1
Purpose:
Starts a container using the custom image and maps host port 8081 to container port 80.
Browser test:
http://localhost:8081
Result:
Successfully displayed "My First Custom Docker Image!"
Verification command:
docker ps --filter "name=custom-nginx-test"
Result:
Container status was Up and port mapping was 8081:80.
### 11. Lessons Learned
- Docker images are templates used to create containers.
- Dockerfiles define instructions for building custom images.
- Image tags identify versions or references to images.
- Multiple tags can point to the same image ID.
- A custom image can be tested by running a container.

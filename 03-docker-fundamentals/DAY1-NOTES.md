# DAY 1 – DOCKER FUNDAMENTALS
## 1. Introduction to Docker
Docker is an open-source platform used to build, package, and run applications inside containers.
Containers allow applications to run consistently across different environments without worrying about differences in operating systems or dependencies.
### Why Docker is important in DevOps
- Makes application deployment easier.
- Provides consistency across environments.
- Reduces dependency conflicts.
- Supports scalability.
- Makes application distribution faster.
## 2. Important Docker Concepts
### Docker Image
An image is a read-only template used to create containers.
Example: nginx, ubuntu, redis.
### Docker Container
A container is a running instance of a Docker image.
### Docker Engine
The service responsible for building and running containers.
### Docker Hub
An online registry where Docker images can be stored and downloaded.
### Dockerfile
A text file containing instructions for building a Docker image.
### Docker Compose
A tool used to define and run applications involving multiple containers.
## 3. Docker Installation Verification
Commands used:
```powershell
docker --version
```
Displays the installed Docker version.
```powershell
docker info
```
Displays information about Docker Engine.
```powershell
docker ps
```
Displays currently running containers.
```powershell
docker ps -a
```
Displays all containers, including stopped containers.
## 4. Basic Docker Commands
| Command | Purpose |
|---|---|
| docker pull | Downloads an image |
| docker images | Lists available images |
| docker run | Creates and starts a container |
| docker ps | Lists running containers |
| docker ps -a | Lists all containers |
| docker stop | Stops a container |
| docker start | Starts a stopped container |
| docker restart | Restarts a container |
| docker logs | Displays container logs |
| docker rm | Removes a container |
| docker rmi | Removes an image |
| docker exec | Executes a command inside a container |
## 5. Practical Exercises
### Exercise 1: Run Hello World
```powershell
docker run hello-world
```
Purpose:
Tests whether Docker can download an image and successfully run a container.
### Exercise 2: View Containers
```powershell
docker ps -a
```
Purpose:
Displays running and stopped containers.
### Exercise 3: Stop a Container
```powershell
docker stop redis-service
```
Purpose:
Stops the Redis container.
### Exercise 4: Start a Container
```powershell
docker start redis-service
```
Purpose:
Starts the stopped Redis container.
### Exercise 5: Check Container Logs
```powershell
docker logs --tail 50 flask-app
```
Purpose:
Displays the last 50 lines of application logs to help identify errors.
## 6. Troubleshooting Experience
During practical testing, the Flask application initially returned an Internal Server Error on the health endpoint.
The application logs revealed that Flask could not connect to Redis.
Troubleshooting steps:
1. Checked the application logs.
2. Identified the Redis connection failure.
3. Started the stopped Redis container.
4. Tested Redis connectivity.
5. Verified the application health endpoint again.
Commands used:
```powershell
docker start redis-service
```
```powershell
docker exec -it redis-service redis-cli ping
```
Expected response:
```text
PONG
```
The health endpoint was subsequently verified:
```powershell
Invoke-RestMethod http://localhost:5000/health
```
Result:
```text
redis    status
-----    ------
        connected healthy
```
## 7. Testing the Visits Endpoint
Command:
```powershell
Invoke-RestMethod http://localhost:5000/visits
```
Observed results:
- First test: 10 visits
- Second test: 11 visits
- After Redis restart: 12 visits
This demonstrated that Redis was storing the visit counter persistently across the Redis container restart.
## 8. What I Learned
- Docker images and containers are different.
- Docker commands help manage container lifecycles.
- Docker logs are useful for troubleshooting.
- Containers communicate through configured networks.
- Redis can provide persistent application data.
- Health checks help verify application dependencies.
- Restarting a container does not necessarily delete its stored data.
## 9. Day 1 Conclusion
I gained practical knowledge of Docker fundamentals, container management, image usage, and troubleshooting.
I also investigated a Redis connectivity failure, restored the service, and verified that the Flask application was healthy and that visit data persisted after restarting Redis.
Day 1 documentation completed.

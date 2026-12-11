# Use the official Nginx image as the base image
FROM nginx:latest
# Add a custom web page to the Nginx server
RUN echo '<h1>My First Custom Docker Image!</h1>' > /usr/share/nginx/html/index.html
# Document that the container listens on port 80
EXPOSE 80
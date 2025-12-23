# Docker Nginx Website

A beginner-friendly Docker project demonstrating:

- Dockerized Nginx web server
- Docker Compose (YAML)
- Persistent storage using Docker Volumes
- Bind mount for live HTML editing
- Custom Nginx configuration

## Features

- Serve a static website using Nginx in a Docker container
- Live-edit HTML via bind mount
- Persistent HTML data with Docker volumes
- Professional server behavior with custom Nginx config

## Setup Instructions

## 1. Clone the repository: 
~bash
git clone https://github.com/Danial-Umer710/docker-nginx-website.git
cd docker-nginx-website

## 2. Start the Docker container: 
   docker compose up -d

## 3. Open your browser: 
http://localhost:8080

## 4. Edit index.html in VS Code then refresh browser to see changes instantly.

## 5. Stop the container: 
docker compose down

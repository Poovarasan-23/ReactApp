# ReactApp
DevOps Project Summary
React Application Deployment with Monitoring
Project Overview

This project demonstrates a complete DevOps workflow for deploying and monitoring a React application using modern tools and best practices.

The application was containerized using Docker, deployed on an AWS EC2 instance, integrated with Jenkins for CI/CD automation, and monitored using Prometheus and Node Exporter.

Tools & Technologies Used

React.js

Docker

Jenkins

AWS EC2

Prometheus

Node Exporter

Implementation Steps

Cloned the React application repository.

Created a Dockerfile to containerize the application.

Built and pushed the Docker image.

Deployed the application on an AWS EC2 instance.

Configured Jenkins pipeline for automated build and deployment.

Installed Prometheus and Node Exporter using Docker Compose.

Configured Prometheus to monitor server health.

Created an alert rule to detect when the server goes down.

Monitoring Setup

Node Exporter collects system metrics such as CPU, memory, disk usage, and uptime.

Prometheus scrapes metrics from Node Exporter.

An alert rule (up == 0) triggers when the server becomes unreachable.

Monitoring is accessible via:

Prometheus: http://65.2.187.20:9090

Node Exporter: http://65.2.187.20:9100

Outcome

Successfully deployed a production-ready React application.

Automated CI/CD pipeline using Jenkins.

Implemented real-time monitoring using Prometheus.

Configured server-down alert detection.

Achieved end-to-end DevOps implementation.

Deployed Application URL: http://65.2.187.20:80

# mavenrepo
This is a Java-based calculator built with Maven that was used throughout the Fall 2026 semester for CSCI 475: Dev-ops to practice and demonstrate automated Continuous Integration and Continuous Deployment.

This project uses:

-Java 25

-Maven 3.9.16

-JUnit

-Jenkins 2.580.2

-Docker

-Docker Hub

-Kubernetes

-Docker Desktop

-kubectl



The Jenkins pipeline automates the following stages:

Checkout GitHub: Retrieves the project from the main branch.

Check Maven and Java: Verifies the configured development tools.

Build and Test: Executes mvn clean verify.

Build Docker Image: Creates the application container image.

Push Docker Image: Authenticates with Docker Hub and pushes the image.

Deploy to Kubernetes: Applies the Kubernetes namespace, Deployment, and Service manifests.

Verify Kubernetes Deployment: Checks the rollout, Pods, and Service.


These commands can be used to verify deployment:

kubectl get deployments -n maventest

kubectl get pods -n maventest -o wide

kubectl get svc -n maventest

kubectl get endpoints -n maventest

kubectl rollout status deployment/maventest -n maventest


The Jenkins pipeline successfully completed all seven stages. The Docker image was pushed to Docker Hub, and Kubernetes successfully deployed two application replicas.

Both Pods reached Running and Ready status. The Kubernetes Service successfully routed requests to the application, which returned the expected calculator webpage.

The application was also successfully accessed through browser-based port forwarding.

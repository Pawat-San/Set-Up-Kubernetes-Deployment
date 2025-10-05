<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up Kubernetes Deployment

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eks2)

**Author:** Pawat Aphirujvasu  
**Email:** pawat.aphirujvasu@gmail.com

---

## Set Up Kubernetes Deployment

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks2_45e6c3de5)

---

## Introducing Today's Project!

In this project, I will prepare a backend app for kubunetes deployment. This is because Kubernetes deployment requires apps to be containerized and for there to be a container image. This project will get my to create that container image.

### Tools and concepts

I used Amazon EKS, Git Docker and Amazon ECR to prepare a backend app deployment with Kubernetes
This involved setting up an EKS cluster cloning code from Github, building and pushing a docker image to Amazon ECR

### Project reflection

This project took me approximately two hours including demo time
The most challenging part was runing into mutiple error.
My favourite part was seeing an image in my ECR repository.

Something new that I learnt from this experience was needing to refresh my instance Connect session so that my ec2-user could obtain the permission to run docker commands after I added user to the docker group.

---

## What I'm deploying

To set up today's project, I launched a Kubernetes cluster. Steps I took to do this included launching an EC2 instance, installing eksctl and modifying the IAM role for my install so that it has AdministratorAccess also ran a eksctl command.

### I'm deploying an app's backend

Next, I retrieved the backend that I plan to deploy. An app's backend means the logic or the 'brain' that defines how app 'work'. I retrived backend code by cloing it from a Github repository.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks2_1ebb86c71)

---

## Building a container image

Once I cloned the backend code, my next step is to build a container image of the backend. This is because Kubernetes needs a container image for a succesful app deployment  I haven't prepared a container image yet (just raw code).

When I tried to build a Docker image of the backend, I ran into a permissions error because I logged in to my EC2 instance as the ec2-user (created automatically form my EC2 instance AMI). ec2-user can't run root user level commands by default.

To solve the permissions error, I added ec2 user to the docker group to the Docker group.
The Docker group is a group in Linux ystem that grants a user the permission to run Docker command (like docker build).

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks2_45e6c3de5)

---

## Container Registry

I'm using Amazon ECR in this project to store my container image. ECR is a good choice for the job because it is an AWS service and intergrates well with other AWS services like EKS. This makes depolying the app even/faster for me.

Container registries like Amazon ECR are great for Kubernetes deployment because I get to store tagged images sources of truth. Users/other services can pull my latest cotainer image without any manual downloading required.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks2_l2m3n4o5)

---

## EXTRA: Backend Explained

After reviewing the backend code, I've learned that the application has a dual function: it consumes data from an external API and, via the app.py file, it exposes our own API endpoint for external clients to access our services.

### Unpacking three key backend files

The requirements.txt file lists all the dependenices and libraries that every container needs to install when the container is created.

The Dockerfile contains instructions for Docker on how to build a container image for your backend application. Key instructions include the COPY command, which moves the requirements.txt file into the image to define the dependencies, and the CMD (or ENTRYPOINT) instruction, which specifies the command that will automatically run when the container starts.

The app.py file contains three main part install dependencies, formatting the data in to JSON data, passing the formatted data back to the user/requester

---

---

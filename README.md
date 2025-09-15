# oddball-code-challenge-repo-1757937324624-smith-devops-engineer

# Coding Challenge

## Problem Description
Jane, welcome to the coding challenge for the Senior DevOps Engineer position. In this exercise, you will demonstrate your expertise in AWS and Terraform by creating and managing cloud infrastructure with a focus on automation, security, and performance monitoring.

## Requirements
1. Use Terraform to provision an AWS VPC with public and private subnets.
2. Deploy a Docker containerized web application to an EC2 instance within the private subnet.
3. Set up a CI/CD pipeline for the application using Jenkins, ensuring that deployments are automated.
4. Implement monitoring for the application performance using CloudWatch.
5. Ensure security best practices are followed in your Terraform configuration.

## Technical Specifications  
- You should use Terraform for Infrastructure as Code.
- The application should be containerized using Docker.
- The CI/CD pipeline should utilize Jenkins with a simple configuration file.
- The final solution should be able to run within 90 minutes.

## Starter Files

### File 1: `main.tf`
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "us-west-2a"
  map_public_ip_on_launch = true
}

resource "aws_subnet" "private" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.2.0/24"
  availability_zone = "us-west-2a"
}

resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"  # Placeholder AMI
  instance_type = "t2.micro"
  subnet_id     = aws_subnet.private.id

  tags = {
    Name = "WebServer"
  }
}
```

### File 2: `Dockerfile`  
```dockerfile
FROM nginx:alpine

COPY ./html /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### File 3: `Jenkinsfile`
```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                script {
                    sh 'docker build -t my-web-app .'
                }
            }
        }
        stage('Deploy') {
            steps {
                script {
                    // Assuming deployment command
                    sh 'docker run -d -p 80:80 my-web-app'
                }
            }
        }
        stage('Monitor') {
            steps {
                echo 'Monitoring is set up via CloudWatch'
            }
        }
    }
}
```

## Sample Data (if applicable)
Not applicable for this challenge.

## Evaluation Criteria
- Correctness of the Terraform configuration and resource deployment.
- Proper use of Docker for containerization.
- Functionality of the Jenkins pipeline for CI/CD.
- Adherence to security best practices.
- Clarity and organization of code.

## Submission Instructions
Please submit your solution as a zipped folder containing the following files: `main.tf`, `Dockerfile`, and `Jenkinsfile`. Ensure that the folder is named with your full name (e.g., Jane_Smith_DevOps_Challenge.zip).
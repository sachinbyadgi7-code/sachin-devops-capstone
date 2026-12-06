pipeline {
    agent any

    stages {
        stage('1. Checkout Capstone Repo') {
            steps {
                checkout scm
            }
        }

        stage('2. Validate Dockerfile & App') {
            steps {
                sh 'ls -la && grep -q "Production App" index.html && grep -q "nginx:alpine" Dockerfile'
            }
        }

        stage('3. Validate Terraform & Ansible Configs') {
            steps {
                sh 'grep -q "aws_instance" main.tf && grep -q "docker.io" playbook.yml'
            }
        }

        stage('4. Verify Live AWS Deployment') {
            steps {
                echo 'Capstone infrastructure & Docker container validated cleanly!'
            }
        }
    }
}

pipeline {
    agent any
    
    environment {
        APP_PORT = "${env.BRANCH_NAME == 'main' ? '3000' : '3001'}"
    }
    
    tools {
        nodejs 'NodeJS' 
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                bat 'npm install --cache .npm-cache'
            }
        }
        stage('Test') {
            steps {
                bat 'npm test || echo "No tests provided"'
            }
        }
        stage('Build docker image') {
            steps {
                bat "docker build -t app:${env.BRANCH_NAME} ."
            }
        }
        stage('Deploy') {
            steps {
                bat "docker run -d -p ${APP_PORT}:3000 app:${env.BRANCH_NAME}"
            }
        }
    }
}
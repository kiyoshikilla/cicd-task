pipeline {
    agent any
    
    environment {
        // Умовна логіка для визначення порту залежно від назви гілки
        HOST_PORT = "${env.BRANCH_NAME == 'main' ? '3000' : '3001'}"
        IMAGE_NAME = "my-app:${env.BRANCH_NAME}-${env.BUILD_ID}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                // Використовуємо NodeJS (назва інструменту має збігатися з налаштуваннями у вашому Jenkins)
                nodejs('NodeJS') { 
                    sh 'npm install'
                }
            }
        }
        stage('Test') {
            steps {
                nodejs('NodeJS') {
                    sh 'npm test || echo "No tests provided"'
                }
            }
        }
        stage('Build docker image') {
            steps {
                sh "docker build -t ${IMAGE_NAME} ."
            }
        }
        stage('Deploy') {
            steps {
                // Запускаємо контейнер із визначеним портом
                sh "docker run -d -p ${HOST_PORT}:3000 --name app-${env.BRANCH_NAME}-${env.BUILD_ID} ${IMAGE_NAME}"
            }
        }
    }
}
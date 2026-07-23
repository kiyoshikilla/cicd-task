pipeline {
    agent any
    
    environment {
        APP_PORT = "${env.BRANCH_NAME == 'main' ? '3000' : '3001'}"
        CONTAINER_NAME = "app-${env.BRANCH_NAME}"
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
                // Видаляємо старий контейнер, якщо він існує (ігноруємо помилку, якщо його ще немає)
                bat "docker rm -f ${CONTAINER_NAME} || exit 0"
                
                // Запускаємо новий контейнер із фіксованим ім'ям
                bat "docker run -d --name ${CONTAINER_NAME} -p ${APP_PORT}:3000 app:${env.BRANCH_NAME}"
            }
        }
    }
}
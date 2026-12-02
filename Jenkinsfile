
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'sindhuuu12/ex5'

        DOCKER_CMD = 'C:\\Users\\Lenovo\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Sindhurani-C/ex5.git'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building the application...'
                bat 'dir'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"%DOCKER_CMD%" build -t %DOCKER_IMAGE%:latest .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub_credentialss',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '"%DOCKER_CMD%" login -u %DOCKER_USER% -p %DOCKER_PASS%'
                    bat '"%DOCKER_CMD%" push %DOCKER_IMAGE%:latest'
                    bat '"%DOCKER_CMD%" logout'
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}

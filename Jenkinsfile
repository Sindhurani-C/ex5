pipeline {
agent any
environment {
DOCKER_IMAGE = 'sindhuuu12/ex5'
DOCKER_CREDENTIALS = 'dockerhub_credentialss'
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
bat '"C:\\Users\\Lenovo\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t sindhuuu12/ex5:latest .'
  bat '"C:\\Users\\Lenovo\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push sindhuuu12/ex5:latest'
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
bat 'docker login -u %DOCKER_USER% -p %DOCKER_PASS%'
bat 'docker push %DOCKER_IMAGE%:latest'
bat 'docker logout'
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

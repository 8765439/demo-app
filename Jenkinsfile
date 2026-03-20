pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build Docker Image') {
      steps {
        sh 'docker build -t devops-demo:latest .'
      }
    }
    stage('Deploy Container') {
      steps {
        sh 'docker stop devops-app 2>/dev/null || true'
        sh 'docker rm devops-app 2>/dev/null || true'
        sh 'docker run -d -p 9090:80 --name devops-app devops-demo:latest'
        sh 'echo Deploy complete — app at port 9090'
      }
    }
  }
  post {
    success { echo 'Pipeline SUCCESS' }
    failure { echo 'Pipeline FAILED — check console output' }
  }
}

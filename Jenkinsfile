pipeline {
  agent any
  environment {
    DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials') // username/password
  }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Build Docker image') {
      steps {
        sh 'docker build -t $DOCKERHUB_CREDENTIALS_USR/demo-app:latest .'
      }
    }
    stage('Push to DockerHub') {
      steps {
        sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
        sh 'docker push $DOCKERHUB_CREDENTIALS_USR/demo-app:latest'
      }
    }
    stage('Helm deploy to Minikube') {
      steps {
        // Assumes Jenkins agent has kubectl and helm configured and kubeconfig accessible
        sh 'helm upgrade --install demo-app ./helm/demo-app -f ./helm/demo-app/values.yaml --wait'
      }
    }
  }
  post {
    always {
      sh 'kubectl get pods --namespace default || true'
    }
  }
}

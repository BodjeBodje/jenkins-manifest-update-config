
pipeline {
    agent any
    environment {
        IMAGE_NAME = "amadou11/jenkins-demo"
    }

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }
        stage('Cleaning Workspace') {
            steps {
                cleanWs()
            }
        }
    }
}

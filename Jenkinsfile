
pipeline {
    agent any
    // environment {
    //     IMAGE_NAME = "amadou11/jenkins-demo"
    // }

    stages {
        stage('Build') {
            steps {
                sh 'echo ${IMAGE_TAG}'
                // sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }
        stage('Cleaning Workspace') {
            steps {
                cleanWs()
            }
        }
    }
}

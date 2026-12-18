
pipeline {
    agent any
    // environment {
    //     IMAGE_NAME = "amadou11/jenkins-demo"
    // }

    stages {
        stage('Build') {
            steps {
                // sh 'echo ${IMAGE_TAG}'
                sh 'cat deployment.yml'
                sh "sed -i 's/jenkins-demo.*/jenkins-demo:$IMAGE_TAG/g' deployment.yml"
                sh 'cat deployment.yml'
            }
        }
        stage('Cleaning Workspace') {
            steps {
                cleanWs()
            }
        }
    }
}

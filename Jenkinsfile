
pipeline {
    agent any
    // environment {
    //     IMAGE_NAME = "amadou11/jenkins-demo"
    // }

    stages {
        stage('Update image build') {
            steps {
                // sh 'echo ${IMAGE_TAG}'
                sh 'cat deployment.yml'
                sh "sed -i 's/jenkins-demo.*/jenkins-demo:$IMAGE_TAG/g' deployment.yml"
                sh 'cat deployment.yml'
            }
        }
        stage('Update image build') {
            steps {
                sh 'git config --global user.email bouriahdiallo93@gmail.com'
                sh 'git config --global user.name BodjeBodje'
                
                sh 'git add deployment.yml'
                sh 'git commit -m "update image tag ${IMAGE_TAG}'"
            }
        }
        stage('Cleaning Workspace') {
            steps {
                cleanWs()
            }
        }
    }
}

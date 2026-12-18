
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
        stage('Login & Add & Commit & Push ') {
            steps {
                sh 'git config --global user.email bouriahdiallo93@gmail.com'
                sh 'git config --global user.name "BodjeBodje"'
                
                sh 'git add deployment.yml'
                sh "git commit -m 'update image tag $IMAGE_TAG'"
                withCredentials([usernamePassword(credentialsId: 'github', passwordVariable: 'pwd', usernameVariable: 'uname')]) {
                    sh 'git push https://$uname:$pwd@github.com/BodjeBodje/jenkins-manifest-update-config.git HEAD:main'
                }
            }
        }
        stage('Cleaning Workspace') {
            steps {
                cleanWs()
            }
        }
    }
}

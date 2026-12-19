pipeline {
    agent any
    // environment {
    //     IMAGE_TAG = "$BUILD_NUMBER"
    // }
    parameters {
        string(name: 'IMAGE_TAG', defaultValue: '', description: 'Docker image tag')
    }

    stages {
        stage('Update image build') {
            steps {
                sh 'echo ${IMAGE_TAG}'
                sh 'cat deployment.yml'
                sh "sed -i 's/jenkins-demo.*/jenkins-demo:${IMAGE_TAG}/g' deployment.yml"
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
                    sh '''
                        set +x
        
                        export GIT_ASKPASS=$(mktemp)
                        trap 'rm -f "$GIT_ASKPASS"' EXIT
        
                        cat > "$GIT_ASKPASS" <<'EOF'

    #!/bin/sh
    case "$1" in
        *Username*) printf '%s\\n' "$uname" ;;
        *Password*) printf '%s\\n' "$pwd" ;;
    esac
    EOF
                    chmod +x "$GIT_ASKPASS"
                    export GIT_TERMINAL_PROMPT=0

                    // sh 'git push https://$uname:$pwd@github.com/BodjeBodje/jenkins-manifest-update-config.git HEAD:main'
                   git push https://$uname:$pwd@github.com/BodjeBodje/jenkins-manifest-update-config.git HEAD:main '''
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



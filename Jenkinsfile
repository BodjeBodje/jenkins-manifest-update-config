// pipeline {
//     agent any
//     // environment {
//     //     IMAGE_TAG = "$BUILD_NUMBER"
//     // }
//     parameters {
//         string(name: 'IMAGE_TAG', defaultValue: '', description: 'Docker image tag')
//     }

//     stages {
//         stage('Update image build') {
//             steps {
//                 sh 'echo ${IMAGE_TAG}'
//                 sh 'cat deployment.yml'
//                 sh "sed -i 's/jenkins-demo.*/jenkins-demo:${IMAGE_TAG}/g' deployment.yml"
//                 sh 'cat deployment.yml'
//             }
//         }
//         stage('Login & Add & Commit & Push ') {
//             steps {
//                 sh 'git config --global user.email bouriahdiallo93@gmail.com'
//                 sh 'git config --global user.name "BodjeBodje"'
                
//                 sh 'git add deployment.yml'
//                 sh "git commit -m 'update image tag $IMAGE_TAG'"
//                 withCredentials([usernamePassword(credentialsId: 'github', passwordVariable: 'pwd', usernameVariable: 'uname')]) {
//                     sh '''
//                         set +x
        
//                         export GIT_ASKPASS=$(mktemp)
//                         trap 'rm -f "$GIT_ASKPASS"' EXIT
        
//                         cat > "$GIT_ASKPASS" <<'EOF'

//     #!/bin/sh
//     case "$1" in
//         *Username*) printf '%s\\n' "$uname" ;;
//         *Password*) printf '%s\\n' "$pwd" ;;
//     esac
//     EOF
//                     chmod +x "$GIT_ASKPASS"
//                     export GIT_TERMINAL_PROMPT=0

//                     // sh 'git push https://$uname:$pwd@github.com/BodjeBodje/jenkins-manifest-update-config.git HEAD:main'
//                    git push https://$uname:$pwd@github.com/BodjeBodje/jenkins-manifest-update-config.git HEAD:main '''
//                 }
//             }
//         }
//         stage('Cleaning Workspace') {
//             steps {
//                 cleanWs()
//             }
//         }
//     }
// }



pipeline {
    agent any

    parameters {
        string(name: 'IMAGE_TAG', defaultValue: '', description: 'Docker image tag')
    }

    stages {

        stage('Update image build') {
            steps {
                sh '''
                    set -e

                    echo "IMAGE_TAG received: ${IMAGE_TAG}"

                    if [ -z "$IMAGE_TAG" ]; then
                        echo "ERROR: IMAGE_TAG is empty!"
                        exit 1
                    fi

                    echo "Before update:"
                    cat deployment.yml
                    echo "Current directory:"
                    pwd
        
                    echo "Git status before commit:"
                    git status
        
                    echo "Checking modified deployment:"
                    grep "image:" deployment.yml

                    sed -i "s|image: amadou11/jenkins-demo:.*|image: amadou11/jenkins-demo:$IMAGE_TAG|" deployment.yml

                    echo "After update:"
                    cat deployment.yml
                    echo "Git status after add:"
                    git status
                '''
            }
        }

        stage('Login & Add & Commit & Push') {
            steps {
                sh '''
                    git config user.email "bouriahdiallo93@gmail.com"
                    git config user.name "BodjeBodje"
                    
                    git add deployment.yml
                    git diff --cached
                    git commit -m "Update image tag ${IMAGE_TAG}"
                '''

                withCredentials([
                    usernamePassword(
                        credentialsId: 'github',
                        usernameVariable: 'uname',
                        passwordVariable: 'pwd'
                    )
                ]) {
                    sh '''
                        set +x
                        set -e

                        export GIT_ASKPASS="$(mktemp)"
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

                        echo "Remote repository:"
                        git remote -v
                        
                        echo "Local commit:"
                        git log -1 --oneline
                        echo "git push"
                        git push https://$uname:$pwd@github.com/$uname/jenkins-manifest-update-config.git HEAD:main
                    '''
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


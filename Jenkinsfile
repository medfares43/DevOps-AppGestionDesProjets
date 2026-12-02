pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Récupération du projet') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-creds',
                    url: 'https://github.com/medfares43/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('Génération du livrable') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage("Création de l'image Docker") {
            steps {
                dir('backend') {
                    sh 'docker build -t studentmang-app .'
                }
            }
        }

        stage("Push de l'image sur Docker Hub") {
            steps {
                dir('backend') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'dockerhub-creds',
                            usernameVariable: 'DOCKERHUB_USERNAME',
                            passwordVariable: 'DOCKERHUB_PASSWORD'
                        )
                    ]) {
                        sh '''
                            printf '%s\n' "$DOCKERHUB_PASSWORD" | docker login -u "$DOCKERHUB_USERNAME" --password-stdin
                            docker tag studentmang-app "$DOCKERHUB_USERNAME/studentmang-app:${BUILD_NUMBER}"
                            docker tag studentmang-app "$DOCKERHUB_USERNAME/studentmang-app:latest"
                            docker push "$DOCKERHUB_USERNAME/studentmang-app:${BUILD_NUMBER}"
                            docker push "$DOCKERHUB_USERNAME/studentmang-app:latest"
                            docker logout
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
        }
    }
}

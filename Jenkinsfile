pipeline {
    agent any

    environment {
        SONAR_PROJECT_KEY  = 'project'
        SONAR_PROJECT_NAME = 'project'
        SONAR_HOST_URL     = 'http://192.168.33.10:9000'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
<<<<<<< HEAD
=======

>>>>>>> cb905df (Combine SonarQube analysis and Docker Compose pipeline)
        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
<<<<<<< HEAD
                        sh '''
                            mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                              -Dsonar.projectKey=project \
                              -Dsonar.projectName='project' \
                              -Dsonar.host.url=$SONAR_HOST_URL \
                              -Dsonar.token=$SONAR_AUTH_TOKEN
                        '''
=======
                        withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
                            sh '''
                                chmod +x ./mvnw
                                ./mvnw clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                                    -Dsonar.projectKey="${SONAR_PROJECT_KEY}" \
                                    -Dsonar.projectName="${SONAR_PROJECT_NAME}" \
                                    -Dsonar.host.url="${SONAR_HOST_URL}" \
                                    -Dsonar.token="${SONAR_TOKEN}"
                            '''
                        }
>>>>>>> cb905df (Combine SonarQube analysis and Docker Compose pipeline)
                    }
                }
            }
        }
<<<<<<< HEAD
=======

>>>>>>> cb905df (Combine SonarQube analysis and Docker Compose pipeline)
        stage('Build images') {
            steps {
                sh 'docker compose build'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker compose push
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose down || true'
                sh 'docker compose up -d'
            }
        }

        stage('Verify') {
            steps {
                sh 'docker compose ps'
                sh 'for i in $(seq 1 30); do curl -sf http://localhost:8090/projet/all && exit 0; sleep 10; done; exit 1'
            }
        }
    }

    post {
        failure {
            sh 'docker compose logs --tail=50'
        }
    }
}

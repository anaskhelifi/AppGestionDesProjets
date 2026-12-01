pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { sh 'docker compose build' }
        }
        stage('Deploy') {
            steps {
                sh 'docker compose down || true'
                sh 'docker compose up -d'
            }
        }
        stage('Verify') {
            steps {
                sh 'sleep 40'
                sh 'docker compose ps'
                sh 'curl -f http://localhost:8090/projet/all'
            }
        }
    }
    post {
        failure { sh 'docker compose logs --tail=50' }
    }
}

pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checked out from GitHub'
            }
        }

        stage('Docker Version') {
            steps {
                sh 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkinsfile-demo . || echo "No Dockerfile present"'
            }
        }
    }
}

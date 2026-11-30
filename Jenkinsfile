pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Sharath-13/lab59.git'
            }
        }

        stage('Pull Docker Image') {
            steps {
                bat 'docker pull httpd:latest'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker rm -f lab59-container || exit 0'
                bat 'docker run -d -p 8081:80 --name lab59-container httpd:latest'
            }
        }

        stage('Verify') {
            steps {
                bat 'docker ps'
                echo 'Apache container started successfully!'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}

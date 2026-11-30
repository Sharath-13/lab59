```groovy
pipeline {
    agent any

    stages {
        stage('Pull Docker Image') {
            steps {
                bat '"C:\\Users\\ASUS\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" pull httpd:latest'
            }
        }

        stage('Run Container') {
            steps {
                bat '"C:\\Users\\ASUS\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" rm -f lab59-container'
                bat '"C:\\Users\\ASUS\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" run -d -p 8081:80 --name lab59-container httpd:latest'
            }
        }

        stage('Verify') {
            steps {
                bat '"C:\\Users\\ASUS\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" ps'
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
```

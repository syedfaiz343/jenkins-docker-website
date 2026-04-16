pipeline {
    agent any

    stages {
        stage('Clone Repo') {
            steps {
                git branch: 'main', url: 'https://github.com/YOUR-USERNAME/jenkins-docker-nginx-website.git'
            }
        }

        stage('Verify Files') {
            steps {
                sh 'ls -la'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t faiz-nginx-site .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop faiz-container || true'
                sh 'docker rm faiz-container || true'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 8081:80 --name faiz-container faiz-nginx-site'
            }
        }
    }
}

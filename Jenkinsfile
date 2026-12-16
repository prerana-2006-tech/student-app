
pipeline {

    agent any

    environment {
        IMAGE_NAME = "YOUR_DOCKERHUB_USERNAME/student-app"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code is available from GitHub'
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:latest .'
            }
        }

        stage('DockerHub Push') {
            steps {
                script {
                    docker.withRegistry(
                        'https://index.docker.io/v1/',
                        'dockerhub-creds'
                    ) {
                        docker.image(
                            "${IMAGE_NAME}:latest"
                        ).push()
                    }
                }
            }
        }
    }
}

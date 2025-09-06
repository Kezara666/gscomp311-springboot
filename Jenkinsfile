pipeline {
    agent any  // Windows agent with Docker Desktop

    environment {
        COMPOSE_FILE = 'docker-compose.yml'
        IMAGE_NAME = 'kezara666/gscomp311:latest'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Fetching repository from GitHub (gcomp311 branch)...'
                git branch: 'gcomp311', url: 'https://github.com/Kezara666/NCC_2025.git'
                // Add credentialsId: 'github-creds' if repo is private
            }
        }

        stage('Prepare') {
            steps {
                // Login to DockerHub
                withCredentials([usernamePassword(credentialsId: 'docker', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat """
                    echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin
                    """
                }
                // Clean existing containers and images
                bat """
                    docker stop backend || exit 0
                    docker rm backend || exit 0
                    docker stop frontend || exit 0
                    docker rm frontend || exit 0
                    docker image rm %IMAGE_NAME% || exit 0
                """
            }
        }

        stage('Build & Push') {
            steps {
                // Verify workspace contents for debugging
                bat """
                    dir
                    dir backend2
                """
                // Build the backend service
                bat """
                    docker-compose -f %COMPOSE_FILE% build backend
                """
                // Verify the image exists
                bat """
                    docker images
                """
                // Push to Docker Hub
                bat """
                    docker push %IMAGE_NAME%
                """
            }
        }
    }

    post {
        always {
            bat 'docker logout'
        }
        success {
            echo 'Pipeline succeeded! Image pushed to Docker Hub.'
        }
        failure {
            echo 'Pipeline failed. Check logs for details.'
        }
    }
}
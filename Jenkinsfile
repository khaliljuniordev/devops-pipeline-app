pipeline {
    agent any
    
    environment {
        DOCKER_IMAGE = 'devops-pipeline-app'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-credentials',
                    url: 'https://github.com/khaliljuniordev/devops-pipeline-app.git'
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }
        
        stage('Run Tests') {
            steps {
                sh 'npm test'
            }
        }
        
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${DOCKER_IMAGE}:${BUILD_NUMBER}")
                }
            }
        }
        
        stage('Run Container Test') {
            steps {
                script {
                    def containerName = "test-app-${BUILD_NUMBER}"
                    sh """
                        docker rm -f ${containerName} || true
                        docker run -d -p 3000:3000 --name ${containerName} ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        sleep 3
                        curl -f http://localhost:3000 || exit 1
                        docker rm -f ${containerName} || true
                    """
                }
            }
        }
        
        stage('Deploy to Kubernetes') {
            steps {
                echo 'Kubernetes deployment will be added in next step'
                sh 'docker tag ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:latest'
            }
        }
    }
    
    post {
        success {
            echo '🎉 Pipeline completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed!'
        }
    }
}

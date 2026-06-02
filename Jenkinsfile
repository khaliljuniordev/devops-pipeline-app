pipeline {
    agent any
    
    environment {
        DOCKER_IMAGE = 'devops-pipeline-app'
        REGISTRY_CREDENTIALS = credentials('docker-hub-credentials')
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
                    sh '''
                        docker stop test-app || true
                        docker rm test-app || true
                        docker run -d -p 3000:3000 --name test-app ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        sleep 3
                        curl -f http://localhost:3000 || exit 1
                        docker stop test-app
                        docker rm test-app
                    '''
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

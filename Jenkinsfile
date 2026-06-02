pipeline {
    agent any
    
    environment {
        DOCKER_IMAGE = 'devops-pipeline-app'
        TEST_PORT = '8081'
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
                    sh "docker tag ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:latest"
                }
            }
        }
        
        stage('Run Container Test') {
            steps {
                script {
                    def containerName = "test-app-${BUILD_NUMBER}"
                    sh """
                        docker rm -f ${containerName} || true
                        docker run -d -p ${TEST_PORT}:3000 --name ${containerName} ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        sleep 3
                        curl -f http://localhost:${TEST_PORT} || exit 1
                        docker rm -f ${containerName} || true
                    """
                }
            }
        }
        
        stage('Deploy to Kubernetes') {
            steps {
                script {
                    sh '''
                        # Mettre à jour l'image dans le déploiement
                        kubectl set image deployment/devops-pipeline-app app=${DOCKER_IMAGE}:${BUILD_NUMBER} --record || echo "Deployment not found, creating..."
                        
                        # Appliquer le déploiement s'il n'existe pas
                        kubectl apply -f deployment.yaml || true
                        
                        # Vérifier le statut
                        kubectl rollout status deployment/devops-pipeline-app || true
                        
                        # Afficher les pods
                        kubectl get pods
                        
                        # Afficher le service
                        kubectl get svc devops-pipeline-app-service
                    '''
                }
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

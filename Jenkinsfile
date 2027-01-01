pipeline {
    agent any
    
    tools {
        nodejs 'NodeJs'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/ktsivhasudhan-crypto/gitopsjenkins.git',
                    credentialsId: 'github-pat-creds',
                    branch: 'main'
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }
        
        stage('Docker Build') {
            steps {
                sh 'docker build -t ktsivhasudhan-crypto/gitopsjenkins:latest .'
            }
        }
        
        stage('Trivy Scan') {
            steps {
                sh '''
                    trivy image --severity HIGH,CRITICAL \
                    --no-progress --format table \
                    -o trivy-scan-report.txt \
                    ktsivhasudhan-crypto/gitopsjenkin:latest
                '''
            }
        }
        
        stage('Push to Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'docker-hub-credentials') {
                        docker.image('ktsivhasudhan-crypto/gitopsjenkin:latest').push()
                    }
                }
            }
        }
        
        stage('Sync with ArgoCD') {
            steps {
                sh '''
                    argocd login 192.168.1.110:30949 \
                    --username admin \
                    --password $(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d) \
                    --insecure
                    
                    argocd app sync argocdjenkins
                '''
            }
        }
    }
    
    post {
        always {
            archiveArtifacts artifacts: 'trivy-scan-report.txt', allowEmptyArchive: true
        }
        failure {
            echo 'Pipeline failed! Check the logs above.'
        }
    }
}

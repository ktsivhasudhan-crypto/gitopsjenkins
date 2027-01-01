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
                sh '''
				echo 'installing node dependencies...'
				'''
                sh 'npm install'
            }
        }
        
        stage('Docker Build') {
            steps {
                sh 'docker build -t ktsivhasudhan-crypto/gitopsjenkins:latest .'
            }
        }
	}
}

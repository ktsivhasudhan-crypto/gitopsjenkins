pipeline {
    agent any
    
    tools {
        nodejs 'NodeJs'
		git 'Default'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/ktsivhasudhan-crypto/gitopsjenkins.git',
                    credentialsId: 'github-pat-creds',
                    branch: 'main'
            }
        }
    stage('Git CLI Commands') {
        steps {
               // Uses the Git binary defined in the tools block
                sh 'git status'
            }
        }        

	}
}

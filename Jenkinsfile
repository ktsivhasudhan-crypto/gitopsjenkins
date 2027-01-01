pipeline {
    agent any
	
	 environment {
		REPO_URL = 'https://github.com/ktsivhasudhan-crypto/gitopsjenkins.git'
		REPO_BRANCH = 'main'
		REPO_CRED = 'github-pat-creds'
		IMAGE_NAME = 'ktsivhasudhan-crypto/argojenkins'
        IMAGE_TAG  = 'latest'
    }
    
   // tools {
 //       nodejs 'NodeJs'
        // dockerTool 'Docker'
  //  }
    
    stages {
        stage('Checkout') {
            steps {
                git url: "${REPO_URL}", credentialsId: "${REPO_CRED}", branch: "${REPO_BRANCH}"
            }
        }
        
  //      stage('Install Dependencies') {
    //        steps {
      //          sh 'npm install'
        //    }
        // }
        
        stage('Docker Build') {
            steps {
                bat 'docker build -t ktsivhasudhan-crypto/argojenkins:latest .'
            }
        }
    }
}    
 

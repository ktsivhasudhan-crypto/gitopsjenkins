pipeline {
    agent any
	
	 environment {
		REPO_URL = "https://github.com/ktsivhasudhan-crypto/gitopsjenkins.git"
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
                git url: 'https://github.com/bom254/Jenkins-ArgoCD-GitOps.git',
					credentialsId: github-pat-creds,
                    branch: 'main'
            }
        }
        
  //      stage('Install Dependencies') {
    //        steps {
      //          sh 'npm install'
        //    }
        // }
        
        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }
    }
}    
 

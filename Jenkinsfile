pipeline{
    agent any
    tools {
        maven 'Maven-3.9.9'
    }
    stages{
        stage('Git Checkout'){
        steps{
            git branch: 'main', credentialsId: 'GIT_CREDENTIAL', url: 'https://github.com/skillupwithdinesh/java-sample-repo.git'
        }
        }
        
        stage('Maven Build'){
            steps{
                sh "mvn clean install"
            }
        }
        
    }
}

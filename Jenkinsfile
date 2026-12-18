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

        stage('Upload to S3') {
            steps {
                s3Upload(
                    profileName: 'aws-s3-publish',
                    dontWaitForConcurrentBuildCompletion: false,
                    dontSetBuildResultOnFailure: false,
                    consoleLogLevel: 'INFO',
                    pluginFailureResultConstraint: 'FAILURE',
                    userMetadata: [],
                    entries: [
                        [
                            bucket: 'cdac-java-app/builds/${BUILD_NUMBER}',
                            sourceFile: 'target/*.jar',
                            excludedFile: '',
                            selectedRegion: 'us-east-1',
                            storageClass: 'STANDARD',
                            noUploadOnFailure: true,
                            uploadFromSlave: true,
                            managedArtifacts: false,
                            useServerSideEncryption: false,
                            flatten: true,
                            gzipFiles: false,
                            keepForever: false,
                            showDirectlyInBrowser: false
                        ]
                    ]
                )
            }
        }
        
    }
}

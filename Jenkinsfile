pipeline{
    agent any 
        environment {
        IMAGE_NAME = "nodejsApp"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }
    stages{
        stage("Checkout"){
            steps{
                git "https://github.com/kaiser-ali03/nodejs-dummy-app.git"
            }
        }
        stage("Docker build"){
                     when {
               branch 'master'
           }

            steps{
                sh '''
                docker build -t $IMAGE_NAME:$IMAGE_TAG .

                '''
            }
        }
        stage("verify image"){
            steps{
                sh "docker images"
            }
        }
    }
}

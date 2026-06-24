pipeline {
    agent any

    environment {
        IMAGE_NAME = "nodejsapp"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/kaiser-ali03/nodejs-dummy-app.git'
            }
        }

        stage('Docker Build') {
            when {
                branch 'master'
            }

            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                '''
            }
        }

        stage('Verify Image') {
            steps {
                sh 'docker images'
            }
        }
    }
}

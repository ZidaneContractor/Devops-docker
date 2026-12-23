pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Verify Compilation') {
            steps {
                echo "Verifying compilation of app.py"
                bat 'C:/Users/STUDENT/AppData/Local/Programs/Python/Python313/python.exe -m py_compile app.py'
            }
        }

        stage('3. Build & Tag Image') {
            steps {
                echo "Building docker image and tagging"
                bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo "Build and push Success"
        }
        failure{
            echo "failure while running pipeline"
        }
    }
}

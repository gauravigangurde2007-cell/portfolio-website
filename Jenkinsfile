pipeline {
    agent any
    environment {
        APP_NAME = 'portfolio-website'
        DEPLOY_DIR = "${WORKSPACE}\\staging_scm"
    }
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Jenkinsfile and portfolio from GitHub SCM...'
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo "Building ${APP_NAME}..."
                bat 'dir'
            }
        }
        stage('Test') {
            steps {
                echo 'Running automated integrity check on index.html...'
                bat 'if not exist index.html (echo [ERROR] index.html missing! && exit /b 1) else (echo [PASS] index.html verified.)'
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying ${APP_NAME} to local staging folder..."
                bat 'if not exist "%DEPLOY_DIR%" mkdir "%DEPLOY_DIR%"'
                bat 'copy /Y index.html "%DEPLOY_DIR%\\index.html"'
                echo 'Deployment completed successfully!'
            }
        }
    }
    post {
        success {
            echo 'SCM PIPELINE SUCCEEDED! (GREEN)'
        }
        failure {
            echo 'SCM PIPELINE FAILED! (RED)'
        }
    }
}

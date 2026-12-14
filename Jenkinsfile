pipeline {
    agent any

    environment {
        IMAGE_NAME = 'iganze/diane-bmi-calculator'
        IMAGE_TAG = 'v1'
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/keshah2021-sudo/Diane_2026_Exam.git'
            }
        }

        stage('Check Node.js') {
            steps {
                sh 'docker run --rm node:22-alpine node --version'
                sh 'docker run --rm node:22-alpine npm --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE:/app" \
                    -w /app \
                    node:22-alpine npm ci
                '''
            }
        }

        stage('Automated Testing') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE:/app" \
                    -w /app \
                    node:22-alpine npm test
                '''
            }
        }

        stage('Security Audit') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE:/app" \
                    -w /app \
                    node:22-alpine npm audit --omit=dev
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }
    }

    post {
        success {
            echo 'BMI Calculator pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}

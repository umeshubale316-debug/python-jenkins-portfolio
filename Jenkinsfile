pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                git 'YOUR_GITHUB_REPOSITORY_URL'
            }
        }

        stage('Verify Files') {
            steps {
                sh 'ls -la'
            }
        }

        stage('Build') {
            steps {
                echo 'Static HTML Portfolio Website - No Build Required'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                sudo cp index.html /var/www/html/index.html
                '''
            }
        }

    }

    post {
        success {
            echo 'Website Deployed Successfully!'
        }

        failure {
            echo 'Deployment Failed!'
        }
    }
}
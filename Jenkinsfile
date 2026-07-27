pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checkout Started'
                sh 'pwd'
                sh 'ls -lrt'
            }
        }

        stage('Build') {
            steps {
                echo 'Installing Dependencies'
                sh 'pip3 install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'
                sh 'python3 --version'
                sh 'pip3 --version'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Portfolio Website'
                sh 'nohup python3 app.py &'
            }
        }
    }

    post {
        success {
            echo 'Portfolio Website Deployed Successfully'
        }

        failure {
            echo 'Pipeline Failed'
        }
    }
}
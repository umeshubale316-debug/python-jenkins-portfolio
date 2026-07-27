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
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    python3 -m pip install --upgrade pip
                    python3 -m pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'
                sh '''
                    . venv/bin/activate
                    python3 --version
                    python3 -m pip --version
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Portfolio Website'
                sh '''
                    . venv/bin/activate
                    nohup python3 app.py > app.log 2>&1 &
                '''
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
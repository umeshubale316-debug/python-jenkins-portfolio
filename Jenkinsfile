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
                    python3 -m pip show flask
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Portfolio Website'
                sh '''
                    . venv/bin/activate

                    echo "Starting Flask Application"

                    nohup python3 app.py > app.log 2>&1 &

                    sleep 10

                    echo "Application Logs:"
                    cat app.log

                    echo "Checking Application Health"
                    curl -f http://localhost:5000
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
            sh 'cat app.log || true'
        }
    }
}
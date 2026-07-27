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

                    # Kill old Flask process only if running
                    OLD_PID=$(ps -ef | grep "python3 app.py" | grep -v grep | awk '{print $2}')
                    if [ ! -z "$OLD_PID" ]; then
                        kill $OLD_PID
                    fi

                    # Start Flask application
                    nohup python3 app.py > app.log 2>&1 &

                    # Wait for startup
                    sleep 10

                    echo "Application Log:"
                    cat app.log

                    # Health check
                    curl -f http://127.0.0.1:5000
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
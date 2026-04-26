pipeline {
    agent any

    environment {
        VENV = 'venv'
    }

    stages {

        stage('Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/<your-username>/flask_Practice.git'
            }
        }

        stage('Build') {
            steps {
                sh '''
                python3 -m venv $VENV
                . $VENV/bin/activate
                pip install --upgrade pip
                pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                . $VENV/bin/activate
                pip install pytest
                pytest
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                echo "Deploying Flask app..."
                pkill -f app.py || true
                nohup python3 app.py &
                '''
            }
        }
    }

    post {
        success {
            mail to: 'your-email@example.com',
                 subject: 'Build SUCCESS',
                 body: 'Pipeline executed successfully!'
        }
        failure {
            mail to: 'your-email@example.com',
                 subject: 'Build FAILED',
                 body: 'Pipeline failed. Check Jenkins logs.'
        }
    }
}


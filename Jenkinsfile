pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Villa project pipeline started'
                checkout scm
            }
        }

        stage('Python Version') {
            steps {
                sh 'python3 --version'
            }
        }

        stage('Django Check') {
            steps {
                sh '''
                    python3 -m venv jenkins-venv
                    . jenkins-venv/bin/activate
                    pip install -r requirements.txt
                    python manage.py check
                '''
            }
        }
    }
}

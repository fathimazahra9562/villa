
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

        stage('Bandit SAST Scan') {
            steps {
                sh '''
                    . jenkins-venv/bin/activate
                    bandit -r . -x ./jenkins-venv,./venv,./.git
                '''
            }
        }

        stage('Dependency Scan') {
            steps {
                sh '''
                    . jenkins-venv/bin/activate
                    pip install pip-audit
                    pip-audit -r requirements.txt
                '''
            }
        }
    }
}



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

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=villa \
                            -Dsonar.projectName=Villa \
                            -Dsonar.sources=. \
                            -Dsonar.exclusions=jenkins-venv/**,venv/**,staticfiles/**,media/**,**/__pycache__/**,**/migrations/**
                        """
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t villa-app:latest .'
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '/usr/bin/trivy image --severity HIGH,CRITICAL villa-app:latest'
            }
        }
    }
}


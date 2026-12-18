pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/lighacu/mediplus-devsecops.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m venv venv'
                sh 'venv/bin/pip install -r requirements.txt'
            }
        }

        stage('SAST - Bandit') {
            steps {
                sh 'venv/bin/pip install bandit'
                sh 'mkdir -p reports'
                sh 'venv/bin/bandit -r admin_app user_app mediplus -f txt -o reports/bandit-jenkins.txt || true'
            }
        }

        stage('Dependency Scan') {
            steps {
                sh 'venv/bin/pip install pip-audit'
                sh 'venv/bin/pip-audit -r requirements.txt'
            }
        }

        stage('Django Check') {
            steps {
                sh 'venv/bin/python manage.py check'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'reports/*', allowEmptyArchive: true
        }
    }
}

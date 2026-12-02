pipeline {
    agent any
    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }
        stage('SonarQube Scan') {
            steps {
                withSonarQubeEnv('sonarqube-lab-demo') {
                    sh '''
                        pysonar --sonar-project-key=sonarqube-lab-demo || \
                        (python3 -m venv .venv && . .venv/bin/activate && pip install pysonar && pysonar --sonar-project-key=sonarqube-lab-demo)
                    '''
                }
            }
        }
    }
}
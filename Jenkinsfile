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
                        python3 -m venv .venv
                        .venv/bin/pip install --upgrade pip pysonar
                        .venv/bin/pysonar \
                          -Dsonar.host.url="$SONAR_HOST_URL" \
                          -Dsonar.token="$SONAR_AUTH_TOKEN" \
                          -Dsonar.projectKey=sonarqube-lab-demo
                    '''
                }
            }
        }
    }
}



  
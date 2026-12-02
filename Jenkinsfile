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
                /var/lib/jenkins/tools/hudson.plugins.sonar.SonarRunnerInstallation/sonar-scanner/bin/sonar-scanner \
                  -Dsonar.projectKey=sonarqube-lab-demo \
                  -Dsonar.projectName=sonarqube-lab-demo \
                  -Dsonar.sources=. \
                  -Dsonar.exclusions=.venv/**
            '''
        }
    }
        }
        
    }
}



  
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
                    script {
                        def scannerHome = tool 'sonar-scanner'
                        sh """
                            "${scannerHome}/bin/sonar-scanner" \
                              -Dsonar.projectKey=sonarqube-lab-demo \
                              -Dsonar.projectName=sonarqube-lab-demo \
                              -Dsonar.sources=. \
                              -Dsonar.exclusions=.venv/**
                        """
                    }
                }
            }
        }
    }
}    
  
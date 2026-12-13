
pipeline {
    agent any

    environment {
        DOCKER = 'C:\\Users\\Santhiya\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Starting Jenkins CI/CD Pipeline'
                checkout scm
                echo 'Source code checked out successfully'
            }
        }

        stage('Build') {
            steps {
                echo 'Checking Docker Installation'
                bat '"%DOCKER%" --version'

                echo 'Building Docker Image'
                bat '"%DOCKER%" build -t jenkins-cicd-app .'

                echo 'Docker Image Built Successfully'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Removing Previous Container'

                bat '''
                    "%DOCKER%" rm -f jenkins-cicd-app
                    if errorlevel 1 echo No previous container found.
                    exit /b 0
                '''

                echo 'Deploying Application'

                bat '"%DOCKER%" run -d --name jenkins-cicd-app -p 8082:80 jenkins-cicd-app'

                echo 'Application Deployed Successfully'
            }
        }

        stage('Verify') {
            steps {
                echo 'Checking Running Docker Container'
                bat '"%DOCKER%" ps'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Completed Successfully!'
        }

        failure {
            echo 'Pipeline Failed!'
        }

        always {
            echo 'Pipeline Execution Finished'
        }
    }
}

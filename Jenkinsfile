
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

        stage('Test') {
            steps {
                echo 'Testing Deployed Application'

                bat '''
                    curl --fail --silent http://localhost:8082 > response.html
                    if errorlevel 1 exit /b 1

                    findstr /C:"Welcome to Jenkins CI/CD Pipeline!" response.html
                    if errorlevel 1 exit /b 1
                '''

                echo 'Application Test Passed Successfully!'
            }
        }

        stage('Verify') {
            steps {
                echo 'Checking Running Docker Container'

                bat '"%DOCKER%" ps'

                echo 'Checking Application Response'

                bat 'curl --fail http://localhost:8082'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Completed Successfully!'
            echo 'All Stages Passed!'
        }

        failure {
            echo 'Pipeline Failed!'
        }

        always {
            echo 'Pipeline Execution Finished'
        }
    }
}

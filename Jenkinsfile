
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Maven Build and Test') {
            steps {
                echo 'Building Java project and running tests'
                bat 'mvn clean verify'
            }
        }

        stage('Check Proxy Settings') {
            steps {
                echo 'Checking proxy environment variables'
                bat 'set | findstr /I "proxy"'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Analyzing code quality using SonarQube'

                withSonarQubeEnv('SonarQube-Local') {
                    withCredentials([
                        string(
                            credentialsId: 'sonarqube-token',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        bat '''
                            mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.8.0.7211:sonar ^
                            -Dsonar.projectKey=maven-sonarqube-jenkins ^
                            -Dsonar.projectName=Maven-SonarQube-Jenkins ^
                            -Dsonar.host.url=%SONAR_HOST_URL%
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Maven build and SonarQube analysis completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}

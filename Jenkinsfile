
pipeline {
    agent any

    stages {

        stage('Build and Test') {
            steps {
                echo 'Building Maven project and running tests'
                bat 'mvn clean verify'
            }
        }

        stage('SonarQube Connection Test') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat '''
    echo Checking SonarQube environment...
    echo SONAR_HOST_URL=%SONAR_HOST_URL%
    where mvn
    mvn -version
'''
                    withCredentials([
                        string(
                            credentialsId: 'sonarqube-token',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        bat '''
                            echo Checking SonarQube server...

                            curl.exe -sS -w "\\nHTTP Status: %%{http_code}\\n" ^
                            -o sonar-version.txt ^
                            -u "%SONAR_TOKEN%:" ^
                            "%SONAR_HOST_URL%/api/server/version"

                            type sonar-version.txt

                            echo Checking authentication...

                            curl.exe -sS ^
                            -u "%SONAR_TOKEN%:" ^
                            "%SONAR_HOST_URL%/api/authentication/validate"
                        '''
                    }
                }
            }
        }

        
stage('SonarQube Analysis') {
    steps {
        echo 'Starting SonarQube code analysis'

        withSonarQubeEnv('SonarQube-Local') {
            withCredentials([
                string(
                    credentialsId: 'sonarqube-token',
                    variable: 'SONAR_TOKEN'
                )
            ]) {
                bat '''
                   mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar ^
                    -Dsonar.projectKey=maven-sonarqube-jenkins ^
                    -Dsonar.projectName=Maven-SonarQube-Jenkins ^
                    -Dsonar.host.url=http://localhost:9001 ^
                    -Dsonar.token=%SONAR_TOKEN%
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
            echo 'Pipeline failed. Check the Console Output.'
        }
    }
}


pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checked out from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java project...'
                sh '/opt/homebrew/bin/mvn clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                    /opt/homebrew/bin/mvn sonar:sonar \
                    -Dsonar.projectKey=jenkins-sonar-demo
                    '''
                }
            }
        }
    }
}

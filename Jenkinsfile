pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code is available from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java project...'
                sh '/opt/homebrew/bin/mvn clean package'
            }
        }

        stage('Success') {
            steps {
                echo 'Build completed successfully!'
            }
        }
    }
}

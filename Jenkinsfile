
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'GitHub repository connected successfully!'
            }
        }

        stage('Check Environment') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
                sh 'git --version'
            }
        }

        stage('Success') {
            steps {
                echo 'Jenkins Zero To Hero pipeline is working!'
            }
        }
    }
}

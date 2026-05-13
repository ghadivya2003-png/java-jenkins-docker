pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t java-jenkins-app .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker run --rm java-jenkins-app'
            }
        }
    }

    post {
        success {
            echo 'Build and Deployment Successful!'
        }
        failure {
            echo 'Pipeline Failed!'
        }
    }
}

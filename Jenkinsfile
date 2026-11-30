
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Compiling Java application'
                bat 'javac app.java AppTest.java'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing automated tests'
                bat 'java AppTest'
            }
        }

        stage('Run Application') {
            steps {
                echo 'Running Java Application'
                bat 'java app'
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed successfully!'
        }

        failure {
            echo 'CI pipeline failed!'
        }
    }
}

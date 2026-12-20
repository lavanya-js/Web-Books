pipeline {
    agent any

    environment {
        PYTHON = 'C:\\Users\\spoor\\AppData\\Local\\Programs\\Python\\Python310\\python.exe'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Python') {
            steps {
                echo 'Checking Python installation'
                bat '"%PYTHON%" --version'
                bat 'where python'
            }
        }

        stage('Build') {
            steps {
                echo 'Checking Python application'
                bat '"%PYTHON%" -m py_compile app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing automated tests'
                bat '"%PYTHON%" -m unittest app'
            }
        }

        stage('Run Application') {
            steps {
                echo 'Running Python application'
                bat '"%PYTHON%" app.py'
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully'
        }

        failure {
            echo 'CI pipeline failed'
        }
    }
}

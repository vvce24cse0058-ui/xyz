pipeline {
    agent any
    environment {
        PATH = "C:\Users\STUDENT\AppData\Local\Programs\Python\Python313\python.exe;${env.PATH}"
    }
    stages {
        stage('Build') {
            steps {
                bat 'python -m py_compile app.py'
            }
        }
        stage('Test') {
            steps {
                bat 'python -m unittest app'
            }
        }
    }
}

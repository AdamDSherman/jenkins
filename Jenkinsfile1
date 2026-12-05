pipeline {
    agent any
    tools {
        nodejs 'node20'
    }
    stages {
        stage('Hello Node') {
            steps {
                sh 'node --version'
                sh 'npm --version'
                sh 'node hello.js'
            }
        }
    }
}
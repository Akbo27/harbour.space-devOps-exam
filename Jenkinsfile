pipeline {
    agent any

    stages {
        stage('Check Environment') {
            steps {
                sh 'uname -a'
                sh 'node --version'
                sh 'npm --version'
            }
        }
    }
}
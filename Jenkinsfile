
pipeline {
    agent any

    stages {
        stage('Check Environment') {
            steps {
                sh 'node --version'
                sh 'npm --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Unit Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Test SSH Connection') {
            steps {
                sshagent(credentials: ['target-ssh']) {
                    sh 'ssh -o StrictHostKeyChecking=yes laborant@target hostname'
                }
            }
        }
    }
}

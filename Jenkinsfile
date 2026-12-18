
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

        stage('Test Docker SSH Connection') {
            steps {
                sshagent(credentials: ['docker-ssh']) {
                    sh 'ssh -o StrictHostKeyChecking=yes laborant@docker hostname'
                }
            }
        }

        stage('Deploy to Target') {
            steps {
                sshagent(credentials: ['target-ssh']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=yes laborant@target \
                            'mkdir -p /opt/myapp'

                        scp -r -o StrictHostKeyChecking=yes \
                            index.js package.json package-lock.json node_modules \
                            laborant@target:/opt/myapp/
                    '''
                }
            }
        }

        stage('Deploy to Docker') {
            steps {
                sshagent(credentials: ['docker-ssh']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=yes laborant@docker \
                            'mkdir -p /opt/myapp'

                        scp -r -o StrictHostKeyChecking=yes \
                            index.js package.json package-lock.json Dockerfile node_modules \
                            laborant@docker:/opt/myapp/

                        ssh -o StrictHostKeyChecking=yes laborant@docker '
                            cd /opt/myapp
                            docker build -t myapp:1.0 .
                            docker rm -f myapp-container || true
                            docker run -d --name myapp-container \
                                -p 4444:4444 myapp:1.0
                        '
                    '''
                }
            }
        }
    }
}

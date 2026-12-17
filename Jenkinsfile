
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DEPLOY_DIR = '/var/jenkins_home/quiz-deploy'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'

                checkout scm

                sh 'git rev-parse HEAD'
            }
        }

        stage('Verify') {
            steps {
                echo 'Checking index.html'

                sh 'test -s index.html'

                echo 'Verification successful: index.html exists and is not empty'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website to Nginx'

                sh '''
                    mkdir -p "$DEPLOY_DIR"
                    cp index.html "$DEPLOY_DIR/index.html"
                    chmod 644 "$DEPLOY_DIR/index.html"
                '''

                echo 'Website deployed successfully'
            }
        }
    }

    post {
        success {
            echo 'Campus Tech Fest deployment completed successfully!'
        }

        failure {
            echo 'Deployment failed. Check the console output.'
        }
    }
}

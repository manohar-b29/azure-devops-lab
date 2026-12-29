pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    environment {
        ACR_NAME = 'acrdevopslab1929'
        ACR_SUFFIX = 'gnbyhqe7dgadcjb9'
        IMAGE = 'acrdevopslab1929-gnbyhqe7dgadcjb9.azurecr.io/azure-web'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE:$BUILD_NUMBER .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker run --rm $IMAGE:$BUILD_NUMBER nginx -t'
            }
        }

        stage('Authenticate to ACR') {
            steps {
                sh '''
                    az login --identity --output none
                    az acr login --name "$ACR_NAME" --suffix "$ACR_SUFFIX"
                '''
            }
        }

        stage('Push to ACR') {
            steps {
                sh 'docker push $IMAGE:$BUILD_NUMBER'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker pull $IMAGE:$BUILD_NUMBER
                    if docker container inspect azure-web >/dev/null 2>&1; then
                        docker rm -f azure-web
                    fi
                    docker run -d --name azure-web -p 80:80 --restart unless-stopped $IMAGE:$BUILD_NUMBER
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh 'curl -fsS --retry 5 --retry-connrefused --retry-delay 2 --max-time 5 http://localhost:80/'
            }
        }
    }
}


pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'tomcat-web-app2'
        IMAGE_TAG = 'latest'
        CONTAINER_NAME = 'my-python-container'
        APP_PORT = '5000'
    }

    stages {

        stage('Docker Environment Check') {
            steps {
                bat '''
                    echo Windows User:
                    whoami

                    echo Docker Version:
                    docker --version

                    echo Docker Engine:
                    docker info
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '''
                    docker build -t %DOCKER_IMAGE%:%IMAGE_TAG% .
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                bat '''
                    docker stop %CONTAINER_NAME% 2>NUL
                    docker rm %CONTAINER_NAME% 2>NUL

                    docker run -d ^
                        --name %CONTAINER_NAME% ^
                        -p %APP_PORT%:%APP_PORT% ^
                        %DOCKER_IMAGE%:%IMAGE_TAG%

                    docker ps
                '''
            }
        }

        stage('Test Application') {
            steps {
                bat '''
                    timeout /t 5 /nobreak
                    curl -f http://localhost:5000
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
            echo 'Docker image built locally.'
            echo 'Application deployed successfully.'
            echo 'Application URL: http://localhost:5000'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}

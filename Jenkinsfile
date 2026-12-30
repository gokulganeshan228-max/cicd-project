pipeline {

    agent any

    environment {
        IMAGE_NAME = "cloudygokul/cicd-project"
        EC2_HOST = "3.7.65.157"
    }

    stages {

        // Stage 1: Clone Code
        stage('Clone Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/gokulganeshan228-max/cicd-project.git'
            }
        }

        // Stage 2: Build Docker Image
        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $IMAGE_NAME:$BUILD_NUMBER .
                    docker tag $IMAGE_NAME:$BUILD_NUMBER $IMAGE_NAME:latest
                '''
            }
        }

        // Stage 3: Push to Docker Hub
        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $IMAGE_NAME:$BUILD_NUMBER
                        docker push $IMAGE_NAME:latest

                        docker logout
                    '''
                }
            }
        }

        // Stage 4: Test SSH Connection
        stage('Test SSH Connection') {
            steps {
                sshagent(credentials: ['ubuntu']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no \
                        ubuntu@$EC2_HOST \
                        "echo SSH Connection Successful"
                    '''
                }
            }
        }

        // Stage 5: Deploy to AWS EC2
        stage('Deploy to AWS EC2') {
            steps {
                sshagent(credentials: ['ubuntu']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@$EC2_HOST "
                            sudo docker pull $IMAGE_NAME:latest &&
                            (sudo docker stop myapp || true) &&
                            (sudo docker rm myapp || true) &&
                            sudo docker run -d \
                                --name myapp \
                                --restart unless-stopped \
                                -p 80:80 \
                                $IMAGE_NAME:latest
                        "
                    '''
                }
            }
        }
    }

    // Post Build Actions
    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins logs.'
        }
    }
}
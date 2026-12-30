pipeline {

    agent any

    environment {
        IMAGE_NAME = "cloudygokul/cicd-project"
    }

    stages {

        stage('Clone Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/gokulganeshan228-max/cicd-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$BUILD_NUMBER .'
                sh 'docker tag $IMAGE_NAME:$BUILD_NUMBER $IMAGE_NAME:latest'
            }
        }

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
        stage('Test SSH Connection') {
    steps {
        sshagent(credentials: ['ubuntu']) {
            sh '''
                ssh -o StrictHostKeyChecking=no \
                ubuntu@3.7.65.157 \
                "echo SSH Connection Successful"
            '''
        }
    }
}

        stage('Deploy to AWS EC2') {
    steps {
        sshagent(credentials: ['ubuntu']) {
            sh '''
                ssh -o StrictHostKeyChecking=no ubuntu@ "
                    sudo docker pull $IMAGE_NAME:latest &&
                    sudo docker stop myapp || true
                    sudo docker rm myapp || true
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

post {
    success {
        echo 'Application deployed successfully!'
    }

    failure {
        echo 'Pipeline failed. Check Jenkins logs.'
    }
}
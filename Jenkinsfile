pipeline {
    agent any

    environment {
        IMAGE_NAME = "arunjadhav16/templatz"
        TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Clone Repository') {
            steps {
                git(
                    branch: 'main',
                    url: 'https://github.com/Arunjadhav0101/Al-Letter.git'
                )
            }
        }

        stage('Install Dependencies') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'npm install'
                    } else {
                        bat 'call npm install'
                    }
                }
            }
        }

        stage('Build Application') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'npm run build'
                    } else {
                        bat 'call npm run build'
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'docker build -t $IMAGE_NAME:$TAG .'
                    } else {
                        bat 'docker build -t %IMAGE_NAME%:%TAG% .'
                    }
                }
            }
        }

        stage('Login DockerHub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    script {
                        if (isUnix()) {
                            sh '''
                                echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                            '''
                        } else {
                            bat 'powershell -NoProfile -Command "$env:DOCKER_PASS | docker login -u $env:DOCKER_USER --password-stdin"'
                        }
                    }
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            docker push $IMAGE_NAME:$TAG
                            docker tag $IMAGE_NAME:$TAG $IMAGE_NAME:latest
                            docker push $IMAGE_NAME:latest
                        '''
                    } else {
                        bat 'docker push %IMAGE_NAME%:%TAG% && docker tag %IMAGE_NAME%:%TAG% %IMAGE_NAME%:latest && docker push %IMAGE_NAME%:latest'
                    }
                }
            }
        }

        stage('Deploy to EKS') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'AWScredentials',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    withEnv(['AWS_DEFAULT_REGION=us-east-1']) {
                        withKubeConfig([credentialsId: 'kubeconfig', serverUrl: '']) {
                            script {
                                if (isUnix()) {
                                    sh '''
                                        kubectl apply -f k8s/namespace.yaml
                                        kubectl apply -f k8s/
                                        kubectl set image deployment/templatz templatz=$IMAGE_NAME:$TAG -n templatz-prod
                                        kubectl rollout status deployment/templatz -n templatz-prod
                                    '''
                                } else {
                                    bat 'kubectl apply -f k8s/namespace.yaml && kubectl apply -f k8s/ && kubectl set image deployment/templatz templatz=%IMAGE_NAME%:%TAG% -n templatz-prod && kubectl rollout status deployment/templatz -n templatz-prod'
                                }
                            }
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful'
        }

        failure {
            echo 'Pipeline Failed'
        }
    }
}

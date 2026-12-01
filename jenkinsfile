
pipeline {
    agent any

    tools {
        maven 'MAVEN 3.9.16'
        jdk 'jdk-25'
    }

    stages {
        stage('Checkout GitHub') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/CFmsu/mavenrepo.git'
            }
        }

        stage('Check Maven and Java') {
            steps {
                bat 'mvn -version'
                bat 'java -version'
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn clean verify'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t maventest:1.0 .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    bat '''
                    powershell -NoProfile -NonInteractive -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin"
                    if errorlevel 1 exit /b 1

                    docker tag maventest:1.0 %DOCKER_USERNAME%/maventest:1.0
                    docker push %DOCKER_USERNAME%/maventest:1.0
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withEnv(['KUBECONFIG=C:/Users/caden/.kube/config']) {
                    bat '''
                    kubectl config current-context
                    kubectl get nodes

                    kubectl apply -f k8s\\namespace.yaml
                    kubectl apply -f k8s\\deployment.yaml
                    kubectl apply -f k8s\\service.yaml
                    '''
                }
            }
        }

        stage('Verify Kubernetes Deployment') {
            steps {
                withEnv(['KUBECONFIG=C:/Users/caden/.kube/config']) {
                    bat '''
                    kubectl rollout status deployment/maventest -n maventest --timeout=180s

                    kubectl wait --for=condition=Ready pod -l app=maventest -n maventest --timeout=180s

                    kubectl get deployments -n maventest
                    kubectl get pods -n maventest
                    kubectl get services -n maventest
                    '''
                }
            }
        }
    }
}

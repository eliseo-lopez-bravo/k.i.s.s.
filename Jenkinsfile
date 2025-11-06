pipeline {
    agent any

    environment {
        REGISTRY = "ghcr.io"
        IMAGE_NAME = "k.i.s.s.-api"
        GITHUB_USER = "eliseo-lopez-bravo"
        KUBECONFIG = credentials('k3s-kubeconfig')  // Jenkins credential (Secret file)
        GITHUB_TOKEN = credentials('github-token')  // Jenkins credential (Secret text)
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/eliseo-lopez-bravo/k.i.s.s..git'

            }
        }

        stage('Build Docker Image') {
            steps {
                dir('app') {
                    sh 'docker build -t $REGISTRY/$GITHUB_USER/$IMAGE_NAME:latest .'
                }
            }
        }

        stage('Login to GHCR') {
            steps {
                sh 'echo $GITHUB_TOKEN | docker login ghcr.io -u $GITHUB_USER --password-stdin'
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push $REGISTRY/$GITHUB_USER/$IMAGE_NAME:latest'
            }
        }

        stage('Deploy to k3s') {
            steps {
                withKubeConfig([credentialsId: 'k3s-kubeconfig']) {
                    sh 'kubectl apply -f k8s/deployment.yaml'
                    sh 'kubectl apply -f k8s/service.yaml'
                }
            }
        }
    }

    post {
        success {
            echo '✅ Deployment successful!'
        }
        failure {
            echo '❌ Deployment failed.'
        }
    }
}

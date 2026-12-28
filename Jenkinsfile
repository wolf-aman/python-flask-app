pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "wolfaman0/flask-backend"
        IMAGE_TAG    = "v1.0.${BUILD_NUMBER}"
        CONFIG_REPO  = "github.com/wolf-aman/python-k8s-config.git"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Tests') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                    pytest test_app.py
                    rm -rf .venv
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t "${DOCKER_IMAGE}:${IMAGE_TAG}" .'
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "${DOCKER_IMAGE}:${IMAGE_TAG}"
                        docker logout
                    '''
                }
            }
        }

        stage('GitOps Handoff (Update Config Repo)') {
            steps {
                withCredentials([string(credentialsId: 'github-bot-token', variable: 'GITHUB_TOKEN')]) {
                    sh '''
                        rm -rf config-repo
                        git clone "https://${GITHUB_TOKEN}@${CONFIG_REPO}" config-repo
                        cd config-repo

                        git config user.email "jenkins@enterprise.com"
                        git config user.name "Jenkins Automation Bot"

                        sed -i "s|image: ${DOCKER_IMAGE}:.*|image: ${DOCKER_IMAGE}:${IMAGE_TAG}|g" deployment.yaml
                        sed -i "s|value: \\"v1.0.*\\"|value: \\"${IMAGE_TAG}\\"|g" deployment.yaml

                        git add deployment.yaml
                        git commit -m "CD Auto-Sync: Deploying image tag ${IMAGE_TAG}" || true
                        git push origin main
                    '''
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}

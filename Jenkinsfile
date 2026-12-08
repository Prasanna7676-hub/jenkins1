
pipeline {
    agent any

    environment {
        AWS_REGION     = "us-east-1"
        AWS_ACCOUNT_ID = "123456789012" // Replace with your AWS Account ID
        ECR_REPO_NAME  = "my-eks-app"
        ECR_URI        = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO_NAME}"
        IMAGE_TAG      = "${BUILD_NUMBER}"
        EKS_CLUSTER    = "my-eks-cluster"
    }

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
        }

        stage('2. Build') {
            steps {
                echo 'Building application and running tests...'
                sh 'npm install && npm test'
            }
        }

        stage('3. SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'sonar-scanner'
                    withSonarQubeEnv('sonar-server') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=${ECR_REPO_NAME} \
                            -Dsonar.sources=.
                        """
                    }
                }
            }
        }

        stage('4. Docker Build') {
            steps {
                echo 'Building Docker image...'
                sh "docker build -t ${ECR_URI}:${IMAGE_TAG} -t ${ECR_URI}:latest ."
            }
        }

        stage('5. Trivy Security Scan') {
            steps {
                echo 'Scanning Docker image...'
                sh "trivy image --exit-code 0 --severity HIGH,CRITICAL --format table ${ECR_URI}:${IMAGE_TAG}"
            }
        }

        stage('6. Push Docker Image to ECR') {
            steps {
                echo 'Pushing image to Amazon ECR...'
                sh """
                    aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com

                    docker push ${ECR_URI}:${IMAGE_TAG}
                    docker push ${ECR_URI}:latest
                """
            }
        }

        stage('7. Deploy to EKS') {
            steps {
                echo 'Deploying application to Amazon EKS...'
                sh """
                    aws eks update-kubeconfig --region ${AWS_REGION} --name ${EKS_CLUSTER}

                    sed -i 's|IMAGE_PLACEHOLDER|${ECR_URI}:${IMAGE_TAG}|g' k8s/deployment.yaml

                    kubectl apply -f k8s/deployment.yaml

                    kubectl rollout status deployment/my-eks-app
                """
            }
        }
    }

    post {
        always {
            sh "docker rmi ${ECR_URI}:${IMAGE_TAG} ${ECR_URI}:latest || true"
        }
    }
}

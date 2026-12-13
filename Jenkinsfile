pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB = 'humutaj'
        MOVIE_IMAGE = 'humutaj/jenkins-movie-service'
        CAST_IMAGE = 'humutaj/jenkins-cast-service'
        KUBECONFIG = '/etc/rancher/k3s/k3s.yaml'
        HELM_RELEASE = 'jenkins-exam'
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    env.IMAGE_TAG = env.GIT_COMMIT
                }
                echo "Image tag: ${env.IMAGE_TAG}"
            }
        }
        stage('Build Docker Images') {
            steps {
                sh '''
                    docker build -t $MOVIE_IMAGE:$IMAGE_TAG ./movie-service
                    docker build -t $CAST_IMAGE:$IMAGE_TAG ./cast-service
                '''
            }
        }
        stage('Test with Docker Compose') {
            steps {
                sh '''
                    docker compose up -d --no-build

                    curl --fail --retry 20 --retry-delay 5 --retry-connrefused \
                        http://localhost:8080/api/v1/movies/docs \
                        -o /dev/null

                    curl --fail --retry 20 --retry-delay 5 --retry-connrefused \
                        http://localhost:8080/api/v1/casts/docs \
                        -o /dev/null

                    echo "Both APIs tested successfully"
                '''
            }
            post {
                always {
                    sh 'docker compose down'
                }
            }
        }
        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push "$MOVIE_IMAGE:$IMAGE_TAG"
                        docker push "$CAST_IMAGE:$IMAGE_TAG"
                    '''
                }
            }
            post {
                always {
                    sh 'docker logout'
                }
            }
        }
        stage('Deploy to DEV') {
            steps {
                sh '''
                    helm upgrade --install "$HELM_RELEASE" ./charts \
                        --namespace dev \
                        --set-string image.tag="$IMAGE_TAG" \
                        --wait --timeout 5m

                    kubectl get pods,svc -n dev
                '''
            }
        }
        stage('Deploy to QA') {
            steps {
                sh '''
                    helm upgrade --install "$HELM_RELEASE" ./charts \
                        --namespace qa \
                        --set-string image.tag="$IMAGE_TAG" \
                        --wait --timeout 5m

                    kubectl get pods,svc -n qa
                '''
            }
        }
        stage('Deploy to STAGING') {
            steps {
                sh '''
                    helm upgrade --install "$HELM_RELEASE" ./charts \
                        --namespace staging \
                        --set-string image.tag="$IMAGE_TAG" \
                        --wait --timeout 5m

                    kubectl get pods,svc -n staging
                '''
            }
        }
        stage('Deploy to PROD') {
            when {
                beforeInput true
                branch 'master'
            }
            input {
                message 'Approve deployment to production?'
                ok 'Deploy to PROD'
            }
            steps {
                sh '''
                    helm upgrade --install "$HELM_RELEASE" ./charts \
                        --namespace prod \
                        --set-string image.tag="$IMAGE_TAG" \
                        --wait --timeout 5m

                    kubectl get pods,svc -n prod
                '''
            }
        }
    }
}

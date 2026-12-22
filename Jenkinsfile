pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "aravind0896eng/kanban-dashboard"
        CONTAINER_NAME = "kanban-app"
        APP_PORT = "3000"
        TEMP_PORT = "3001"
        DOCKER_CREDS = credentials('dockerhub-creds')
    }

    stages {
        stage('1. Checkout Source') {
            steps {
                checkout scm
                script {
                    env.GIT_SHORT_SHA = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_SHORT_SHA}"
                }
                echo "Building version tag: ${env.IMAGE_TAG}"
            }
        }

        stage('2. Docker Build & Tag') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} -t ${DOCKER_IMAGE}:latest ."
            }
        }

        stage('3. Registry Login & Push') {
            steps {
                sh 'echo "$DOCKER_CREDS_PSW" | docker login -u "$DOCKER_CREDS_USR" --password-stdin'
                sh "docker push ${DOCKER_IMAGE}:${IMAGE_TAG}"
                sh "docker push ${DOCKER_IMAGE}:latest"
            }
        }

        stage('4. Zero-Downtime Deploy to EC2') {
            steps {
                script {
                    sh """
                        if [ \$(docker ps -q -f name=^/${CONTAINER_NAME}\$) ]; then
                            CURRENT_IMG=\$(docker inspect --format='{{.Config.Image}}' ${CONTAINER_NAME})
                            docker tag \$CURRENT_IMG ${DOCKER_IMAGE}:rollback || true
                        fi
                    """

                    sh """
                        docker rm -f ${CONTAINER_NAME}-new || true
                        docker run -d \
                            --name ${CONTAINER_NAME}-new \
                            --memory="512m" \
                            --cpus="0.5" \
                            -p ${TEMP_PORT}:${APP_PORT} \
                            ${DOCKER_IMAGE}:${IMAGE_TAG}
                    """
                }
            }
        }

        stage('5. Health Check & Validation') {
            steps {
                script {
                    sh """
                        sleep 12
                        HEALTH_STATUS=\$(docker inspect --format='{{.State.Health.Status}}' ${CONTAINER_NAME}-new)
                        echo "New container health status: \$HEALTH_STATUS"
                        if [ "\$HEALTH_STATUS" != "healthy" ]; then
                            echo "Health check failed!"
                            exit 1
                        fi
                        curl -f http://localhost:${TEMP_PORT}/
                    """
                }
            }
        }

        stage('6. Switch Traffic & Cleanup') {
            steps {
                sh """
                    docker stop ${CONTAINER_NAME} || true
                    docker rm ${CONTAINER_NAME} || true
                    docker stop ${CONTAINER_NAME}-new
                    docker rm ${CONTAINER_NAME}-new
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        --memory="512m" \
                        --cpus="0.5" \
                        -p ${APP_PORT}:${APP_PORT} \
                        ${DOCKER_IMAGE}:${IMAGE_TAG}
                    sleep 5
                    curl -f http://localhost:${APP_PORT}/
                    docker image prune -f
                """
            }
        }
    }

    post {
        success {
            echo "Deployment of ${DOCKER_IMAGE}:${IMAGE_TAG} succeeded!"
        }
        failure {
            echo "Deployment failed! Triggering rollback..."
            sh """
                docker rm -f ${CONTAINER_NAME}-new || true
                if [ ! \$(docker ps -q -f name=^/${CONTAINER_NAME}\$) ] && docker image inspect ${DOCKER_IMAGE}:rollback > /dev/null 2>&1; then
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        --memory="512m" \
                        --cpus="0.5" \
                        -p ${APP_PORT}:${APP_PORT} \
                        ${DOCKER_IMAGE}:rollback
                    echo "Rolled back to previous working container."
                fi
            """
        }
        always {
            sh "docker logout"
        }
    }
}

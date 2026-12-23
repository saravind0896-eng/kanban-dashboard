pipeline {
    agent any

    environment {
        DOCKER_REPO    = "aravind0896eng/kanban-dashboard"
        CONTAINER_NAME = "kanban-app"
        HOST_PORT      = "3000"
        INTERNAL_PORT  = "8080"
        STAGING_PORT   = "3001"
        MEM_LIMIT      = "512m"
        CPU_LIMIT      = "0.5"
    }

    stages {
        stage('Checkout Source') {
            steps {
                checkout scm
                script {
                    env.GIT_SHA = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
                    env.IMAGE_TAG = "${BUILD_NUMBER}-${env.GIT_SHA}"
                }
                echo "Checked out commit ${env.GIT_SHA}. Image tag: ${env.IMAGE_TAG}"
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${DOCKER_REPO}:${IMAGE_TAG} ."
            }
        }

        stage('Push to Registry') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh """
                        echo "\$DOCKER_PASS" | docker login -u "\$DOCKER_USER" --password-stdin
                        docker push ${DOCKER_REPO}:${IMAGE_TAG}
                        docker logout
                    """
                }
            }
        }

        stage('Deploy Staging & Health Validation') {
            steps {
                sh """
                    docker rm -f ${CONTAINER_NAME}-staging || true
                    docker run -d --name ${CONTAINER_NAME}-staging \
                        --memory="${MEM_LIMIT}" \
                        --cpus="${CPU_LIMIT}" \
                        -p ${STAGING_PORT}:${INTERNAL_PORT} \
                        ${DOCKER_REPO}:${IMAGE_TAG}

                    echo "Validating Docker HEALTHCHECK..."
                    for i in \$(seq 1 12); do
                        STATUS=\$(docker inspect --format='{{.State.Health.Status}}' ${CONTAINER_NAME}-staging 2>/dev/null || echo "starting")
                        echo "Check \$i/12: \$STATUS"
                        if [ "\$STATUS" = "healthy" ]; then
                            break
                        fi
                        sleep 5
                    done

                    FINAL_STATUS=\$(docker inspect --format='{{.State.Health.Status}}' ${CONTAINER_NAME}-staging)
                    if [ "\$FINAL_STATUS" != "healthy" ]; then
                        echo "Health validation failed: \$FINAL_STATUS"
                        docker logs ${CONTAINER_NAME}-staging
                        exit 1
                    fi

                    curl -I http://localhost:${STAGING_PORT}/
                """
            }
        }

        stage('Promote to Production') {
            steps {
                sh """
                    docker rm -f ${CONTAINER_NAME} || true
                    docker rm -f ${CONTAINER_NAME}-staging
                    docker run -d --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        --memory="${MEM_LIMIT}" \
                        --cpus="${CPU_LIMIT}" \
                        -p ${HOST_PORT}:${INTERNAL_PORT} \
                        ${DOCKER_REPO}:${IMAGE_TAG}
                    sleep 15
                    docker ps --filter "name=${CONTAINER_NAME}"
                    docker inspect --format='User={{.Config.User}} Health={{.State.Health.Status}} Mem={{.HostConfig.Memory}}' ${CONTAINER_NAME}
                """
            }
        }
    }

    post {
        failure {
            echo "Deployment failed! Cleaning up staging container; previous production container remains live."
            sh "docker rm -f ${CONTAINER_NAME}-staging || true"
        }
        always {
            sh "docker image prune -f || true"
        }
    }
}

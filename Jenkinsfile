pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "simple_project_web"
        REGISTRY_ID = "wreckinghang" // Change this
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    // Builds the image using the Dockerfile provided earlier
                    app = docker.build("${REGISTRY_ID}/${DOCKER_IMAGE}:${env.BUILD_ID}")
                }
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    // Runs Django tests inside the container
                    sh "docker run --rm ${REGISTRY_ID}/${DOCKER_IMAGE}:${env.BUILD_ID} python manage.py test"
                }
            }
        }

        stage('Push to Registry') {
            // Only push if tests pass and we are on the main branch
            when {
                branch 'master'
            }
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-credentials-id') {
                        app.push()
                        app.push("latest")
                    }
                }
            }
        }

        stage('Notify Compass') {
            steps {
                script {
                    def status = (currentBuild.currentResult == 'SUCCESS') ? 'SUCCESS' : 'FAILED'
                    
                    // Note: Use standard Jenkins credentials to store your API token
                    withCredentials([usernamePassword(credentialsId: 'atlassian-token', 
                                    passwordVariable: 'TOKEN', usernameVariable: 'USER')]) {
                        
                        sh """
                        curl --request POST \
                        --url 'https://gateway.atlassian.com/ex/compass/v1/events' \
                        --header 'Authorization: Basic \$(echo -n "$USER:$TOKEN" | base64)' \
                        --header 'Content-Type: application/json' \
                        --data '{
                            "cloudId": "0b066c16-3b63-453f-a0bb-b6572a2fd0a1",
                            "componentId": "ari:cloud:compass:0b066c16-3b63-453f-a0bb-b6572a2fd0a1:component/8c80c64d-9333-4035-8167-1deb6f340454/dc58db23-44e6-4390-93b8-077099c044ae",
                            "event": {
                            "eventType": "BUILD",
                            "externalEventId": "${BUILD_TAG}",
                            "updateSequenceNumber": ${BUILD_NUMBER},
                            "displayName": "Jenkins Build #${BUILD_NUMBER}",
                            "url": "${BUILD_URL}",
                            "description": "Build ${status} in Jenkins",
                            "lastUpdated": "${java.time.Instant.now().toString()}",
                            "build": {
                                "state": "${status}",
                                "pipeline": {
                                "pipelineId": "${JOB_NAME}"
                                }
                            }
                            }
                        }'
                        """
                    }
                }
            }
        }

    }

    post {
        always {
            // Clean up the local images to save disk space
            sh "docker rmi ${REGISTRY_ID}/${DOCKER_IMAGE}:${env.BUILD_ID} || true"
        }
    }
}

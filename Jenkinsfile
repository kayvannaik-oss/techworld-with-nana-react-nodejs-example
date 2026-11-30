#!/usr/bin/env groovy

pipeline {
    agent any
    
    environment {
        // Centralized configuration
        DOCKER_REPO = 'kayvan/node-app'
        EC2_HOST    = '54.167.17.193'
        
        // Use Jenkins Build Number as the Image Tag for Node.js apps
        IMAGE_TAG   = "${env.BUILD_NUMBER}" 
    }

    stages {
        stage('Clean Workspace') {
            steps {
                // Cleans up leftover files from previous builds
                cleanWs()
            }
        }

        // NOTE: Removed "Increment Version" and "Build Application JAR" 
        // because this is a Node.js project without a pom.xml.

        stage("Build and Publish Docker Image") {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'DockerHub', usernameVariable: 'DOCKER_HUB_USERNAME', passwordVariable: 'DOCKER_HUB_PASSWORD')]) {
                        echo "Building the docker image..."
                        // Builds image as: kayvan/node-app:1
                        sh "docker build -t ${DOCKER_REPO}:${IMAGE_TAG} ."
                        
                        echo "Publishing the docker image..."
                        sh "echo \$DOCKER_HUB_PASSWORD | docker login -u \$DOCKER_HUB_USERNAME --password-stdin"
                        sh "docker push ${DOCKER_REPO}:${IMAGE_TAG}"
                    }
                }
            }
        }

        stage('Deploy Application') {
            steps {
                script {
                    echo 'Deploying Docker image to EC2 server...'
                    def shellCmd = "bash ./server-cmds.sh ${IMAGE_TAG}"
                    sshagent(['ec2-server-key']) {
                        sh "scp -o StrictHostKeyChecking=no server-cmds.sh docker-compose.yaml ec2-user@${EC2_HOST}:/home/ec2-user"
                        sh "ssh -o StrictHostKeyChecking=no ec2-user@${EC2_HOST} ${shellCmd}"
                    }
                }
            }
        }

        // NOTE: Removed "Commit Version Update" because there is no pom.xml to update.
    }   
}

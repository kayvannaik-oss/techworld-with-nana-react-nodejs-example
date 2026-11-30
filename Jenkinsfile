#!/usr/bin/env groovy

pipeline {
    agent any
    
    tools {
        maven 'maven-version'
    }
    
    environment {
        // Centralized configuration for easy updates
        DOCKER_REPO = 'kayvan/node-app'
        EC2_HOST    = '54.167.17.193'
    }

    stages {
        stage('Clean Workspace') {
            steps {
                // Cleans up leftover files from previous builds
                cleanWs()
            }
        }

        stage("Increment Version") {
            steps {
                script {
                    echo 'Incrementing the bugfix version of the application...'
                    sh 'mvn build-helper:parse-version versions:set \
                        -DnewVersion=\\\${parsedVersion.majorVersion}.\\\${parsedVersion.minorVersion}.\\\${parsedVersion.nextIncrementalVersion} \
                        versions:commit'
      
                    def version = sh script: 'mvn help:evaluate -Dexpression=project.version -q -DforceStdout', returnStdout: true
                    // Trim whitespace just in case Maven outputs it
                    env.IMAGE_TAG = "${version.trim()}-${BUILD_NUMBER}"
                }
            }
        }

        stage("Build Application JAR") {
            steps {
                script {
                    echo "Building the application..."
                    sh 'mvn clean package'
                }
            }
        }

        stage("Build and Publish Docker Image") {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'DockerHub', usernameVariable: 'DOCKER_HUB_USERNAME', passwordVariable: 'DOCKER_HUB_PASSWORD')]) {
                        echo "Building the docker image..."
                        sh "docker build -t ${DOCKER_REPO}:devops-bootcamp-java-maven-app-${IMAGE_TAG} ."
                        
                        echo "Publishing the docker image..."
                        sh "echo \$DOCKER_HUB_PASSWORD | docker login -u \$DOCKER_HUB_USERNAME --password-stdin"
                        sh "docker push ${DOCKER_REPO}:devops-bootcamp-java-maven-app-${IMAGE_TAG}"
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

        stage('Commit Version Update') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'GitHub', usernameVariable: 'USERNAME', passwordVariable: 'PASSWORD')]) {
                        // Use dynamic branch (usually env.GIT_BRANCH) instead of hardcoded branch
                        sh "git remote set-url origin https://\${USERNAME}:\${PASSWORD}@github.com/fsiegrist/devops-bootcamp-java-maven-app.git"
                        sh 'git add pom.xml' // Only add the pom.xml to avoid committing build artifacts
                        
                        // CRITICAL FIX: [skip ci] prevents infinite build loops
                        sh 'git commit -m "jenkins: version bump [skip ci]"'
                        
                        // Pushing back to the branch that triggered the build
                        sh "git push origin HEAD:feature/docker-compose" 
                    }
                }
            }
        }
    }   
}

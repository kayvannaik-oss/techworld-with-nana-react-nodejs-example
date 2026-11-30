pipeline {
    agent any

    tools {
        maven 'maven-version' // Keep this if you are building any Java/backend code
    }

    environment {
        // CHANGE THESE TO YOUR ACTUAL VALUES
        DOCKER_HUB_USER = 'your-dockerhub-username'
        IMAGE_NAME      = 'my-node-app'
        IMAGE_TAG       = "${env.BUILD_NUMBER}" 
        FULL_IMAGE      = "${DOCKER_HUB_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
        
        DOCKER_CRED_ID  = 'dockerhub-credentials-id' 
        EC2_SSH_CRED_ID = 'ec2-ssh-credentials-id' 
        EC2_HOST        = '1.2.3.4' 
    }

    stages {
        // STAGE 1: Build (Skip Maven if it's purely a Node app)
        stage('Build') {
            steps {
                echo "Skipping Maven build as this is a Node.js project, but keeping the stage for pipeline structure."
                // If you have a separate Java backend, keep: sh 'mvn clean package'
            }
        }

        // STAGE 2: Docker Build & Push
        stage('Docker Build & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: env.DOCKER_CRED_ID, usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        
                        # Build the image using the Dockerfile in the current directory
                        docker build -t ${FULL_IMAGE} .
                        
                        # Push to Docker Hub
                        docker push ${FULL_IMAGE}
                    '''
                }
            }
        }

        // STAGE 3: Deploy to EC2
        stage('Deploy to EC2') {
            steps {
                sshagent(credentials: [env.EC2_SSH_CRED_ID]) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@${EC2_HOST} "
                            # Login to Docker Hub on the EC2 server
                            echo '$DOCKER_PASS' | docker login -u '$DOCKER_USER' --password-stdin
                            
                            # Pull the newly built image
                            docker pull ${FULL_IMAGE}
                            
                            # Stop and remove old container
                            docker stop my-node-app-container || true
                            docker rm my-node-app-container || true
                            
                            # Run the new container on port 3080 (as per your Dockerfile EXPOSE)
                            docker run -d --name my-node-app-container -p 3080:3080 ${FULL_IMAGE}
                        "
                    '''
                }
            }
        }
    }
}

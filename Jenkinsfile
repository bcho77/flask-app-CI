pipeline
{
    agent any

    environment {
        // Env Variables
        IMAGE_NAME = 'vaninoel/my-flask-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
        
    }

    stages {
        stage('Checkout code') {
            steps {
               
                echo 'Cloning repository...'
                git branch: 'main', url: 'https://github.com/bcho77/flask-app-CI'
                
            }
        }
        stage('Build') {
            agent { label 'docker' } 
            steps {
                echo 'Building the image...'
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }
        stage('Login into Docker Hub') {
            agent { label 'docker' } 
            steps {
                echo 'Logging into Docker Hub...'
                withCredentials([usernamePassword(
                    credentialsId: 'docker-hub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]){
                    sh '''
                        echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
                    '''
                }
            }
        }
        stage('Push to Registry') {
            agent { label 'docker' } 
            steps {
                echo 'Pushing image to Docker Hub...'
                sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                
            }
        }
        stage('Update GitOps Repo') {
            agent { label 'docker-agent' }
            steps {
                sh """
                git clone https://github.com/bcho77/flask-app-CI
                cd flask-app-CI

                sed -i 's/tag:.*/tag: "$BUILD_NUMBER"/' /flask-app/values.yaml

                git config user.email "temgvan@gmail.com"
                git config user.name "bcho77"

                git commit -am "Update image tag to $BUILD_NUMBER."
                git push
                """
            }
        }

    }
    post { 
        success { 
            echo 'Image successfully pushed to a registry'
        }
        failure {
        echo 'Something went wrong please check the logs'
        }
        always {
            cleanWs()
        }
    }
    

}

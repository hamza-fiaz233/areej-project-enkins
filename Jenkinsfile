pipeline {
    agent any

    environment {
        DOCKER_IMAGE   = "hamza1212111/areej-web-app"
        DOCKER_SERVER  = "32.237.90.220"
        CONTAINER_NAME = "areej-web-app"
    }

    tools {
        'hudson.plugins.sonar.SonarRunnerInstallation' 'SonarQubeScanner'
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/hamza-fiaz233/areej-project-enkins.git'
            }
        }

        stage('2. SonarQube Code Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        $SCANNER_HOME/bin/sonar-scanner \
                        -Dsonar.projectKey=areej-web-app \
                        -Dsonar.projectName=areej-web-app \
                        -Dsonar.sources=.
                    '''
                }
            }
        }

        stage('3. Build & Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-creds') {
                        def appImage = docker.build("${DOCKER_IMAGE}:${BUILD_NUMBER}")
                        appImage.push()
                        appImage.push('latest')
                    }
                }
            }
        }

        stage('4. Deploy to Docker-Server') {
            steps {
                sshagent(['docker-server-ssh']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ubuntu@${DOCKER_SERVER} '
                            docker pull ${DOCKER_IMAGE}:latest &&
                            docker stop ${CONTAINER_NAME} || true &&
                            docker rm ${CONTAINER_NAME} || true &&
                            docker run -d --name ${CONTAINER_NAME} --restart always -p 8081:80 ${DOCKER_IMAGE}:latest
                        '
                    """
                }
            }
        }
    }
}
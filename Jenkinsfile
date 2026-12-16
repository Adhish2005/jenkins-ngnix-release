
pipeline {
    agent any

    parameters {
        string(
            name: 'IMAGE',
            defaultValue: 'nginx:alpine',
            description: 'Docker image to deploy'
        )
    }

    stages {

        stage('Validate Parameters') {
            steps {
                script {
                    if (!(params.IMAGE ==~
                        /^[a-zA-Z0-9._/:@-]+$/)) {
                        error("Invalid Docker image name")
                    }
                }
                echo "Deploying image: ${params.IMAGE}"
            }
        }

        stage('Pull Docker Image') {
            steps {
                bat "docker pull ${params.IMAGE}"
            }
        }

        stage('Stop Previous Deployment') {
            steps {
                bat 'docker compose -p local-release down --remove-orphans'
            }
        }

        stage('Deploy Containers') {
            steps {
                withEnv(["APP_IMAGE=${params.IMAGE}"]) {
                    bat 'docker compose -p local-release up -d --force-recreate'
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                script {
                    sleep(time: 5, unit: 'SECONDS')

                    bat 'docker ps'

                    bat 'curl.exe -f http://localhost:8081'
                }
            }
        }
    }

    post {
        success {
            echo 'Release deployment completed successfully!'
        }

        failure {
            echo 'Release deployment failed. Check Jenkins console output.'
        }
    }
}

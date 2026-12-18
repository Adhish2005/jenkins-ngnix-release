
pipeline {
    agent {
        label 'deployment-agent'
    }

    parameters {
        string(
            name: 'DOCKER_IMAGE',
            defaultValue: 'nginx:alpine',
            description: 'Docker image to be used for deployment'
        )

        string(
            name: 'GIT_REPO',
            defaultValue: 'https://github.com/Adhish2005/jenkins-ngnix-release.git',
            description: 'Git repository containing Nginx configuration files'
        )

        choice(
            name: 'GIT_BRANCH',
            choices: ['main', 'development', 'production'],
            description: 'Git branch containing the configuration files'
        )

        text(
            name: 'FILE_MAPPINGS',
            defaultValue: '''ngnix/host/default.conf|/var/jenkins_home/deployment-files/host/default.conf
ngnix/container/default.conf|/var/jenkins_home/deployment-files/container/default.conf''',
            description: 'Source|Destination mappings, one per line'
        )
    }

    environment {
        CONFIG_DIR = '/var/jenkins_home/deployment-files'
    }

    stages {

        stage('Validate Parameters') {
            steps {
                script {
                    if (!params.DOCKER_IMAGE?.trim()) {
                        error('Docker image cannot be empty.')
                    }

                    if (!params.GIT_REPO?.trim()) {
                        error('Git repository URL cannot be empty.')
                    }

                    if (!params.GIT_BRANCH?.trim()) {
                        error('Git branch cannot be empty.')
                    }

                    if (!params.FILE_MAPPINGS?.trim()) {
                        error('File mappings cannot be empty.')
                    }

                    echo 'All required parameters are present.'
                    echo "Docker image: ${params.DOCKER_IMAGE}"
                    echo "Git repository: ${params.GIT_REPO}"
                    echo "Git branch: ${params.GIT_BRANCH}"
                }
            }
        }

        stage('Pull Docker Image') {
            steps {
                script {
                    def image = params.DOCKER_IMAGE.trim()

                    if (image.contains(' ') || image.contains('\n')) {
                        error('Invalid Docker image name.')
                    }

                    withEnv(["IMAGE_TO_PULL=${image}"]) {
                        sh '''
                            set -eu

                            echo "===== PULLING DOCKER IMAGE ====="

                            docker pull "$IMAGE_TO_PULL"

                            echo "===== VERIFYING DOCKER IMAGE ====="

                            docker image inspect "$IMAGE_TO_PULL"

                            echo "Docker image successfully downloaded and verified."
                        '''
                    }
                }
            }
        }

        stage('Checkout Repository') {
            steps {
                dir('source-repo') {
                    deleteDir()

                    git branch: params.GIT_BRANCH,
                        url: params.GIT_REPO
                }

                echo "Successfully checked out ${params.GIT_BRANCH}."
            }
        }

        stage('Validate File Mappings') {
            steps {
                script {
                    def mappings = params.FILE_MAPPINGS
                        .split('\n')
                        .collect { it.trim() }
                        .findAll { it }

                    if (mappings.isEmpty()) {
                        error('No file mappings provided.')
                    }

                    for (mapping in mappings) {
                        def parts = mapping.split('\\|', -1)

                        if (parts.length != 2) {
                            error("Invalid mapping: ${mapping}. Expected source|destination.")
                        }

                        def source = parts[0].trim()
                        def destination = parts[1].trim()

                        if (!source || !destination) {
                            error("Source or destination cannot be empty: ${mapping}")
                        }

                        if (source.startsWith('/') ||
                            source.contains('\\') ||
                            source.split('/').any { it == '..' || it == '.' } ||
                            !destination.startsWith('/var/jenkins_home/deployment-files/') ||
                            destination.contains('..') ||
                            destination.contains('\\')) {
                            error("Invalid path detected: ${mapping}")
}

                        if (!fileExists("source-repo/${source}")) {
                            error("Source file does not exist: ${source}")
                        }
                    }

                    env.VALIDATED_MAPPINGS = mappings.join('\n')

                    echo "Successfully validated ${mappings.size()} file mapping(s)."
                }
            }
        }

        stage('Copy Configuration Files') {
            steps {
                script {
                    def mappings = env.VALIDATED_MAPPINGS
                        .split('\n')
                        .collect { it.trim() }

                    for (mapping in mappings) {
                        def parts = mapping.split('\\|', -1)

                        def source = parts[0].trim()
                        def destination = parts[1].trim()

                        withEnv([
                            "SOURCE_FILE=source-repo/${source}",
                            "DESTINATION_FILE=${destination}"
                        ]) {
                            sh '''
                                set -eu

                                mkdir -p "$(dirname "$DESTINATION_FILE")"

                                cp "$SOURCE_FILE" "$DESTINATION_FILE"

                                echo "Copied: $SOURCE_FILE"
                                echo "Destination: $DESTINATION_FILE"
                            '''
                        }
                    }
                }
            }
        }

        stage('Validate Nginx Configurations') {
            steps {
                sh '''
                    set -eu

                    echo "===== VALIDATING HOST NGINX CONFIG ====="

                    docker run --rm \
                        --add-host app:127.0.0.1 \
                        --entrypoint nginx \
                        -v /var/jenkins_home/deployment-files/host/default.conf:/etc/nginx/conf.d/default.conf:ro \
                        nginx:alpine -t

                    echo "===== VALIDATING CONTAINER NGINX CONFIG ====="

                    docker run --rm \
                        --entrypoint nginx \
                        -v /var/jenkins_home/deployment-files/container/default.conf:/etc/nginx/conf.d/default.conf:ro \
                        nginx:alpine -t

                    echo "Both Nginx configurations passed validation."
                '''
            }
        }

        stage('Verify Copied Files') {
            steps {
                sh '''
                    set -eu

                    echo "===== HOST NGINX CONFIGURATION ====="

                    test -s /var/jenkins_home/deployment-files/host/default.conf
                    cat /var/jenkins_home/deployment-files/host/default.conf

                    echo "===== CONTAINER NGINX CONFIGURATION ====="

                    test -s /var/jenkins_home/deployment-files/container/default.conf
                    cat /var/jenkins_home/deployment-files/container/default.conf

                    echo "===== VERIFICATION COMPLETE ====="

                    echo "Both configuration files exist and are not empty."
                '''
            }
        }

        stage('Deploy Application Container') {
            steps {
                script {
                    def image = params.DOCKER_IMAGE.trim()

                    withEnv(["IMAGE_TO_DEPLOY=${image}"]) {
                        sh '''
                            set -eu

                            echo "===== CHECKING EXISTING APP CONTAINER ====="

                            if docker container inspect app >/dev/null 2>&1; then
                                echo "Removing existing app container."
                                docker rm -f app
                            fi

                            if docker container inspect release-app >/dev/null 2>&1; then
                                echo "Removing previous release-app container."
                                docker rm -f release-app
                            fi

                            echo "===== DEPLOYING NEW APP CONTAINER ====="

                            docker run -d \
                                --name app \
                                --network local-release_release-network \
                                --restart unless-stopped \
                                -v /var/jenkins_home/deployment-files/container/default.conf:/etc/nginx/conf.d/default.conf:ro \
                                "$IMAGE_TO_DEPLOY"

                            echo "===== VERIFYING APP CONTAINER ====="

                            docker inspect app --format '{{.State.Status}}'

                            test "$(docker inspect app --format '{{.State.Running}}')" = "true"

                            echo "Application container deployed successfully."
                        '''
                    }
                }
            }
        }
        
        stage('Deploy Host Nginx Proxy') {
            steps {
                sh '''
                    set -eu

                    echo "===== CHECKING HOST NGINX CONFIG ====="

                    test -s /var/jenkins_home/deployment-files/host/default.conf

                    echo "===== REMOVING PREVIOUS NGINX PROXY ====="

                    if docker container inspect release-nginx >/dev/null 2>&1; then
                        docker rm -f release-nginx
                    fi

                    echo "===== DEPLOYING NGINX PROXY ====="

                    docker run -d \
                        --name release-nginx \
                        --network local-release_release-network \
                        --restart unless-stopped \
                        -p 8081:80 \
                        -v /var/jenkins_home/deployment-files/host/default.conf:/etc/nginx/conf.d/default.conf:ro \
                        nginx:alpine

                    echo "===== VERIFYING NGINX CONTAINER ====="

                    test "$(docker inspect release-nginx --format '{{.State.Running}}')" = "true"

                    echo "Host Nginx proxy deployed successfully."
                '''
            }
        }
        
        stage('Verify Nginx Deployment') {
            steps {
                sh '''
                    set -eu

                    echo "===== VERIFYING APPLICATION CONTAINER ====="

                    test "$(docker inspect app --format '{{.State.Running}}')" = "true"

                    echo "===== VERIFYING NGINX PROXY CONTAINER ====="

                    test "$(docker inspect release-nginx --format '{{.State.Running}}')" = "true"

                    echo "===== TESTING REVERSE PROXY ====="

                    ATTEMPT=0
                    MAX_ATTEMPTS=10

                    until docker exec release-nginx wget -qO- http://127.0.0.1/ >/dev/null 2>&1; do
                        ATTEMPT=$((ATTEMPT + 1))

                        if [ "$ATTEMPT" -ge "$MAX_ATTEMPTS" ]; then
                            echo "ERROR: Nginx could not serve a response through the application."
                            docker logs release-nginx
                            exit 1
                        fi

                        echo "Waiting for application and Nginx..."
                        sleep 2
                    done

                    echo "===== REVERSE PROXY VERIFICATION PASSED ====="

                    echo "Nginx successfully received a response through the application container."
                '''
            }
        }


    }

    post {
        success {
            echo '''
            ==========================================
                  PIPELINE EXECUTION SUCCESSFUL
            ==========================================

            1. Parameters validated.
            2. Docker image pulled and verified.
            3. Git repository checked out.
            4. Selected branch retrieved.
            5. File mappings validated.
            6. Configuration files copied.
            7. Nginx configurations validated.
            8. Copied files verified.
            9. Application container deployed.
            10. Application container status verified.
            11. Host Nginx proxy deployed.
            12. Reverse proxy HTTP test passed.

            ==========================================
            '''
        }

        failure {
            echo '''
            ==========================================
                       PIPELINE FAILED
            ==========================================

            Check the Jenkins Console Output
            to identify the failed stage.

            ==========================================
            '''
        }
    }
}

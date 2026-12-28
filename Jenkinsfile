
pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        DOCKER_IMAGE = '25691/devsecops-java-app'
        K8S_NAMESPACE = 'devsecops'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Gitleaks Secret Scan') {
            steps {
                sh '''
                    gitleaks git . --redact --verbose
                '''
            }
        }

        stage('Verify Tools') {
            steps {
                sh '''
                    java -version
                    mvn -version
                    git --version
                    docker --version
                    kubectl version --client
                    trivy --version
                    gitleaks version
                    dependency-check --version
                    checkov --version
                '''
            }
        }

        stage('Build Java Application') {
            steps {
                sh 'mvn -B clean package'
            }
        }

        stage('SonarQube Code Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Server') {
                    sh '''
                        mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
                        -Dsonar.projectKey=devsecops-java-app
                    '''
                }
            }
        }

        stage('OWASP Dependency Check') {
            steps {
                sh '''
                    dependency-check \
                    --project "DevSecOps Java Application" \
                    --scan pom.xml \
                    --format HTML \
                    --out dependency-check-report
                '''
            }
        }

        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    trivy fs \
                    --scanners vuln \
                    --severity HIGH,CRITICAL \
                    --exit-code 0 \
                    --format table \
                    --output trivy-fs-report.txt \
                    .
                '''
            }
        }

        stage('Checkov Kubernetes Scan') {
            steps {
                sh '''
                    checkov -d k8s \
                    --framework kubernetes \
                    --soft-fail \
                    --output json > checkov-report.json
                '''
            }
        }

        stage('Archive Security Reports') {
            steps {
                archiveArtifacts artifacts: 'dependency-check-report/**,trivy-fs-report.txt,checkov-report.json',
                                 allowEmptyArchive: true
            }
        }

        stage('Docker Build and Push') {
            steps {
                withCredentials([
                    string(credentialsId: 'docker-key',
                           variable: 'DOCKER_TOKEN')
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKER_TOKEN" | docker login \
                        --username 25691 \
                        --password-stdin

                        docker build \
                        -t "$DOCKER_IMAGE:$BUILD_NUMBER" \
                        -t "$DOCKER_IMAGE:latest" .

                        docker push "$DOCKER_IMAGE:$BUILD_NUMBER"
                        docker push "$DOCKER_IMAGE:latest"
                    '''
                }
            }
        }

        stage('Kubernetes Deployment') {
            steps {
                withCredentials([
                    file(credentialsId: 'kubeconfig-file',
                         variable: 'KUBECONFIG_FILE')
                ]) {
                    sh '''
                        set -eu
                        export KUBECONFIG="$KUBECONFIG_FILE"

                        PREVIOUS_IMAGE=$(kubectl get deployment \
                        devsecops-java-app \
                        -n "$K8S_NAMESPACE" \
                        -o jsonpath='{.spec.template.spec.containers[?(@.name=="devsecops-java-app")].image}')

                        kubectl apply -f k8s/

                        kubectl set image deployment/devsecops-java-app \
                        devsecops-java-app="$DOCKER_IMAGE:$BUILD_NUMBER" \
                        -n "$K8S_NAMESPACE"

                        if ! kubectl rollout status \
                        deployment/devsecops-java-app \
                        -n "$K8S_NAMESPACE" --timeout=180s; then

                            echo "Deployment failed. Starting rollback."

                            if [ -n "$PREVIOUS_IMAGE" ]; then
                                kubectl set image deployment/devsecops-java-app \
                                devsecops-java-app="$PREVIOUS_IMAGE" \
                                -n "$K8S_NAMESPACE"

                                kubectl rollout status \
                                deployment/devsecops-java-app \
                                -n "$K8S_NAMESPACE" --timeout=180s || true
                            fi

                            exit 1
                        fi
                    '''
                }
            }
        }

        stage('Deployment Verification') {
            steps {
                withCredentials([
                    file(credentialsId: 'kubeconfig-file',
                         variable: 'KUBECONFIG_FILE')
                ]) {
                    sh '''
                        export KUBECONFIG="$KUBECONFIG_FILE"

                        kubectl get deployments -n "$K8S_NAMESPACE"
                        kubectl get pods -n "$K8S_NAMESPACE" -o wide
                        kubectl get services -n "$K8S_NAMESPACE"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'DevSecOps pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the failed stage and console output.'
        }
    }
}


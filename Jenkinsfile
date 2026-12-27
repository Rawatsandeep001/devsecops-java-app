
pipeline {
    agent any

    options {
        timestamps()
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
                    trivy --version
                    gitleaks version
                    dependency-check --version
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

        stage('Archive Application') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }
    }
}


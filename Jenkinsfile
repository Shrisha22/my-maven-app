pipeline {
    agent any

    tools {
        maven 'M3'   // This must match the Maven name in Jenkins
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Shrisha22/my-maven-app.git'
            }
        }

        stage('Build with Maven') {
            steps {
                bat "mvn -B clean package"
            }
        }

        stage('Archive JAR') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo "Build successful! JAR is in target/ and archived."
        }
        failure {
            echo "Build failed. Check console output."
        }
    }
}

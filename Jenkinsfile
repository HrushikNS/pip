pipeline {
    agent { label 'windows-docker' }

    stages {
        stage('Build') {
            steps {
                bat 'docker build -t localhost:5000/java-app:1 .'
            }
        }

        stage('Test') {
            steps {
                bat 'docker run --rm localhost:5000/java-app:1'
            }
        }

        stage('Push') {
            steps {
                bat 'docker push localhost:5000/java-app:1'
            }
        }
    }
}

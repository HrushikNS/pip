pipeline {
    agent any
    options { skipDefaultCheckout() }

    environment {
        IMAGE = "localhost:5000/abh-app:${BUILD_NUMBER}"
    }

    stages {
        stage('1. Checkout') {
            steps { checkout scm }
        }

        stage('2. Build and Test') {
            steps {
                sh 'docker version'
                sh 'docker build -t abh-app:$BUILD_NUMBER .'
                sh '''
                    result=$(docker run --rm abh-app:$BUILD_NUMBER)
                    echo "$result"
                    test "$result" = "anilkumar b h"
                '''
            }
        }

        stage('3. Tag Image') {
            steps {
                sh 'docker tag abh-app:$BUILD_NUMBER "$IMAGE"'
            }
        }

        stage('4. Push Image') {
            steps {
                sh 'docker push "$IMAGE"'
            }
        }
    }
}

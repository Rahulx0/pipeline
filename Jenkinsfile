
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Application...'
                sh 'docker build -t myapp:latest .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application...'
                sh '''
                    docker run -d --name myapp-test -p 8081:80 myapp:latest
                    sleep 5
                    curl -f http://localhost:8081
                    docker stop myapp-test
                    docker rm myapp-test
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application...'
                sh 'docker run -d -p 8080:80 --name myapp myapp:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline Completed Successfully!'
        }
        failure {
            echo 'Pipeline Failed!'
        }
    }
}

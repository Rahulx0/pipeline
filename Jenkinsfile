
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
                sh 'echo Running Tests'
                sh 'docker run --rm myapp:latest npm test'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application...'
                sh 'docker run -d -p 8080:3000 myapp:latest'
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

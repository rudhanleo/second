pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building application'
                sh 'ls -l'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    test -f index.html
                    grep -q "Hello from GitHub and Jenkins!" index.html
                    echo "Application test passed"
                '''
            }
        }

        stage('Package') {
            steps {
                sh 'tar -czf website.tar.gz index.html'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'website.tar.gz'
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }
        failure {
            echo 'CI Pipeline failed!'
        }
    }
}

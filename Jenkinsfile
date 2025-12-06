pipeline {
    agent any

    triggers {
        // Trigger build when GitHub receives a push
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                echo "📥 Pulling code from GitHub..."
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                echo "Checking files..."
                sh "ls -l"
            }
        }

        stage('Deploy to Nginx') {
            steps {
                echo "🚀 Copying files to Nginx web root..."
                sh "sudo cp index.html /var/www/html/"
                sh "sudo cp style.css /var/www/html/"
                sh "sudo systemctl restart nginx"
            }
        }
    }

    post {
        success {
            echo "✔ Deployment successful!"
            echo "Visit: http://<SERVER-IP>:80"
        }
        failure {
            echo "❌ Deployment failed"
        }
    }
}

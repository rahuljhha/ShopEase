pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'ShopEase source code is available in the workspace.'
            }
        }

        stage('Validate Project Files') {
            steps {
                sh '''
                    set -eu
                    test -f backend/Dockerfile
                    test -f backend/app.py
                    test -f backend/requirements.txt
                    test -f frontend/index.html
                    test -f docker-compose.yml
                    echo "All required ShopEase files are present."
                '''
            }
        }

        stage('Build Summary') {
            steps {
                echo 'ShopEase CI validation completed successfully.'
            }
        }
    }
}

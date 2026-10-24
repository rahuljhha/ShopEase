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

        stage('Python Syntax Check') {
            steps {
                sh '''
                    set -eu

                    if command -v python3 >/dev/null 2>&1; then
                        python3 -m py_compile backend/app.py
                        echo "Python syntax check passed."
                    else
                        echo "Python3 is not installed on the Jenkins agent."
                        exit 1
                    fi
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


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
                    test -f backend/tests/test_app.py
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
                    python3 -m py_compile backend/app.py
                    echo "Python syntax check passed."
                '''
            }
        }

        stage('Setup Test Environment') {
            steps {
                sh '''
                    set -eu

                    python3 -m venv .venv-ci
                    .venv-ci/bin/python -m pip install --upgrade pip
                    .venv-ci/bin/python -m pip install -r backend/requirements.txt

                    echo "Test environment setup completed."
                '''
            }
        }

        stage('Automated Backend Tests') {
            steps {
                sh '''
                    set -eu

                    .venv-ci/bin/python -m pytest backend/tests/ -v

                    echo "All backend tests passed."
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -eu
                    docker build -t shopease-backend:${BUILD_NUMBER} ./backend
                    docker images shopease-backend
                '''
            }
        }


        stage('Build Summary') {
            steps {
                echo 'ShopEase CI validation and backend tests completed successfully.'
            }
        }
    }
}

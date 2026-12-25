pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        CI = 'true'
        TEST_ENV = 'staging'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Tests') {
            steps {
                // Example for Node.js / Jest (replace with pytest, mvn test, go test, etc.)
                sh '''
                    npm ci
                    npm test -- --ci --reporters=default --reporters=jest-junit
                '''
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'reports/junit/*.xml'
                }
            }
        }

        stage('Integration Tests') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                }
            }
            steps {
                sh 'echo "Running integration tests against ${TEST_ENV}..."'
            }
        }
    }

    post {
        success {
            echo 'All tests passed.'
        }
        failure {
            echo 'Tests failed. Check console output and JUnit reports.'
        }
        cleanup {
            cleanWs()
        }
    }
}

pipeline {
    agent any

    tools {
        nodejs "node17"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install') {
            steps {
                bat 'npm install'
            }
        }

        stage('Build') {
            steps {
                bat 'node index.js'
            }
        }

        stage('Test') {
            steps {
                bat 'node test.js'
            }
        }
    }
}

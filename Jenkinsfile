pipeline {
    agent any

    environment {
        APP_NAME = "zoo-service"
    }

    parameters {
        choice(name: 'ENV', choices: ['dev', 'prod'], description: 'target env')
    }

    stages {
        stage('Setup') {
            steps {
                sh 'mkdir -p logs'
                sh 'echo "Run #${BUILD_NUMBER} Env: $ENV" >> logs/app.log'
            }
        }

        stage('Secret') {
            steps {
                withCredentials([string(credentialsId: 'demo-api-token', variable: 'TOKEN')]) {
                    sh 'echo "TOKEN: $TOKEN"'
                }
            }
        }
    }

    post {
        always {
            sh 'echo "Completed $APP_NAME"'
        }
    }
}

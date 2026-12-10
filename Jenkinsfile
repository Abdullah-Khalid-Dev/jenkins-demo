pipeline{
  agent any
  stages{
    stage('FROM GITHUB'){
      steps{
        sh 'echo "Running Jenkinsfile straight from GitHub!"'
        sh 'ls -la'
      }
    }
  }
  post{
    always{
      sh 'echo "GitHub Jenkinsfile build finished."'
    }
  }
}

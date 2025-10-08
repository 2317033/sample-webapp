pipeline {
  agent any
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Archive') {
      steps {
        archiveArtifacts artifacts: 'index.html', fingerprint: true
        echo 'Archived index.html'
      }
    }
  }
  post {
    success { echo "Pipeline finished successfully." }
    failure { echo "Pipeline failed." }
  }
}

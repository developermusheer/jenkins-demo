pipeline {
  agent any
  options {
    buildDiscarder(logRotator(numToKeepStr: '5'))
  }
  triggers { pollSCM('H/2 * * * *') }
  stages {
    stage('Build') {
      steps {
        sh 'mkdir -p dist'
        sh '''
          sed "s/BUILD_NUMBER_HERE/$BUILD_NUMBER/" index.html > dist/index.html
        '''
      }
    }
    stage('Test') {
      steps { sh 'grep "<h1>" dist/index.html' }
    }
    stage('Secret demo') {
      steps {
        withCredentials([string(credentialsId: 'demo-token', variable: 'TOKEN')]) {
          sh 'echo "Token is $TOKEN"'
        }
      }
    }
    stage('Approve') {
      steps {
        timeout(time: 10, unit: 'MINUTES') {
          input message: 'Publish to the live site?', ok: 'Publish'
        }
      }
    }
    stage('Deploy') {
      steps { sh 'cp dist/index.html /var/www/html/index.html' }
    }
  }
  post {
    success { archiveArtifacts 'dist/*' }
  }
}

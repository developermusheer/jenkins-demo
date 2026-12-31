pipeline {
  agent any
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
    stage('Deploy') {
      steps { sh 'cp dist/index.html /var/www/html/index.html' }
    }
  }
}

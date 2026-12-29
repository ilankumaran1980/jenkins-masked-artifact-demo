pipeline {
  agent any

  options {
    timestamps()
    buildDiscarder(logRotator(numToKeepStr: '15'))
    disableConcurrentBuilds()
  }

  stages {
    stage('Checkout Check') {
      steps {
        script {
          if (isUnix()) {
            sh '''
              set -euo pipefail
              chmod +x src/app.sh src/build.sh
              test -f src/build.sh
            '''
          } else {
            bat '''
              if not exist src\\build.sh exit /b 1
            '''
          }
        }
      }
    }

    stage('Build') {
      steps {
        withCredentials([string(credentialsId: 'release-api-token', variable: 'API_TOKEN')]) {
          script {
            if (isUnix()) {
              sh '''
                set -euo pipefail
                APP_VERSION="1.0.${BUILD_NUMBER}"
                export APP_VERSION
                bash src/build.sh
                mkdir -p dist
                tar -czf "dist/app-${BUILD_NUMBER}.tar.gz" src/
              '''
            } else {
              bat '''
                @echo off
                if "%API_TOKEN%"=="" exit /b 1
                if not exist dist mkdir dist
                tar -a -cf "dist\\app-%BUILD_NUMBER%.tar.gz" src
              '''
            }
          }
        }
      }
    }
  }

  post {
    success {
      archiveArtifacts artifacts: 'dist/*.tar.gz', fingerprint: true
    }
    failure {
      echo "Build #${BUILD_NUMBER} failed; skipping artifact archive."
    }
    cleanup {
      cleanWs()
    }
  }
}

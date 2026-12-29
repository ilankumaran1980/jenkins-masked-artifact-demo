pipeline {
  agent any

  options {
    timestamps()
    buildDiscarder(logRotator(numToKeepStr: '15'))
    disableConcurrentBuilds()
  }

  parameters {
    booleanParam(
      name: 'SIMULATE_FAIL',
      defaultValue: false,
      description: 'Set true to verify no artifact is archived on failure and workspace is cleaned'
    )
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
                SIMULATE_FAIL="${SIMULATE_FAIL:-false}"
                APP_VERSION="1.0.${BUILD_NUMBER}"
                export SIMULATE_FAIL APP_VERSION
                bash src/build.sh
                mkdir -p dist
                tar -czf "dist/app-${BUILD_NUMBER}.tar.gz" src/
              '''
            } else {
              bat '''
                @echo off
                if "%API_TOKEN%"=="" exit /b 1
                if "%SIMULATE_FAIL%"=="true" (
                  if not exist dist mkdir dist
                  echo partial-artifact > dist\\partial.txt
                  echo Simulated build failure 1>&2
                  exit /b 1
                )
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

pipeline {
  agent any
  triggers { githubPush() }

  environment {
    TESTS_REPO = 'https://github.com/awais4049/apex-row-tests.git'
  }

  stages {
    stage('Fetch Code') {
      steps {
        checkout scm
        script {
          env.PUSHER_EMAIL = sh(script: 'git log -1 --pretty=format:%ae', returnStdout: true).trim()
          echo "Results will be emailed to: ${env.PUSHER_EMAIL}"
        }
      }
    }

    stage('Deploy') {
      steps {
        sh 'docker compose -f docker-compose.jenkins.yml -p apexci down || true'
        sh 'docker compose -f docker-compose.jenkins.yml -p apexci up -d'
      }
    }

    stage('Wait for App') {
      steps {
        sh '''
          for i in $(seq 1 40); do
            curl -sf http://localhost:8100 > /dev/null && exit 0
            sleep 5
          done
          echo "App did not start in time"; exit 1
        '''
      }
    }

    stage('Fetch Tests') {
      steps {
        dir('tests-repo') {
          git branch: 'main', url: "${env.TESTS_REPO}"
        }
      }
    }

    stage('Selenium Tests') {
      steps {
        script {
          docker.image('markhobson/maven-chrome:jdk-17').inside('--network host -e HOME=/tmp --shm-size=256m') {
            dir('tests-repo') {
              sh 'mvn -B -Dmaven.repo.local=$WORKSPACE/.m2 test -Dbase.url=http://localhost:8100'
            }
          }
        }
      }
    }
  }

  post {
    always {
      junit allowEmptyResults: true, testResults: 'tests-repo/target/surefire-reports/*.xml'
      emailext(
        to: "${env.PUSHER_EMAIL ?: ''}",
        subject: 'Selenium results - Build #$BUILD_NUMBER - $BUILD_STATUS',
        body: '''Job: $JOB_NAME #$BUILD_NUMBER
Result: $BUILD_STATUS
Tests total: ${TEST_COUNTS,var="total"}
Passed: ${TEST_COUNTS,var="pass"}
Failed: ${TEST_COUNTS,var="fail"}
Skipped: ${TEST_COUNTS,var="skip"}
Console: $BUILD_URL''',
        attachmentsPattern: 'tests-repo/target/surefire-reports/*.txt'
      )
    }
  }
}
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }
    triggers {
        pollSCM('H/2 * * * *')
    }
    stages {
        stage('Install') {
            steps { bat 'echo HELLO_FROM_JENKINS && where npm.cmd && npm.cmd --version' }
        }
        stage('Build') {
            steps { bat 'npm.cmd run build' }
        }
        stage('API tests') {
            steps { bat 'npm.cmd test' }
            post {
                always { junit 'reports/newman.xml' }
            }
        }
        stage('Archive') {
            steps { archiveArtifacts artifacts: 'dist/**', fingerprint: true }
        }
        stage('Deploy to staging') {
            steps { bat 'npm.cmd run deploy' }
        }
    }
}

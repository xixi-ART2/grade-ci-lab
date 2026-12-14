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
            steps { bat 'echo HELLO && D:\node.js22\npm.cmd --version && D:\node.js22\node.exe --version' }
        }
        stage('Build') {
            steps { bat 'D:\node.js22\npm.cmd run build' }
        }
        stage('API tests') {
            steps { bat 'D:\node.js22\npm.cmd test' }
            post {
                always { junit 'reports/newman.xml' }
            }
        }
        stage('Archive') {
            steps { archiveArtifacts artifacts: 'dist/**', fingerprint: true }
        }
        stage('Deploy to staging') {
            steps { bat 'D:\node.js22\npm.cmd run deploy' }
        }
    }
}
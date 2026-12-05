pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                sh 'java -version'
                sh 'mkdir -p out'
                sh 'javac -d out app/src/*.java'
            }
        }
        stage('Test') {
            steps {
                sh 'java -cp out AppTest'
            }
        }
        stage('Run') {
            steps {
                sh 'java -cp out App'
            }
        }
        stage('Package') {
            steps {
                sh 'jar cfe app.jar App -C out .'
                archiveArtifacts artifacts: 'app.jar', fingerprint: true
            }
        }
    }

    post {
        success { echo 'Pipeline terminé avec succès' }
        failure { echo 'Pipeline en échec' }
    }
}
pipeline {
    agent any

    stages {

        stage('Welcome') {
            steps {
                sh 'echo "Pipeline second run"'
            }
        }

        stage('Check Files') {
            steps {
                sh '''
                pwd
                ls -la
                cat app.txt
                '''
            }
        }

        stage('Date') {
            steps {
                sh 'date'
            }
        }
    }
}

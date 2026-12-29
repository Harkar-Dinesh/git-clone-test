pipeline {
    agent any

   
    stages {
        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Create File') {
            steps {
                sh 'touch test.txt'
            }
        }

        stage('Verify File') {
            steps {
                sh 'ls -l test.txt'
            }
        }
    }
}

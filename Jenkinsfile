pipeline {
    agent any

    parameters {
        string(name: 'BRANCH', defaultValue: 'master')
        string(name: 'APP_URL', defaultValue: 'http://localhost:3000')
    }

    stages {

        stage('Checkout QA Repo') {
            steps {
                git branch: 'master',
                    credentialsId: 'github-credentials',
                    url: 'https://github.com/madhanqa08/marche-centrale-appscrip.git'
            }
        }

        stage('Run Selenium Tests') {
            environment {
                APP_URL = "${params.APP_URL}"
            }
            steps {
                bat 'mvn test -PMarcheCentrale'
            }
        }

    }

    post {
        always {
            publishHTML(target: [
                reportDir: 'target/surefire-reports',
                reportFiles: 'index.html',
                reportName: 'Selenium Test Report'
            ])
        }
        success { echo "All tests PASSED on branch: ${params.BRANCH}" }
        failure { echo "Tests FAILED on branch: ${params.BRANCH}" }
    }
}
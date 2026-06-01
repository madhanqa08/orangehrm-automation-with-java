pipeline {
agent any
parameters {
string(name: 'BRANCH', defaultValue: 'main')
string(name: 'APP_URL', defaultValue: 'http://localhost:3000')
}
stages {
stage('Checkout QA Repo') {
steps {
git branch: 'main',
credentialsId: 'github-credentials',
url: 'https://github.com/your-org/qa-repo.git'
}
}
stage('Install Dependencies') {
steps { sh 'npm install' }
}
stage('Install Playwright Browsers') {
steps { sh 'npx playwright install --with-deps' }
}
stage('Run Tests') {
steps {
sh '''
APP_URL=${APP_URL} npx playwright test \
--reporter=html
'''
}
}
}
post {
always {
publishHTML(target: [
reportDir: 'playwright-report',
reportFiles: 'index.html',
reportName: 'Playwright Test Report'
])
}
failure { echo "Tests FAILED: ${params.BRANCH}" }
success { echo 'All QA tests passed!' }
}
}
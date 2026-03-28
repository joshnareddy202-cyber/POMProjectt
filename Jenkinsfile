kpipeline {
    agent any

    environment {
        PYTHON = "/usr/bin/python3"  // your Python path
        PIP = "/usr/bin/pip3"        // your pip path
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/joshnareddy202-cyber/POMProjectt.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    ${PIP} install --upgrade pip
                    ${PIP} install selenium pytest pytest-html
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    ${PYTHON} -m pytest tests/ --html=report.html --self-contained-html
                '''
            }
        }

        stage('Archive Reports') {
            steps {
                archiveArtifacts artifacts: 'report.html', allowEmptyArchive: true
            }
        }
    }

    post {
        always { echo 'Build Finished' }
        success { echo 'Tests Passed ✅' }
        failure { echo 'Tests Failed ❌' }
    }
}

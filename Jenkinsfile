pipeline {
    agent any

    stages {
        stage('Verify Workspace') {
            steps {
                echo "Pipeline Started"

                sh '''
                pwd
                ls -la
                '''

                echo "Pipeline Completed"
            }
        }
    }
}

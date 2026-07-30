pipeline {

    agent any

    environment {
        APP_NAME = "GitPractice1"
        ENVIRONMENT = "Development"
    }

    stages {

        stage('Print Variables') {

            steps {

                echo "Application Name: ${APP_NAME}"
                echo "Environment: ${ENVIRONMENT}"

                sh '''
                echo "Application Name: $APP_NAME"
                echo "Environment: $ENVIRONMENT"
                '''

            }

        }

    }

}

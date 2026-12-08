pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 5, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        APP_NAME = 'jenkins-lab'
        ENVIRONMENT = 'dev'
    }

    stages {
        stage('System Information') {
            steps {
                sh '''
                    whoami
                    hostname
                    pwd
                '''
            }
        }

        stage('Jenkins Variables') {
            steps {
                sh '''
                    echo "Job: $JOB_NAME"
                    echo "Build: $BUILD_NUMBER"
                    echo "Node: $NODE_NAME"
                    echo "Executor: $EXECUTOR_NUMBER"
                    echo "Workspace: $WORKSPACE"
                    echo "Application: $APP_NAME"
                    echo "Environment: $ENVIRONMENT"
                '''
            }
        }

        stage('Check Tools') {
            steps {
                sh '''
                    git --version
                    python3 --version
                    java -version
                '''
            }
        }

        stage('Create Artifact') {
            steps {
                sh '''
                    echo "Application: $APP_NAME" > build-info.txt
                    echo "Build: $BUILD_NUMBER" >> build-info.txt
                    echo "Node: $NODE_NAME" >> build-info.txt
                    echo "Date: $(date)" >> build-info.txt
                '''
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts(
                    artifacts: 'build-info.txt',
                    fingerprint: true
                )
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed.'
        }

        always {
            echo 'Cleaning workspace.'
            deleteDir()
        }
    }
}

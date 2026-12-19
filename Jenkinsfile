
pipeline {
    agent any

    environment {
        APP_PORT = '9090'
        MY_JOB_NAME = "${env.JOB_NAME}"
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('UnitTest') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Integration Test') {
            parallel {
                stage('Running Application') {
                    steps {
                        script {
                            try {
                                timeout(time: 60, unit: 'SECONDS') {
                                    dir('target') {
                                        sh 'java -jar contact.war --server.port=$APP_PORT'
                                    }
                                }
                            } catch (org.jenkinsci.plugins.workflow.steps.FlowInterruptedException e) {
                                echo 'Application stopped'
                            }
                        }
                    }
                }

                stage('Running Test') {
                    steps {
                        sleep(time: 30, unit: 'SECONDS')
                        sh 'mvn test -Dtest=RestIT'
                    }
                }
            }
        }
    }
}

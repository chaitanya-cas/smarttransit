pipeline {

    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven'
    }

    options {
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building SmartTransit Discovery Server'

                bat 'mvn -B -f discovery-server/pom.xml clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running unit tests'

                bat 'mvn -B -f discovery-server/pom.xml test'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging Discovery Server'

                bat 'mvn -B -f discovery-server/pom.xml package'
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: 'discovery-server/target/surefire-reports/*.xml'
        }

        success {
            echo 'SmartTransit CI Pipeline Successful!'
        }

        failure {
            echo 'SmartTransit CI Pipeline Failed!'
        }
    }
}
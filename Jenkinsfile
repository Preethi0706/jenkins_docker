
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK25'
    }

    stages {
        stage('Checkout') {
            steps {
                slackSend(channel: 'C0CV8PK4KNC', 
                message: "Build #${env.BUILD_NUMBER} started"
                )
                git branch: 'main', 
                url: 'https://github.com/Preethi0706/Maven-CI.git', 
                credentialsId: 'Github-Token'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }

        stage('Run Application') {
            steps {
                bat 'mvn exec:java -Dexec.mainClass="com.example.app.App"'
            }
        }
    }

    post {
        success {
            slackSend(channel: 'C0CV8PK4KNC', 
          
            message: "Build #${env.BUILD_NUMBER} SUCCESS")
        }
        failure {
            slackSend(channel: 'C0CV8PK4KNC', 
           
            message: "Build #${env.BUILD_NUMBER} FAILED"
            )
        }
        unstable {
            slackSend(channel: 'C0CV8PK4KNC', 
           
            message: "Build #${env.BUILD_NUMBER} UNSTABLE"
            )
        }
    }
}

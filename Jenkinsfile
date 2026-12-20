pipeline {
    agent any

    tools {
        jdk 'JDK-21'
        maven 'Maven-3.10.3'
    }

    stages {
        stage('Build et tests Maven') {
            steps {
                bat 'mvn -B clean verify'
            }
        }

        stage('Publication des rapports de tests') {
            steps {
                junit 'target/surefire-reports/*.xml'
            }
        }

        stage('Archivage de l artefact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }
}

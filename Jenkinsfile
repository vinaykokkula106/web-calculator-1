pipeline {
    agent any
    tools {
        maven 'maven'
    }
    stages {
        stage('checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/vinaykokkula106/web-calculator-1.git'
            }
        }
        stage ('build') {
            steps {
                sh 'mvn clean install'
                }
        }
        stage ('quality-analysis') {
            steps {
                withCredentials([
                    string(credentialsId: 'sonar-token',
                    variable: 'SONAR_TOKEN')
                    ]) {
                   sh "mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.host.url=http://16.178.149.64:9000 -Dsonar.token=sqa_fc6beb80cf395c10a47e8d048b6f3ea839cfc321"
                    }
            }
        }
    }
}
